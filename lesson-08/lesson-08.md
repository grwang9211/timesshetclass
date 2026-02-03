# Lesson 08 — Git Workflow + Review
Timebox: 20–25 minutes
Goal: Practice full Git cycle and review app flow.

Prereqs
- Lessons 1–7 complete.

Steps
1) Status and diff (5 min)
   - `git status`
   - `git diff` (optional) to review recent changes.

2) Make a tiny change (5–7 min)
   - Update `README.md` with a short description of API and UI.
   - Or add a comment in `app.js` explaining fetch flow.

3) Stage and commit (5 min)
   - `git add .`
   - `git commit -m "Document app flow"`

4) Push (2–3 min)
   - `git push`
   - Confirm on GitHub.

5) Review full flow (5 min)
   - In browser: submit a log, see table update.
   - Explain path: Form → JS fetch → Express POST → SQLite insert → GET → render.

Concept checkpoints
- What does `git status` tell you?
- Why commit small, meaningful changes?
- How do you verify a change deployed to Codespaces/GitHub?

Practice
- Student creates a branch `git checkout -b cleanup-css`, edits CSS, commits, pushes, and opens a pull request (walk them through UI if time allows).
