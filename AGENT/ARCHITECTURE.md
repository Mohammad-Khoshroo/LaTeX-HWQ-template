# Technical Architecture & File Reference

## 1. Repository File Map

| Path | Role | Notes |
| :--- | :--- | :--- |
| `homework.cls` | Main homework document class (602 lines) | Supports `header-type=1`, `header-type=2`, fallback `header-type=3`, `anonymous`, `newpage`, `largemargins`, XePersian (`XB Niloofar`), `minted`, `subfiles`. |
| `quiz.cls` | Quiz / short-exam document class (346 lines) | Supports student info block (`\quiztime`, name, student ID), `nostudentinfo`, `anonymous`, `newpage`, `largemargins`, `framed` `\answerbox`, XePersian (`IRZar` + `IRLotusICEE_Bold`). |
| `HW.tex` | Master homework template | Configured with `header-type=2`, TikZ libraries, `compileanswers` boolean, and `\subfile{Q-A/...}` includes. |
| `QUIZ.tex` | Master quiz template | Demonstrates `\maketitle`, `\question`, `\question*{...}`, `\answerbox{...}`, and `alphaparts`. |
| `Q-A/` | Modular homework question subfiles | Contains `Q0.tex`, `Q1-2.tex`, `Q2-2.tex`, `Q3-2.tex`, `Q4-2.tex`, `Q5-2.tex`, `Q6-2.tex`. Each starts with `% !TeX root = ../HW.tex` and `\documentclass[../HW.tex]{subfiles}`. |
| `Fonts/` | Bundled TrueType Persian fonts | Holds *XB Niloofar*, *IRZar*, *IRLotusICEE*, etc., allowing zero-install Overleaf and local builds. |
| `Background/` | High-resolution logos | Contains `utlogo` and `eng_logo` used in `homework.cls` headers. |
| `latexmkrc` | Overleaf & `latexmk` build config | Forces XeLaTeX (`$pdf_mode = 5`) with `-shell-escape` for both `$pdflatex` and `$xelatex`. |
| `.vscode/settings.json` | VS Code LaTeX Workshop config | Outputs build files to `%DIR%/LaTeX-build`, forces 2-pass `xelatex` with `-shell-escape`, sets `useSubFile: false` so `HW.tex` is always compiled. |
| `.gitignore` | Git ignore rules | Ignores `LaTeX-build/`, `*.aux`, `*.log`, `*.out`, `*.synctex.gz`, `_minted*/`, `*.minted`, `.vscode/*` (except `!.vscode/settings.json`). |
| `README.md` | Comprehensive repository guide | Primary Markdown documentation with tables for options, metadata macros, commands, Overleaf, VS Code, and TeXworks. |
| `README.tex` & `README.pdf` | Standalone English PDF documentation | Uses `article` + `fancyvrb` (`Verbatim`) for clean 5-page PDF generation without `minted`/`xepersian` overhead. |
| `AGENT/` | Agent handoff documentation | Persistent technical context for future AI Agent sessions. |

---

## 2. Document Class Options

| Option | Class(es) | Behavior |
| :--- | :--- | :--- |
| `largemargins` | `homework`, `quiz` | Skips `fullpage` package so wider grading margins remain. |
| `newpage` | `homework`, `quiz` | Inserts `\newpage` before each `\question`, `\question*`, `\question#`, `\solution`, `\solution*`. |
| `anonymous` | `homework`, `quiz` | Replaces the official header with an anonymized header (in `quiz.cls`, places it on its own page and calls `\newpage`; in `homework.cls`, renders a minimal centered title/date header). |
| `header-type=1\|2\|3` | `homework` | Also accepts `headertype=1\|2\|3` and `header-type-1\|2\|3`. Defaults to `1`. Can also be changed in preamble via `\setheadertype{...}` or `\newcommand{\headertype}{...}`. |
| `nostudentinfo` | `quiz` | Hides the 3-line student info block (زمان پاسخگویی، نام و نام خانوادگی، شماره دانشجویی) under the quiz header. |

---

## 3. Header Designs in `homework.cls`

- **Header Type 1 (`header-type=1`, Default):**
  - Classic centered 3-column banner (`0.2\linewidth` + `0.59\linewidth` + `0.2\linewidth`) with `eng_logo` on one side and `utlogo` on the other, "به نام خدا", course + semester, assignment type + number, contributor (`\eventcntrbs` linked to `\hwemail`), and deadline + optional `(\href{\eventcourselink}{صفحه درس})`, followed by `\hrule`.
