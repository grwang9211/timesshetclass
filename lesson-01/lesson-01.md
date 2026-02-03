# Lesson 01 — GitHub + Codespaces Basics
Timebox: 25–30 minutes
Goal: Create a GitHub repo, open a Codespace, make first commit, understand repo/commit/push.

Prereqs
- GitHub account (email verified).
- Browser; no local installs needed.

Steps (with suggested timing)
1) Create repository (5 min)
   - GitHub → New → Repository name: `time-log-app`.
   - Choose Public (or Private) and check "Add a README".
   - Create repository. Explain: repo = project folder + history on GitHub.

2) Open a Codespace (5 min)
   - In repo page: Code → Codespaces → "Create codespace on main".
   - Wait for VS Code in browser. Explain: Codespace = cloud dev machine.

3) Tour the Codespace (5 min)
   - Show Explorer (files), Terminal, Source Control tab.
   - Open `README.md` to show editing; open Terminal to show commands.

4) Make a change (5 min)
   - Edit `README.md`: add a line like "This app tracks daily time usage." Save.
   - Terminal: `git status` (shows modified file).

5) Stage and commit (5 min)
   - `git add README.md`
   - `git commit -m "Add project description"`
   - Explain: stage → commit (snapshot) stays in Codespace.

6) Push to GitHub (3–5 min)
   - `git push`
   - Refresh repo page to confirm change appears.

Concept checkpoints
- What is a repository?
- What is a commit? Where is it stored before/after push?
- What problem does a Codespace solve?

Wrap-up task
- Student repeats: edit README again, commit, push with their own message.
