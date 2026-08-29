# Installation

The package is made of **two files that must always travel together**:

| File | Role |
|------|------|
| `trainmap.sty` | LaTeX wrapper — enables `\usepackage{trainmap}`. |
| `tikzlibrarytrainmap.code.tex` | The implementation — loaded by `\usetikzlibrary{trainmap}`. |

## Option A — from CTAN (once published)

When the package is installed from CTAN by your distribution's package manager,
everything is handled for you; just `\usepackage{trainmap}`.

## Option B — next to your document (quickest)

Copy **both** files into the same folder as your `.tex` file and compile with
`pdflatex`. LaTeX searches the document's own directory first, so nothing further
is needed.

## Option C — into your personal texmf tree (available everywhere)

```bash
# 1. Locate your personal texmf root
kpsewhich -var-value TEXMFHOME
#   Linux/macOS: usually ~/texmf
#   Windows/MiKTeX: usually C:\Users\<user>\AppData\Roaming\MiKTeX

# 2. Create the destination and copy BOTH files
mkdir -p "$(kpsewhich -var-value TEXMFHOME)/tex/latex/trainmap"
cp trainmap.sty tikzlibrarytrainmap.code.tex \
   "$(kpsewhich -var-value TEXMFHOME)/tex/latex/trainmap/"

# 3. Refresh the filename database
mktexlsr                 # TeX Live
initexmf --update-fndb   # MiKTeX (or use the MiKTeX Console)
```

## Loading it

```latex
\usepackage{trainmap}        % as a LaTeX package
% or, if TikZ is already loaded:
\usetikzlibrary{trainmap}    % as a TikZ library
```

## Editor completion (TeXstudio / TeXworks)

The repo ships `trainmap.cwl`, a completion word list. Copy it to your editor's
user-completion folder so the custom commands and keys stop being flagged as
unknown. On Windows/TeXstudio that is:

```
%AppData%\Roaming\texstudio\completion\user\
```
