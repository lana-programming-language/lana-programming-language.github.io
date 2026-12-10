# Lana Language Specification

**Status: alpha.** This document describes Lana as designed on 10 December 2026. Nothing in it is stable: any rule may change, and no compiler exists yet. The first implementation will be a reference interpreter, followed by a compiler to WebAssembly.

Lana is a total, bounded-resource language that is safe by design. A Lana program always terminates, never stops on an error, and runs in an amount of memory known at compile time. It is not a general-purpose language. It is meant for the logical core of a program (rules, a state machine, a protocol, a validation), which a host program calls.

## 1. Principles

Lana is safe by design rather than safe through checks.

- **No hidden stop.** The compiler never inserts a check that could stop a program at run time.
- **An error is impossible to write, or visible in a type.** Either the types exclude the case, or the result carries it and the caller must handle it.
- **A function always returns a value of its declared type.**
- **The compiler proves, or it refuses.** When a proof fails, the remedy is a test whose two branches are both handled.

### 1.1 Guarantees

For every accepted program, and for every call made by the host:

- **No stop at run time.**
- **Termination.**
- **Bounded memory**, known at compile time.
- **Bounded time**: a maximum number of operations, computed at compile time.
- **Determinism**: the same inputs give the same outputs, bit for bit.
- **Memory safety**, with neither a garbage collector nor ownership rules.
- **Independence from the host.** Every input is validated at the boundary, so these guarantees hold even with a buggy or hostile host.

### 1.2 What Lana is not

Lana is not Turing-complete, and this is deliberate: it is the price of the guarantees. It has no heap, no references, no recursion, no unbounded loop, no floating point and no input or output. A program whose data grows without a known bound cannot be written in Lana. Lana does not promise to be faster than Rust or Zig. It guarantees what they do not.

## 2. Execution model

The host calls Lana. Lana never calls the host and performs no input or output.

- **Exported functions.** A program exposes functions, all of them pure and bounded. They are the public functions of the entry module given to the compiler (section 5).
- **No imports.** Lana imports nothing from the host. Time, randomness and network data arrive as input values.
- **State lives in the host.** Lana receives it and returns it, by value. Its size is known at compile time.
- **The step convention.** To interact with the outside world, a function takes the state and an event, and returns the new state together with a command for the host to execute. The result of the command comes back as an event in the next call. This is a writing convention, not a language concept. A failure of the host is an ordinary event.

A sequence of inputs and outputs is therefore written as an explicit state machine: one function cannot "read, then write".

## 3. Memory and termination

- **No heap.** Every size is known at compile time, and every capacity is written in a type.
- **No pointers and no references.** The syntax cannot express an address.
- **Everything by value.** Passing, assigning or returning a value copies it. The compiler may avoid a copy when the result is the same.
- **Nothing to free.** A value lives in its function and disappears with it. There is no ownership, no move and no borrow.
- **No recursion**, direct or indirect. The compiler rejects any cycle in the call graph. The depth of calls is therefore known, and the maximum memory of a call is computed at compile time.
- **No recursive type.** A type cannot contain itself, even through other types.
- **One loop.** `for` walks a finite sequence, so it terminates by construction. `break`, `continue` and an early `return` are allowed: the time bound stays that of the complete walk.

## 4. Source text

### 4.1 Characters and comments

A comment starts with `//` and runs to the end of the line. It is the only form: there is no block comment. The content of a comment is free. Outside comments, a Lana source file contains only ASCII characters.

### 4.2 Lines, statements and blocks

- **One statement per line**, without semicolons. A statement continues on the next line only inside parentheses, inside brackets, or inside the braces of a construction. A long calculation is therefore split by wrapping it in parentheses.
- **A block is written between braces.** The opening brace stays on the line of what introduces it. `else` and `else if` follow the closing brace, on the same line.
- **An unused value is rejected.** An expression whose value is not used is not a statement: without effects, it would do nothing.

### 4.3 Names

- **PascalCase** for a module, a type, or an alias of one of them: `Geometry.Rectangle`, `Integer`, `Month`.
- **snake_case** for everything else: functions, constants, variables, parameters, fields, cases, integer parameters. A snake_case name uses only the letters `a` to `z`, the digits and `_`. It starts with a letter, and each `_` is followed by a letter. The name of a function may also end with `?` (section 9).
- **Any other casing is rejected.** A leading capital therefore always denotes a module or a type, and a leading lowercase letter never does.

