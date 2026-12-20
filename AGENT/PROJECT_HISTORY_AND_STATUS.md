# Project History, Design Decisions & Current Status

## 1. Current Repository State

- **Local Path:** `D:\UT.CE\HWQ-template`
- **Remote Repository:** `https://github.com/Mohammad-Khoshroo/LaTeX-HWQ-template.git`
- **Latest Verified Commit (before `AGENT/` addition):** `4240756cb33a3b70d306a130d4b6f32bb76b70a2` (`main`)
- **Build & Test Status at `4240756`:**
  - `HW.tex` (`header-type=2`) compiled cleanly with `xelatex -shell-escape`.
  - `QUIZ.tex` compiled cleanly with `xelatex -shell-escape`.
  - `homework.cls` with `header-type=1` and `anonymous` option tested cleanly with minimal variables.
  - `quiz.cls` with `anonymous` option tested cleanly.
  - `README.tex` compiled cleanly to 5-page `README.pdf`.

---

## 2. Git Commit Timeline (From `.git/logs/HEAD`)

1. `8dd473c` — `Fix subfile root detection in VS Code and Overleaf, add workspace settings, and update docs`
2. `fb7f93f` — `Enable rootfileInStatus in workspace settings`
3. `9e9a4aa` — `Add bundled XeLaTeX tool and recipe to workspace settings for zero-config VS Code experience`
4. `bc81634` — `chore: polish template comments, update gitignore, and recompile documentation`
5. `1a36ec6` — `docs: add guide for multi-assignment and collaborative Overleaf setup`
6. `268dbae` — `fix(overleaf): alias pdflatex to xelatex in latexmkrc for foolproof compilation`
7. `6e86e62` — `feat: auto-detect Fonts and Background paths up to 5 nested folder levels`
8. `aacbc1a` — `feat: add header-type flag and modern Header Type 2`
9. `f47b9b8` — `feat: refine header-type=2 layout with side-by-side logos and clean line separation`
10. `1e9fd9b` — `fix(header-type-2): enlarge logos to proportional 1.45cm, center on line, and keep instructor on single line`
11. `de814ef` — `feat(header-type-2): extend header into margins for 2cm logos and single-line layout`
12. `1093ea5` — `feat(header-type-2): larger title font, reduced line spacing, and move deadline under instructor`
13. `08b9dba` — `feat: add quiz.cls document class for quizzes and short tests`
14. `ec45771` — `feat(quiz): add student info lines (exam time, name, student ID) under header`
15. `f5196db` — `docs: update README with quiz.cls documentation, header-type-2, and multi-level font locator`
16. `9fea309` — `feat: add sample QUIZ.tex master template for quiz assignments`
17. `4240756` — `docs: add comprehensive metadata variables and command reference to READMEs; fix homework.cls anonymous and fallback handling`

---

## 3. Key Design Decisions Made With the User

1. **Header Type 2 Layout Tuning (`homework.cls`):**
   - The user explicitly asked for large logos without wrapping single-line course/designer titles.
   - Achieved by centering a wider container (`\dimexpr\linewidth + 2.6cm\relax`) into the left/right margins, placing `2.0cm` side-by-side logos (`utlogo`, `eng_logo`, raised `3.2mm`), large bold title/assignment row, tight `0.6mm` gap before a `0.9pt` rule, and moving the deadline directly underneath the instructor (`مدرس`) on one side with designers (`طراحان`) in magenta on the opposite side.
2. **Quiz Class Design (`quiz.cls` & `QUIZ.tex`):**
   - Built from a separate classic quiz class template provided by the user, upgraded with:
     - `framed` package support for `\answerbox{...}`.
     - Multi-level font locator for `IRZar.ttf` and `IRLotusICEE_*.ttf`.
     - Safe `\ifdefined` checks for all metadata variables.
     - 3 student-info lines under the header (`زمان پاسخگویی:` via `\quiztime`/`\eventtime`, `نام و نام خانوادگی:`, `شماره دانشجویی:`), toggleable via `nostudentinfo`.
     - `\AtBeginDocument{\renewcommand{\maketitle}[0]{\makeheader}}`.
3. **Header Type 3 Status (Cancelled):**
   - Earlier in development, a placeholder for `header-type=3` was added to `homework.cls` (lines 468–526, falling back to Header Type 1).
   - On `2026-11-14`, the user explicitly decided to skip Header Type 3 and concluded the initial scope ("مدل سوم رو بیخیالش ... فعلا همین هست و تموم شد پروژه").
   - Do **not** implement Header Type 3 unless the user sends a new design specification for it.

---

## 4. What a Future Agent Should Verify First

If the user asks to modify or extend the project in a new conversation:
1. Check `git status` and `git pull origin main` (if working across devices).
2. Read the target `.cls` (`homework.cls` or `quiz.cls`) and verify whether any metadata variable or option is affected.
3. Compile **both** `HW.tex` and `QUIZ.tex` (plus a quick test for `header-type=1` or `anonymous` if `homework.cls` changed).
4. Delete all temporary build outputs before committing, and update `README.md` + `README.tex` + `README.pdf` if user-facing options/commands changed.
