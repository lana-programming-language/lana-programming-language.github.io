# lanalang.org

**Status: alpha.** No compiler exists yet. This repository holds the website of Lana, served by GitHub Pages at lanalang.org.

The site is static: no build step, no third party. `.nojekyll` makes GitHub Pages serve the files as they are, so that `spec.md` stays plain Markdown.

| Path | Where it comes from |
| --- | --- |
| `index.html` | Written here. The example is coloured by `tools/highlight.mjs` of the identity, never by hand. |
| `spec.md` | A copy of `SPEC.md` of the language repository. |
| `llms.txt` | Written here. It points machine readers to `spec.md`. |
| `tokens.css`, `components/bundle.css`, `fonts/`, `logos/` | Copies from the identity repository. Change them there, never here. |
| `favicon.ico`, `apple-touch-icon.png`, `lana-social-1200x630.png` | Copies from `exports/` of the identity repository. |

After a change to the specification or to the identity, copy the files again.