There is no shadowing: at any given place, a name has only one meaning.

- A name that is already visible cannot be declared again: not in the same function, not in a nested block, not for a parameter or a capture. Two blocks that are not nested may reuse a name.
- A variable cannot have the name of a function of its file.
- There is no overloading: two functions of the same file never have the same name.
- In a file, a case, a constant and a function never share a name. A field is not concerned: it is only ever written after a value or inside a construction.
- An alias cannot take a name that is already in use: not a name provided by the language, not the name of a root module, and, if the alias is public, not the name of a sub-module of its file.

### 4.4 Reserved words

All reserved words are lowercase. This version uses: `and`, `break`, `catch`, `const`, `continue`, `else`, `false`, `fn`, `for`, `if`, `in`, `not`, `or`, `pub`, `return`, `self`, `switch`, `true`, `try`, `var`.

`self` is the only lowercase word that can be written in place of a type.

## 5. Files and modules

A Lana file is a module. There is no keyword for modules, imports or exports.

- **Content.** A file contains fields or cases, then constants and functions. If it declares fields or cases, it is also a type (section 6).
- **The name comes from the path.** `api/v1/private/settings/notification_controller.lana` defines `Api.V1.Private.Settings.NotificationController`: each folder and the file give one segment, and `snake_case` becomes `PascalCase`.
- **One name, one file.** Two files cannot define the same module, and a file defines only one.
- **The root.** The compiler receives a root folder. The name of a module is its path relative to that folder.
- **A file and a folder may have the same name.** `geometry.lana` defines `Geometry`, and `geometry/rectangle.lana` defines `Geometry.Rectangle`.
- **Calls.** `Geometry.Rectangle.area(3, 4)` from another file, `area(3, 4)` in the same file. A name is always complete: there is no lookup relative to the current module.
- **Aliases.** A file constant may name a module or a type: `const Rect = Geometry.Rectangle`, then `Rect.area(3, 4)`; `const Month = Integer in 1..12`. An alias is a name, not a new type.
- **The current module** is written `self`. It has no short name.
- **Visibility.** Everything is private by default. `pub` makes a function, a constant, a field or a case visible outside its file.
- **Exported functions** are the public functions of the entry module given to the compiler.
- **Dependencies between files are free.** Two files may refer to each other. Only cycles of calls between functions are rejected.

### 5.1 The separator

The dot is the only separator. It joins the segments of a module name, a module and one of its members, and a value and one of its fields or its length.

- **Casing tells what is on the left.** A PascalCase name, or `self`, is a module: `Shape.circle(5)`. Anything else is a value: `date.day`, `values.length`.
- **The right side has only one meaning**, because the members of a file have distinct names.
- **No confusion with a range.** Without floating point, a dot that follows a digit can only open `..`, as in `1..12`.

### 5.2 File names

- A folder or file name is written in lowercase, with only the letters `a` to `z`, the digits and `_`.
- A name starts with a letter, and each `_` is followed by a letter. Two different paths therefore never give the same module name.
- A keyword cannot be a module: keywords are lowercase, and every segment of a module name starts with a capital.
- The names provided by the language (`Integer`, `Boolean`, `List`, `Byte`) already exist, so a file cannot define them again.

## 6. Types

Typing is static. A signature is explicit, and a local constant or variable takes the type of its initial value. The compiler never looks at later uses: it computes the type of an expression from its parts.

### 6.1 `Integer` and ranges

An integer type is always written with its range: `Integer in 1..12`. A bare `Integer` does not exist.

- **A range is a value**, like Ruby's `Range`. It bounds the type `Integer`, and it is also used in loops, in membership tests and for the length of a list.
- **Bounds are inclusive, everywhere.** `1..12` contains 1 and 12, in a type, in a test and in a loop.
- **No width.** The compiler chooses the representation from the range. It cannot be observed inside the program. At the host boundary it follows a fixed rule (section 14).
- **Where a type is written, the range is mandatory**: a signature, a variable declared with its type, a field, the element of an array.
- **An intermediate value writes no type.** It keeps the exact range of its calculation.
- **The empty range.** A range whose upper bound is below its lower bound is empty, and a loop over it makes no turn: this is the case of `0..values.length - 1` for an empty list. Written with two numbers, as in `Integer in 5..1` or `for (7..0)`, an empty range is rejected everywhere: it can only be a mistake.
- **Limit.** Every range, even an intermediate one, fits in 64 bits: within `-2^63..2^63 - 1`, or within `0..2^64 - 1`.

