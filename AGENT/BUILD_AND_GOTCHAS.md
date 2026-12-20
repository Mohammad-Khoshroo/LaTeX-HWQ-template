# Build Instructions, Gotchas & Known Technical Quirks

Read every item here before running builds or editing `.cls` / `.tex` files. Almost all of these reflect real failures debugged in earlier sessions.

---

## 1. Mandatory Compilation Pipeline

1. **Always use `xelatex` (never `pdflatex`)** because `homework.cls` and `quiz.cls` use `xepersian` + `fontspec` with TrueType Persian fonts.
2. **Pass `-shell-escape`** when compiling homework documents or anything containing `minted` code blocks (requires Python 3 + `pygments` installed locally).
3. **Two passes** are often required on a clean build for `hyperref` labels/outlines (`Rerun to get /PageLabels entry` / `Rerunfilecheck Warning`).

Standard commands from the repository root (`D:\UT.CE\HWQ-template`):

```powershell
# Compile HW template
xelatex -synctex=1 -interaction=nonstopmode -shell-escape HW.tex

# Compile Quiz template
xelatex -synctex=1 -interaction=nonstopmode -shell-escape QUIZ.tex

# Compile English documentation PDF
xelatex -synctex=1 -interaction=nonstopmode README.tex
```

`latexmkrc` is configured for Overleaf and `latexmk` so even if Overleaf defaults to `pdflatex`, `$pdflatex` is aliased to `xelatex -synctex=1 -interaction=nonstopmode -shell-escape %O %S` and `$pdf_mode = 5`.

---

## 2. Critical LaTeX / XePersian Gotchas (Do Not Reintroduce!)

### Gotcha A: XePersian Overrides `\maketitle`
- **Problem:** `xepersian` redefines `\maketitle` inside `\AtBeginDocument` to use standard LaTeX `\title`/`\author`, throwing `! LaTeX Error: No \title given.` if a document calls `\maketitle` instead of `\makeheader`.
- **Existing Fix:** Both `homework.cls` (lines 593–595) and `quiz.cls` (lines 337–339) include:
  ```latex
  \AtBeginDocument{%
    \renewcommand{\maketitle}[0]{\makeheader}%
  }
  ```
- **Rule:** Never remove this `\AtBeginDocument` binding or define `\maketitle` only before `\begin{document}`.

### Gotcha B: `\providecommand` vs `\ifdefined` for Metadata Macros
- **Problem:** If a class pre-declares `\newcommand{\eventclass}{...}` or `\providecommand{\eventclass}{...}` before the user's preamble, then `\newcommand{\eventclass}{...}` in the user's `.tex` file throws `! LaTeX Error: Command \eventclass already defined.` Conversely, expanding `\eventclass` directly in `\makeheader` without guarding throws `! Undefined control sequence.` when omitted.
- **Rule:** Never pre-declare user metadata macros in `.cls` files. Always check them dynamically inside `\makeheader` using `\ifdefined\macro ... \fi` and empty checks `\ifx\macro\@empty`.

### Gotcha C: Compiling Subfiles Directly From Inside `Q-A/`
- **Problem:** Running `xelatex Q1-2.tex` directly with CWD = `D:\UT.CE\HWQ-template\Q-A` without VS Code / root resolution can fail in two ways:
  1. TeX Live 2026 ships an unrelated global CTAN `homework.cls` (`texmf-dist/tex/latex/homework/homework.cls`, which loads `einfart`/`ctex`/`SourceHan` fonts!) and picks it up if `../homework.cls` isn't found in CWD (`Q-A/`).
  2. Even with `TEXINPUTS=..;`, `HW.tex` executes relative to CWD, so `./Fonts/` resolves differently if compiled from the wrong working directory.
- **Rule:** Always compile the master file (`HW.tex`) from the repository root (`D:\UT.CE\HWQ-template`). Keep `% !TeX root = ../HW.tex` at the top of subfiles and keep `"latex-workshop.latex.rootFile.useSubFile": false` in `.vscode/settings.json`.

### Gotcha D: `README.tex` Uses `fancyvrb`, NOT `minted` or `markdown`
- **Problem:** Originally `README.tex` used `\usepackage{markdown}` and `\usepackage[]{minted}`, which caused `minted` v3 write errors (`Cannot write "default" style file outside working directory, TEXMFOUTPUT, and TEXMF_OUTPUT_DIRECTORY`) and missing-character warnings when mixing Persian verbatim inside English `article`.
- **Existing Fix:** `README.tex` now uses pure English + `fancyvrb` (`\begin{Verbatim}[frame=lines,framesep=2mm,...]`) so it compiles cleanly in a single `xelatex` pass without Python/`-shell-escape`. Keep Persian examples in `README.md`.

### Gotcha E: `framed` Package in `homework.cls` vs `quiz.cls`
- `quiz.cls` loads `\RequirePackage{framed}` (line 51), so `\answerbox{...}` works out of the box.
- **Warning:** In `homework.cls`, `\answerbox` is defined at lines 322–325 (`\begin{framed}...\end{framed}`), **but `homework.cls` does not currently load `\RequirePackage{framed}`** (lines 29–78). If anyone uses `\answerbox` inside a `homework` document, add `\RequirePackage{framed}` to `homework.cls` (or `\usepackage{framed}` in the `.tex` file) and verify compilation.

---

## 3. Existing Minor Quirks in `homework.cls` (Be Aware Before Editing)

These exist in the current `homework.cls` (`4240756`) — do not get surprised by them in compiler logs:

1. **Incomplete `\ifx` Warning in Logs:**
   - Line 127–135 in `\question` has `\ifx\writtensection\undefined{} ... \else \if\writtensection0 ... \fi` (one `\fi` closes `\if`, leaving `\ifx` open until `\end{document}`), producing `(\end occurred when \ifx on line ... was incomplete)` in XeLaTeX logs. Only fix if modifying `\question`, and test thoroughly if touched.
2. **`\section` Redefined Twice:**
   - Line 245 sets `\renewcommand{\section}[0]{\question}`, then line 307 overwrites it with `\renewcommand{\section}[0]{\solution}`. Existing `.tex` templates call `\question` and `\solution` directly.
3. **Duplicate `geometry` Loading:**
   - Line 32 loads `\RequirePackage[a4paper, total={6in, 9.5in}]{geometry}`, line 34 repeats `\RequirePackage{geometry}`, and line 100 runs `\geometry{letterpaper, portrait, margin=0.8in}`. Header Type 2's `\dimexpr\linewidth + 2.6cm\relax` centering is tuned around this exact page geometry; do not alter page margins casually without visually inspecting `HW.tex`.

---

## 4. Cleanup Checklist After Any Test Build

Run this after testing `HW.tex`, `QUIZ.tex`, or `README.tex` so the repo stays clean:

```powershell
Remove-Item *.aux, *.log, *.out, *.synctex.gz, *.idx, *.mst, *.fls, *.fdb_latexmk, *.xdv, missfont.log -Force -ErrorAction SilentlyContinue
Remove-Item HW.pdf, QUIZ.pdf -Force -ErrorAction SilentlyContinue
git status
```

*(Keep `README.pdf` tracked in git because it is committed as the compiled English guide, and only clean its auxiliary files.)*
