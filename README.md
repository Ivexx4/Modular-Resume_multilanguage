## Multilingual Support 🌍

This fork extends the original template with single-file multilingual macros (`\setlang{<code>}{<text>}`) in `components/commonheader.sty`, allowing parallel maintenance of **Portuguese (`pt`)**, **English (`en`)**, and any additional languages without duplicating component files.

```latex
\setlang{pt}{Educação}\setlang{en}{Education}
```

### Building Specific Language Versions (LuaLaTeX)

Set `\providecommand{\lang}{pt}` in your main `.tex` file or override `\lang` directly from the CLI (run from `resume-general/`):

```bash
lualatex -interaction=nonstopmode -halt-on-error Ivo_Rosa.tex
lualatex -interaction=nonstopmode -halt-on-error "\providecommand{\lang}{en}\input{Ivo_Rosa.tex}"
```

This produces `Ivo_Rosa.pdf` (Portuguese) and `_check_en.pdf` (English).

### Structure (one file per item)

```
resume-general/Ivo_Rosa.tex      # main file: comment/uncomment \subimport lines to choose content
components/
  background.tex, skills.tex     # header and skills
  education/                     # one file per degree
  certifications/<provider>/     # _header.tex + one file per certificate
  events/                        # one file per event, workshop or competition
  experiences/, projects/        # one file per item (still template placeholders)
  awards/
```

### Adding a certificate

Create `components/certifications/<provider>/<slug>.tex` with a single line:

```latex
\certitem[optional info, e.g. 8 h]{Certificate name}%
```

and add a matching `\subimport` line inside the provider's `certlist` block in the main file.
Use `\setlang{pt}{...}\setlang{en}{...}` inside the name when it needs translating.