The language provides the alias `Byte` for `Integer in 0..255`. It provides no size alias: each module states its own bound.

### 6.2 `Boolean`

`Boolean` has two values, `true` and `false`. It is written like any other type: `var ready Boolean = false`, `[8]Boolean`.

### 6.3 Arrays and bounded lists

Between the brackets, one writes a size or a range of sizes. The length has a range, like an integer.

```
[4]Byte        // exactly 4 elements: an array
[0..16]Byte    // from 0 to 16 elements: a bounded list
[1..16]Byte    // from 1 to 16 elements: a list that is never empty
```

- **One family.** The array is the case where the range has a single value. The upper bound is the capacity, and the value is stored in place.
- **Construction**: `[4]Month{1, 4, 7, 10}`, `[0..16]Byte{1, 2, 3}`, and `[0..16]Byte{}` for an empty list.
- **Length**: `values.length`. Its range is the one written between the brackets.
- **Reading an element**: `values[i]` is accepted if the compiler knows that `i < values.length`. It knows it from the type, or from a test (section 12).
- **Assigning an element**: `values[i] = x` is allowed if the value is in a `var`, including through a field, as in `game.board[square] = piece`. The index is proved as for a read: one cannot write beyond the current length. The value is checked against the element type. The length does not change, so what the compiler knows about it stays true, including across a loop.
- **Adding**: `List.push(values, x)` returns a list with one more element. For a `[0..16]Byte` it returns a `[1..17]Byte`. Like `count + 1`, it is rejected where the written type cannot hold it, and the remedy is a test. Adding to a full list is therefore impossible to write.
- **Removing**: `List.drop_last(values)` returns the list without its last element: a `[1..16]Byte` becomes a `[0..15]Byte`. It requires a list that the compiler knows is not empty. The last element is read beforehand, with `values[values.length - 1]`.
- **Filling**: `List.fill[64](x)` returns an array of 64 elements equal to `x`. The size is written between brackets, like an integer parameter (section 9). It is meant for elements that really all have the same value, not for a placeholder: a forgotten element would keep it silently.
- **Building computed content**: one adds in a loop, and the length reached is exact (section 12).
- **Dead elements cannot be observed.** Beyond the current length, nothing can be read.

```
fn first(values [1..16]Byte) Byte {
  values[0]
}

fn add(values [0..16]Byte, x Byte) [0..16]Byte {
  if (values.length < 16) {
    List.push(values, x)
  } else {
    values
  }
}

fn halves[size Size](values [size]Byte) [size]Byte {
  var result [0..size]Byte = [0..size]Byte{}
  for (values) |value| {
    result = List.push(result, value / 2)
  }
  result      // exact length: accepted as a [size]Byte
}
```

The dividing line: what keeps the type is assigned, like an element or a field; what changes it, like `List.push`, returns a new value.

There are no slices: a view of an array would be a reference.

### 6.4 Structs

A file that declares fields is a struct, with the same name as its module. There is no `struct` keyword.

```
// calendar/date.lana defines the module and the type Calendar.Date

pub month Integer in 1..12
pub day Integer in 1..31

pub fn first_of_month?(date self) Boolean {
  date.day == 1
}
```

- **Fields are written at the top of the file**, before constants and functions, in the form `name type`.
- **A file without fields is a plain module.** There is one struct per file. An auxiliary type goes in a sub-folder: `geometry/rectangle/corner.lana` defines `Geometry.Rectangle.Corner`.
- **`self`** denotes the type of the current file. Elsewhere, one writes its full name or an alias.
- **Construction**: `Calendar.Date{month: 3, day: 14}`. All fields are named and mandatory, since there is no default value.
- **Reading**: `date.month`.
- **Modification** is allowed only if the value is in a `var`: `date.day = 15`. It stays local, and the range of the field is checked.
- **No methods.** A function takes the struct as a parameter.

Visibility of a field follows the general rule. Without `pub`, a field is invisible outside the file, and a type with a private field can only be built by a function of its file. With `pub`, a field is open: outside the file, one can read it, modify it in one's own copy, and build a value with a literal. A rule that links several fields, such as `start <= end`, is protected by keeping the fields private and exposing functions.

### 6.5 Sum types

