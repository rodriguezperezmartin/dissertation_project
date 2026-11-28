# Coursework Structure Standard

This is the canonical folder/file structure to use for **every course and every week**, going forward. Apply this automatically when new courses or weeks are created — do not wait to be asked.

## Course Level
```
coursework/<COURSE_CODE>/
├── course_overview.md      # ONE per course — quick-scan study guide
└── weekNN/                 # one folder per week, lowercase, zero-padded (week01, week02, ... week12)
```

`course_overview.md` contains:
- Instructor, institution, credits, semester
- Course description
- Aggregate learning objectives (rolled up across all completed weeks)
- Weekly Map table (week → topic/focus → status → link to that week's study guide)
- Capstone tie-ins (which weeks/sources feed the capstone)
- Links to `feedback_log/feedback_tracker.md` and the repo `README.md`

## Week Level
```
weekNN/
├── learning_objectives.md   # the ONE overview/study guide for this week
├── study_notes/             # ALL study notes, reading summaries, professor materials/transcripts, study aids, prep plans, reference files
├── assignments/             # homework only: discussion threads, peer replies, papers, completed quizzes, final submissions (markdown)
├── feedback/                # markdown conversions of professor feedback
└── original_src_files/      # archived original uploads (docx, pdf, etc.) — nothing else goes here
```

Rules:
1. **One overview file per week** — `learning_objectives.md`. It contains: Overview, Learning Outcomes, and a **Quick Links** section pointing to that week's `study_notes/`, `assignments/`, `feedback/`, `original_src_files/`, and back up to `course_overview.md`.
2. **`assignments/`** holds only homework and graded or submitted work: discussion posts and replies, papers, completed quizzes, and final submissions — always converted to markdown (using [assignment_apa7_template.md](assignment_apa7_template.md)). Study aids, reading summaries, and planning documents do **not** go here.
3. **`feedback/`** holds professor feedback, converted to markdown.
4. **`original_src_files/`** holds the original uploaded file for anything in `assignments/` or `feedback/` (docx, pdf, etc.), so the markdown version can cite it as `**Source:**`. If a week has no uploads yet, keep an empty folder (with `.gitkeep`) so the structure stays visible.
5. Filenames inside `weekNN/` subfolders **drop the week number** (e.g. `study_notes/book_notes_wilson_bureaucracy.md`, not `week6_book_notes_wilson_bureaucracy.md`) since the folder path already encodes the week.
6. **`study_notes/`** holds everything the student studies or prepares from: reading summaries and study notes, professor introductions, wrap-ups, and video transcripts, study aids, prep plans, and reference PDFs or templates. **Every week has a `study_notes/` folder**, even if it starts empty (with `.gitkeep`).

## When Adding a New Course
1. Create `coursework/<COURSE_CODE>/course_overview.md` from this pattern.
2. Create `weekNN/` folders as weeks start, each with the five items above (`study_notes/` included).
3. Update the repo `README.md` index and `PROJECT_STATUS.md` Session Log.

## Maintenance
See `PROJECT_STATUS.md` §7 "Standing Maintenance Rule" for what to update automatically whenever new coursework is added.
