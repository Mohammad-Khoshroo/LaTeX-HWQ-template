# Agent Handoff & Onboarding Guide (`LaTeX-HWQ-template`)

> **Purpose:** This `AGENT/` directory contains everything a new AI Agent needs to immediately understand the **LaTeX-HWQ-template** repository, avoid known LaTeX/XePersian/TeX Live pitfalls, follow the user's exact workflow preferences, and continue work with zero errors after the previous conversation is deleted.

---

## 1. Quick Project Overview

- **Project Name:** University Homework & Quiz LaTeX Template (`LaTeX-HWQ-template`)
- **Repository Root (Local):** `D:\UT.CE\HWQ-template`
- **Git Remote (`origin`):** `https://github.com/Mohammad-Khoshroo/LaTeX-HWQ-template.git`
- **Default Branch:** `main`
- **Author / Maintainer:** Mohammad Khoshroo (`mvkhoshroo83@gmail.com` / `mvrkhoshroo83@ut.ac.ir`)
- **Target Use Case:** Bilingual (Persian/English) university homework assignments (`homework.cls` + `HW.tex`) and quizzes/short tests (`quiz.cls` + `QUIZ.tex`), originally tailored for the University of Tehran and designed to be course-agnostic.

---

## 2. Recommended Reading Order for a New Agent

Read these files in order before editing any `.cls`, `.tex`, or build file:

1. **[AGENT/README.md](README.md)** *(this file)* — Project identity, user preferences, and operational rules.
2. **[AGENT/ARCHITECTURE.md](ARCHITECTURE.md)** — Exact file layout, both document classes (`homework.cls`, `quiz.cls`), options, metadata macros, and commands.
3. **[AGENT/BUILD_AND_GOTCHAS.md](BUILD_AND_GOTCHAS.md)** — Mandatory build commands, TeX Live / XePersian / `subfiles` / `minted` pitfalls, and known quirks in `.cls` files.
4. **[AGENT/PROJECT_HISTORY_AND_STATUS.md](PROJECT_HISTORY_AND_STATUS.md)** — Complete git commit history, design decisions (including Header Type 1/2/3 status), and pre-edit verification checklist.

---

## 3. User Preferences & Non-Negotiable Workflow Rules

Follow these conventions strictly in every future task on this repository:

1. **Communication Language:** Communicate with the user in **Persian (فارسی)** (concise, direct, and clear), unless they ask for English. Code, comments, and `README.md`/`README.tex` follow the repository's existing bilingual conventions (`README.md` is English + Persian examples; `README.tex` is pure English to avoid XePersian verbatim font issues).
2. **Always Clean Temporary Compilation Artifacts:**
   - Whenever you compile `.tex` files for testing or preview, **always delete** all temporary build artifacts afterwards (`.aux`, `.log`, `.out`, `.synctex.gz`, `.idx`, `.mst`, `.fls`, `.fdb_latexmk`, `.xdv`, `missfont.log`, `_minted*/`, and any temporary test `.tex`/`.pdf`/`.png` files).
   - Never leave stray test files in the repo root or `Q-A/`. Check `git status` before finishing.
3. **Keep Documentation Synchronized:**
   - Whenever you add/modify document class options, header layouts, commands, or metadata macros, update **both** `README.md` and `README.tex`, and recompile `README.tex` into `README.pdf` (cleaning up `README.aux`, `README.log`, `README.out`, `README.synctex.gz` afterwards).
4. **Git Discipline:**
   - Use clean, descriptive commit messages (Conventional Commits style is already used in git history: `feat:`, `fix:`, `docs:`, `chore:`).
   - Only commit and push when clean; never commit `LaTeX-build/` or minted cache folders (`.gitignore` already ignores them).
5. **Windows PowerShell 5.1 Environment:**
   - Commands run in Windows PowerShell 5.1 (not bash). Use `;` instead of `&&` or `||`.
   - Always preserve UTF-8 encoding (including Persian characters and Zero-Width Non-Joiners `\u200c`) when editing `.cls` or `.tex` files.

---

## 4. First Commands to Run in a New Session

Before making changes, inspect the current workspace state cleanly:

```powershell
git status
git log -n 5 --oneline
```

And to verify compilation works on the host machine:

```powershell
xelatex -synctex=1 -interaction=nonstopmode -shell-escape HW.tex
xelatex -synctex=1 -interaction=nonstopmode -shell-escape QUIZ.tex
Remove-Item HW.aux, HW.log, HW.out, HW.pdf, HW.synctex.gz, QUIZ.aux, QUIZ.log, QUIZ.out, QUIZ.pdf, QUIZ.synctex.gz -Force -ErrorAction SilentlyContinue
```