A file that declares cases is a sum type, with the same name as its module. It is the way to express the absence of a value or the outcomes of an operation.

```
// shape.lana defines the module and the type Shape

pub circle(radius Side)
pub square(side Side)
pub empty

const Side = Integer in 1..100
const Area = Integer in 0..31400

pub fn area(shape self) Area {
  switch (shape) {
    circle |radius| { radius * radius * 314 / 100 }
    square |side| { side * side }
    empty { 0 }
  }
}
```

- **A case** is a snake_case name, alone or followed by its data between parentheses. The data is written like function parameters. There is no keyword.
- **A case differs from a field by its form**: a field is a name followed by a type, a case is a name alone or followed by a parenthesis.
- **Cases are written at the top of the file.** A file declares fields or cases, never both.
- **Construction** is written like a function call: `Shape.circle(5)`, `Shape.empty`. Inside the file itself, the short name is enough.
- **Visibility.** `pub` applies to each case. A sum type with a private case can only be built and matched in its file.
- **Matching** is done with `switch` (section 11). It is exhaustive.

A struct or a sum type takes no parameter in this version, neither an integer nor a type.

### 6.6 Results

`E!T` is the type of a function that returns a `T` or an error `E`, never both.

- **`E` is always written.** It is an ordinary declared type: a struct or a sum type. There are no error sets.
- **`T` is neither `E` nor itself a result.** A value is therefore never both at once.
- **Returning a value or an error needs no special syntax.** `E!T` contains the values of `E` and those of `T`, so the subtyping rule accepts both. One writes `return ParseError.too_long`, or `port` as the last expression.

The word "error" does not appear at the place of the return: the name of the type says it. Results are used with `try` and `catch` (section 13).

### 6.7 Function types

A function may be passed as a parameter to another function, provided it is known at compile time.

```
fn apply(values [4]Byte, transform fn(Byte) Byte) [4]Byte { … }
```

- **Its type** is a signature without the names: `fn(Byte) Byte`. An alias may name it.
- **Only for a parameter.** This type cannot be written for a variable, a field, an element or a result. A function is never stored, and it captures no variable.
- **By name.** A function is passed by writing its name. There are no anonymous functions.
- **What is accepted**: a function that can be called with the promised arguments, and whose result is accepted as the promised result.
- **What cannot be passed**: a function provided by the language, such as `Integer.min`, which has no single signature; and, in this version, a function with integer parameters.
- **An exported function takes no function parameter**: the host cannot provide one.

The compiler produces one version of the receiving function per function received: the call graph stays exact, and the cost is zero. One limit: the promised result is fixed, so if the function passed returns a narrower range, the caller does not know it.

### 6.8 Subtyping

One rule: a type is accepted in place of another if all its values are also values of the other.

- **Integers**, by inclusion of ranges: an `Integer in 0..5` is accepted as an `Integer in 0..10`.
- **Lengths**, by inclusion of length ranges: a `[4]Byte` is accepted as a `[0..16]Byte`.
- **Language types**, element by element, for arrays, bounded lists and results. A `T` or an `E` is also accepted as an `E!T`.
- **Declared types.** A struct or a sum type is accepted only in place of itself.

The rule is safe because everything is copied. When representations differ, the conversion re-encodes each element; its cost is proportional to the size, hence bounded.

### 6.9 Equality and order

- **`==` and `!=` are available on every type.** Two values are equal if they have the same form and the same contents. Two bounded lists are equal if they have the same length and equal elements, one by one.
- **Equality cannot be redefined**, and its cost is bounded: it is proportional to the size of the values.
- **Order.** `<`, `<=`, `>` and `>=` are reserved for integers. For a struct, order is a domain choice, written in a function.

### 6.10 What does not exist

- **No floating point.** Its results can differ from one machine to another, which would break determinism.
- **No `string` type.** A text is an array of bytes, or a bounded list of bytes when its length varies. Lana knows only bytes: it does not validate UTF-8.
- **No generic types.** The author of a program defines neither a type nor a function parameterised by a type. The compound types a language cannot do without are provided by the language itself: the array, the bounded list and the result.
- **No optional type.** The absence of a value is expressed by a declared sum type or by an error.

## 7. Literals

### 7.1 Numbers

A number is written in decimal, in hexadecimal, or as a byte literal. In all three cases it is an integer whose range contains only its value.

