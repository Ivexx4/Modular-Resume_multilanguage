## Multilingual Support 🌍

This fork extends the original template with single-file multilingual macros (`\setlang{<code >}{<text>}`) in `components/commonheader.sty`, allowing parallel maintenance of **Portuguese (`pt`)**, **English (`en`)**, and any additional languages without duplicating component files.

### Building Specific Language Versions (LuaLaTeX)

Set `\providecommand{\lang}{pt}` in your main `.tex` file or override `\lang` directly from the CLI:

```bash
lualatex -jobname=resume_pt "\def\lang{pt}\input{main.tex}"
lualatex -jobname=resume_en "\def\lang{en}\input{main.tex}"