- **Header Type 2 (`header-type=2`, Used in `HW.tex`):**
  - Modern horizontal wide layout extending into the page margins via `\begin{minipage}{\dimexpr\linewidth + 2.6cm\relax}`.
  - Features large `height=2.0cm` side-by-side logos (`utlogo` and `eng_logo` raised by `3.2mm`) on one side, and on the other side:
    - Top row: bold `\LARGE` `\eventclass` and `\eventtype \eventnum` separated by a `0.9pt` horizontal `\rule`.
    - Bottom row left/right columns:
      - `مدرس:` (`\eventinstructortype`) `\eventinstructor` with deadline directly underneath (`\eventdatetype` + `\eventdate` or `\eventDeadlineDay`/`Month`/`Year`/`Hour`).
      - `طراحان:` (`\eventcntrbstype`) `\eventcntrbs` in `magenta!85!black` (clickable `mailto:\hwemail` if `\hwemail` is non-empty).
- **Header Type 3 (`header-type=3`):**
  - Currently a **fallback clone of Type 1** (the user decided not to proceed with designing Type 3; see `PROJECT_HISTORY_AND_STATUS.md`).

---

## 4. Metadata Macros Reference

All user metadata macros are **optional** and checked safely via `\ifdefined` / `\ifx...\@empty` inside `\makeheader`:

| Macro | Class(es) | Default / Fallback | Purpose |
| :--- | :--- | :--- | :--- |
| `\eventclass` | Both | None | Course name |
| `\eventtype` | Both | `تمرین شماره` (`homework`) / `کوییز شماره` (`quiz`) | Document type label |
| `\eventnum` | Both | None | Homework or quiz number |
| `\eventname` | Both | None | Topic / subtitle (`quiz.cls` displays `- \eventname` when non-empty) |
| `\eventsemester` | `homework` | None | Semester string (used in Type 1 banner) |
| `\eventinstructor` | `homework` | None | Instructor name(s) (Type 2) |
| `\eventinstructortype` | `homework` | `مدرس` | Custom label before `\eventinstructor` |
| `\eventcntrbs` | Both | None | TA / designer / instructor line |
| `\eventcntrbstype` | `homework` | `طراحان` | Custom label before `\eventcntrbs` (Type 2) |
| `\hwemail` | `homework` | None | Email for `mailto:` hyperlink on `\eventcntrbs` |
| `\eventdatetype` | Both | `آخرین مهلت تحویل:` (`homework`) / `تاریخ برگزاری:` (`quiz`) | Prefix label before date |
| `\eventdate` | Both | None | Unified date string (overrides granular deadline parts in `homework.cls` when defined) |
| `\eventDeadlineDay`, `\eventDeadlineMonth`, `\eventDeadlineYear`, `\eventDeadlineHour` | `homework` | None | Granular deadline components; `\eventDeadlineHour` renders in `\hbox{\setlatin...}` |
| `\eventcourselink` | `homework` | None | Adds `(\href{\eventcourselink}{صفحه درس})` in Type 1 |
| `\quiztime` / `\eventtime` | `quiz` | None | Allowed duration on the first student-info line |
| `\quiztimelabel` | `quiz` | `زمان پاسخگویی:` | Custom label for exam duration |
| `\studentnamelabel` | `quiz` | `نام و نام خانوادگی:` | Custom label for student name |
| `\studentidlabel` | `quiz` | `شماره دانشجویی:` | Custom label for student ID |

---

## 5. Smart Asset & Font Locators

Both classes search multiple relative directory depths automatically so nested subfolders (e.g. `HW1/HW.tex` or `HW1/Q-A/Q1.tex`) find assets without manual path edits:

- **`homework.cls`:**
  - `\hwFontPath`: checks `./Fonts/XB Niloofar.ttf` up to `../../../../Fonts/`.
  - `\hwBgPath`: checks `./Background/eng_logo.png` up to `../../../../Background/`.
- **`quiz.cls`:**
  - `\quizFontPath`: checks `./Fonts/IRZar.ttf` up to `../../../Fonts/`, plus lowercase `./fonts/` and `../fonts/`, falling back to `../Fonts/`.

---

## 6. Commands & Environments

- `\makeheader` and `\maketitle` — Identical via `\AtBeginDocument{\renewcommand{\maketitle}[0]{\makeheader}}`.
- `\question`, `\question*{Title}`, `\question#{Points}` (`homework.cls` only; uses `\numtopersian` for `1..9`).
- `\solution`, `\solution*{Title}`.
- `alphaparts`, `arabicparts`, `\questionpart`.
- `\answerbox{height}` — Framed box (`quiz.cls` loads `framed`; see gotchas for `homework.cls`).
- `\ExternalLink` — TikZ external link icon.
- `\RN{number}` — Uppercase Roman numerals.
- `\questiontype` (`سؤال`), `\solutiontype` (`پاسخ`), `\writtensection` (`0`).
- `\ifcompileanswers` — Declared in `HW.tex` via `\newboolean{compileanswers}` (from `ifthen` loaded by `homework.cls`).