- **Decimal**: `1000`. No leading zero, except for `0` itself.
- **Hexadecimal**: `0xFF`. The prefix is lowercase and the digits are uppercase.
- **The separator `_`** is placed between two digits: `1_000_000`, `0xFFFF_FFFF`.
- **Byte literal**: `'a'` is 97. It is used to compare and compute on bytes, as in `byte in 'a'..'z'` or `byte - '0'`. Its content follows the rules of text literals: a single printable ASCII character, or a single escape. The apostrophe is written `\'` and the double quote as is; in a text, it is the reverse.

There is no binary or octal notation in this version, and no bitwise operator.

### 7.2 Text

A text literal is written between double quotes, on a single line. It is an array of bytes: `"abc"` is a `[3]Byte`, and `""` is a `[0]Byte`. It is accepted wherever a larger list is expected.

- **Allowed characters** are the printable ASCII characters, from the space to `~`. Outside escapes, one written character is one byte.
- **Six escapes**: `\\`, `\"`, `\n`, `\r`, `\t`, and `\xNN` for any other byte. Any other escape is rejected.
- **`\xNN`** is written with exactly two hexadecimal digits, in uppercase: `\x7F`, never `\x7f`.
- **One byte, one spelling.** `\xNN` is rejected for a byte that has another spelling: one writes `A` and not `\x41`, `\n` and not `\x0A`. Two equal literals are therefore written the same way.
- **No `\u{…}`.** An `é` is written by its bytes: `"\xC3\xA9"`.

What this costs: an accented text is unreadable in the source, nobody checks UTF-8 bytes written by hand, and a long text stays on one line.

## 8. Constants and variables

`const` declares a constant, and `var` a variable that can be modified. The declaration has the form `name type`.

```
const limit = 8 * 64                  // constant, inferred type: range 512..512
var month Integer in 1..12 = 3        // variable: type and initial value
month = 4                             // modification
```

- **A constant or a variable always receives a value.** There is no default value.
- **Its type may be inferred** from its initial value: `var ready = false`, `var copy = other`.
- **Exception: an integer variable born from a literal or a calculation writes its type.** An exact calculation has a range, not a type: `var count = 0` would have the range `0..0` and could never change.
- **A variable keeps the type received at its declaration.**
- **A typo does not create a variable.** `totl = total + 1` is rejected: without `var`, `totl` must already exist.
- **Parameters and captures are constants.**
- **A modification stays local.** A variable is visible only in its function, and nothing else can designate it.
- **A file declares no `var`.**
- **A `var` that is never modified is rejected**: it should be a `const`. **A constant that is never used is rejected.**

## 9. Functions

- **`fn`** declares a function. `pub fn` makes it visible outside its file.
- **Parameters** are written `name type`, without punctuation.
- **The result type follows the closing parenthesis**, without `->`. It is mandatory: every function returns a value.
- **The result is the last expression of the body.** A `return` may also leave the function earlier.
- **A `?` may end the name of a function**, only if the function returns a `Boolean`. It is never mandatory.

```
// geometry/rectangle.lana defines Geometry.Rectangle

const Length = Integer in 0..1000
const Area = Integer in 0..1000000

pub fn area(width Length, height Length) Area {
  width * height
}

pub fn perimeter(width Length, height Length) Integer in 0..4000 {
  const sum = width + height
  sum * 2
}

pub fn square?(width Length, height Length) Boolean {
  width == height
}
```

### 9.1 Integer parameters

A function may take as a parameter an integer known at compile time. The same function then serves all sizes and all ranges.

```
const Size = Integer in 1..65535
const Limit = Integer in 0..1000

pub fn last[size Size](values [size]Byte) Byte {
  values[size - 1]
}

fn max[size Size, low Limit, high Integer in low..1000](
  values [size]Integer in low..high
) Integer in low..high { … }
```

- **A list between brackets**, right after the name of the function. Each entry is written `name type`. The list accepts only integers, never a type.
- **Two uses**: the size of an array or the capacity of a list; and a bound that appears in the type of an argument.
- **In the body, it is a constant.** It is read like a value and may appear in a range or a size: `[left + right]Byte`.
- **The constraint is the range.** There is no separate constraint syntax. `Size` starts at 1, so `size - 1` is a valid index. Between two parameters, the range of one mentions the other: `high Integer in low..1000`. The range is an assumption for the body, and an obligation checked at each call.
- **A size is deduced by equality.** The parameter must appear alone in the type of an argument, as in `[size]Byte`.
- **A bound is deduced by covering.** It is the smallest range that contains all the arguments concerned.
- **Otherwise, all of them are written**, in order: `zeros[16]()`.
- **Checked once, for all values.** A parameterised function is checked at its definition, for all the values its ranges allow. If it compiles, every call that respects its ranges compiles too.
- **Affine sizes.** `rows + columns` is a size; `rows * columns` is not. A grid is an array of arrays.

Limits: an exported function has no integer parameter, since the host cannot provide one; and types take no parameter in this version.

## 10. Expressions and operators

### 10.1 Arithmetic

Calculation is exact, and the compiler checks through ranges that each result fits its type. Nothing is tested at run time.

- **Exact calculation.** An expression computes on exact integers. The compiler deduces the range of the result from those of the operands.
- **Checked where a type is written.** The computed range must fit there. Otherwise the code is rejected.
- **No operator stops the program, and none wraps around silently.**
- **Division and remainder.** `a / n` and `a % n` require a dividend whose range is zero or positive, and a divisor whose range is at least 1. On such numbers every rounding convention gives the same result, so there is no rule to remember. The remainder lies between 0 and `n - 1`, and does not exceed `a`.
- **A value that may be negative** is divided after a test on its sign, where the rounding can be read: `-((b - a) / 2)` rounds toward zero.
- **Minimum and maximum.** `Integer.min(a, b)` and `Integer.max(a, b)` have a range computed bound by bound. They narrow a range without a branch.

```
const Rank = Integer in 0..7
const Square = Integer in 0..63
const Count = Integer in 0..999

fn square_index(rank Rank, file Rank) Square {
  rank * 8 + file      // computed range: 0..63, accepted
}

fn average(a Count, b Count) Count {
  (a + b) / 2          // accepted: a + b is at most 1998, and its half at most 999
}

fn next(count Count) Count {
  count + 1            // rejected: the result may be 1000
}
```

### 10.2 Comparisons and logical operators

- **Six comparisons**: `==`, `!=`, `<`, `<=`, `>`, `>=`. A comparison cannot be chained: `a < b < c` is rejected.
- **Membership**: `x in 1..12`.
- **Three logical operators**, written as words: `and`, `or`, `not`. Their operands are `Boolean` values; no other value stands in for one.
- **The right side is not always evaluated.** The right side of `and` is evaluated only if the left side is true; the right side of `or`, only if the left side is false. The right side is checked knowing the left side, as in `i < values.length and values[i] == x`.

### 10.3 Precedence

From the tightest to the loosest: unary `-`; `*`, `/`, `%`; `+`, `-`; `..`; comparisons and `in`; `not`; `and`, `or`. `and` and `or` cannot be mixed without parentheses.

## 11. Control flow

### 11.1 `if`

```
if (count == 0) {
  …
}

const step = if (count == 0) { 1 } else { 2 }
```

- **The condition is written between parentheses.**
- **An `if` may give a value**: the last expression of each branch. It then always has an `else`.
- **`else if`** chains tests: `if (a) { … } else if (b) { … } else { … }`.
- **Its type is not written.** The compiler computes it from the branches, or checks it where a type is written. It always reaches a single type, or it rejects the code.

The computed type, according to the types of the branches:

- **Two integers.** Each bound is computed separately: the smallest of the lower bounds, the largest of the upper bounds. Above, `step` has the range `1..2`.
- **Two arrays or two lists.** The same rule applies to the length, then to the elements: `"ab"` and `"abc"` give a `[2..3]Byte`.
- **Two `Boolean` values, or twice the same struct or sum type.** It is that type.
- **A branch that leaves the function or the loop** gives no value: the type is that of the other branch.
- **Any other mix** is rejected.

Where a type is written (a typed variable, the result of a function, an argument), the compiler computes nothing: it checks each branch against that type.

### 11.2 `switch`

`switch` matches a value of a sum type. Its type is computed as for `if`.

```
switch (shape) {
  circle |radius| { radius * radius * 314 / 100 }
  square |side| { side * side }
  empty { 0 }
}
```

- **A branch** gives the name of the case, its captures between bars, then a block.
- **Exhaustive, with no `else` branch.** When a case is added, the compiler points at each `switch` to complete.
- **Several cases without data may share a branch**: `red, green { … }`.
- **A capture is a constant.**
- **The name of a case is always short**, even outside the file of its type: the type of the matched value already says where it belongs.

### 11.3 `for`

```
for (values) |value| { … }
for (0..7) |i| { … }
for (0..values.length - 1) |i| { … }
```

- **One sequence**: a list, an array or a range. The capture is written between bars.
- **Over a range**, the capture is a constant that has this range: in `for (0..values.length - 1) |i|`, `values[i]` is accepted without a test. The bounds may be calculations, evaluated on entry.
- **The walk is ascending.** To go down, one computes `7 - i`.
- **The sequence is taken on entry.** The loop walks the value the sequence had on entry, since everything is copied. Modifying the walked list in the body changes neither the number of turns nor the captured values.
- **`break` and `continue`** are allowed, without labels. To leave several loops at once, one extracts a function and uses `return`.
- **Accumulation** is done in a local variable, and needs no test (section 12).

## 12. Range checking

### 12.1 The four ways out

When a calculation is rejected, four ways out exist, all visible in the code:

1. widen the range of the result;
2. narrow the range of the operand;
3. write a test, each branch of which then knows the range: `if (count in 0..998) { … } else { … }`;
4. bring the result back into the range with a calculation: `Integer.min(count + 1, 999)` stops at the bound, and `(count + 1) % 1000` wraps around.

A value enters a range through four doors: a literal, a calculation that fits, a test, or a walk. After that, its type carries the guarantee.

### 12.2 Indices

1. **The walk, without an index**: `for (values) |value| { … }`.
2. **The fixed-size array, with a ranged index**: `board[square]` is accepted if the range of `square` fits in the array.
3. **The bounded list, with a test written once**: in the branch of `if (i < values.length)`, `values[i]` is accepted.

### 12.3 Relational bounds

A bound may mention a local constant, and not only a number. The compiler thus knows the relations between values.

```
const Count = Integer in 0..999

// accepted: in each branch, the difference is positive
fn gap(a Count, b Count) Count {
  if (a >= b) { a - b } else { b - a }
}
```

- **What a bound may mention**: numbers, integer parameters, and constants in scope. Never a `var`.
- **Affine bounds.** A bound is a constant plus multiples of names: `size - 1`, `2 * i + 1`. The product of two names is rejected.
- **Signatures.** The range of a parameter may mention an earlier parameter, and the range of the result may mention the parameters.
- **Leaving scope.** When a constant disappears, the compiler rewrites without it the ranges that mentioned it.

On this fragment, whether one range is contained in another is decidable: the compiler always answers yes or no, by a calculation and not by a heuristic. This is the method of Dependent ML (Xi and Pfenning).

### 12.4 What a test teaches

- **A test adds a fact.** In the branch of `if (a >= b)`, the compiler knows that `a - b` is positive.
- **`and`, `or`, `not`.** In the branch where an `and` is true, both its sides are true. In the branch where an `or` is false, both its sides are false. `not` inverts a comparison.
- **An alternative.** When a test establishes "this or that", like the `else` of an `and` or a `!=`, the compiler keeps only what is true in all cases. Thus `n != 0` gives the range `1..10` to an `n` of range `0..10`.
- **On a `var`, a fact holds only until the next modification.** After `if (i < values.length)`, modifying `i` or replacing `values` erases what the test established. Assigning an element of `values` does not change its length. A constant keeps the fact forever.
- **The type of a `var` is its invariant.** It is all the compiler knows about it on entry to a loop that modifies it, except for an accumulation, and except for its length when the loop only assigns its elements.

### 12.5 Accumulation in a loop

A local variable accumulates in a loop without a test, because the compiler can bound the number of turns.

```
fn total(values [0..16]Byte) Integer in 0..4080 {
  var sum Integer in 0..4080 = 0
  for (values) |value| {
    sum = sum + value
  }
  sum
}
```

The rule: if, at each turn of a loop, a variable changes only by adding or removing a quantity whose range is known, the compiler multiplies this range by the maximum number of turns. It then checks once that the total fits the type of the variable. Here, at most 16 turns and at most 255 per turn give 4080.

- **What counts as accumulation**: `x = x + e`, `x = x - e`, `List.push` and `List.drop_last`, where `e` does not mention `x`. An assignment under an `if` counts as "zero or one time".
- **Nested loops** multiply the numbers of turns.
- **`break`, `continue` and `return`** change nothing: they only reduce the number of turns.
- **After the loop**, the compiler knows the range reached, and not only the declared type. It is exact when each turn adds once and nothing leaves early: after walking an array of `size` elements, a list that started empty has exactly `size` elements.
- **A recurrence, not a search.** The compiler recognises the form, or it applies the ordinary rule.

```
fn large(values [0..16]Byte) [0..16]Byte {
  var result [0..16]Byte = [0..16]Byte{}
  for (values) |value| {
    if (value >= 128) {
      result = List.push(result, value)
    }
  }
  result
}
```

### 12.6 Known limits

- **Addition only.** `x = x * 2` is not an accumulation: it needs a test, or a calculation that brings the result back into the range.
- **The worst case.** The bound is the number of turns multiplied by the largest addition. If both are parameters, their product is not an allowed bound: one of the two must be a number.
- **Counters.** Outside a loop, `count + 1` is rejected like the others: one must say what happens at the maximum.
- **64 bits.** A calculation whose exact result exceeds 64 bits cannot be written, even if it is then brought back into a range.

## 13. Errors

An error is a value, visible in the type of the result (section 6.6).

- **`try`** returns the error to the caller, otherwise gives the value. It is allowed only if the current function declares the same error type.
- **`catch`** receives the error between bars, then gives a replacement value or leaves the function: `parse_port(text) catch |e| { … }`.
- **Nothing else.** No conversion between error types is implicit, and no syntax forces the extraction of the value.

```
const Port = Integer in 1..65535

fn parse_port(text [5]Byte) ParseError!Port { … }

fn connect(text [5]Byte) ParseError!Connection {
  const port = try parse_port(text)
  …
}
```

A failure of the host is not an error of this kind: it is an event (section 2). `E!T` is for pure functions that can fail: a parse, a validation. Lana has no `unreachable`, no way to stop the program, and no exceptions.

## 14. The host boundary

- **Fixed zones.** Each exported function has an input zone and an output zone, at fixed addresses in the memory of the module. The host writes the arguments, calls, then reads the result. It never sends an address.
- **Every input is validated.** Before the function runs, the code produced by the compiler checks that the bytes received form valid values of the declared types: ranges, tags, lengths. Otherwise the call returns "invalid input" without executing anything. The cost is bounded and included in the published bound.
- **A fixed, documented layout**, given below. Inside the module, the compiler remains free of its representation.
- **A description file.** Next to the module, the compiler produces a file that describes the zones, the layout of each type and the published bounds.
- **An interface fingerprint.** The module carries a fingerprint of its interface, and the access code of the host checks it at load time. If a range changes and moves a field, the host knows before the first call.

The published bounds, for each exported function: the maximum memory and the maximum number of operations.

### 14.1 Layout

- **An integer** is written by its value, in the smallest size among 1, 2, 4 and 8 bytes that holds its range, least significant byte first. It is unsigned if its range is zero or positive, and in two's complement otherwise. `Integer in 1000..1255` therefore takes 2 bytes.
- **A `Boolean`** takes one byte: 0 for `false`, 1 for `true`. Any other value is an invalid input.
- **An array**: its elements are contiguous.
- **A struct**: its fields follow one another in the order of their declaration, without padding.
- **A bounded list** starts with its length, encoded as an integer of its range, followed by as many elements as its capacity. Dead elements are zero on output and ignored on input.
- **A sum type** starts with one tag byte, followed by a zone the size of its largest case. Tags follow the order of declaration of the cases, starting at 0. Unused bytes are zero on output and ignored on input.
- **`E!T`** follows the same rule: tag 0 announces the value, tag 1 the error.

## 15. Compilation target

Lana compiles to WebAssembly: a module without imports that exposes only functions. The number of operations is counted in WebAssembly instructions, and memory in bytes of its linear memory, so the host measures in the same units. The first step is a reference interpreter: not a target, but a tool to validate the type checker and its solver.

## 16. Not in this version

Possible later extensions: an index as a second sequence of a `for`, walking two lists in parallel, passing a function with integer parameters, rounding functions to divide a negative number, bitwise operators, binary and octal notations, UTF-8 written directly in a text literal, a loop invariant written by the programmer, insertion in the middle of a list, concatenation and partial copy, types parameterised by integers, sharing of specialised versions, concurrency, fixed point as a library, a direct style translated into a state machine, pure functions provided by the host, an opaque type parameter, definable equality, ranges wider than 64 bits, matching an integer by ranges.
