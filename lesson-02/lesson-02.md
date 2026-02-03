# Lesson 02 — Node Project Setup
Timebox: 25–30 minutes
Goal: Initialize Node project, install dependencies, create folder structure.

Prereqs
- Lesson 01 complete; inside the `time-log-app` Codespace Terminal.

Steps
1) Initialize npm (5 min)
   - `npm init -y`
   - Explain: creates `package.json` (project metadata, scripts, dependencies).

2) Install dependencies (5–7 min)
   - `npm install express sqlite3`
   - Explain: Express = web server; sqlite3 = DB driver.

3) Create structure (5 min)
   - `mkdir src db public`
   - Purpose: `src` server code; `db` database file; `public` frontend.

4) Add helpful scripts (optional, 3 min)
   - Open `package.json`; add under "scripts":
     - "start": "node src/server.js"
     - "dev": "node src/server.js"
   - Explain scripts run with `npm start` or `npm run dev`.

5) Verify status (3 min)
   - `ls` to show folders.
   - `git status` to see new files (package.json, package-lock, node_modules tracked by npm but node_modules ignored by .gitignore if present; GitHub template may already have it).

6) Snapshot work (5 min)
   - `git add package.json package-lock.json src db public`
   - `git commit -m "Initialize Node project and folders"`
   - `git push`

Concept checkpoints
- What lives in `package.json`?
- Why install dependencies instead of copying code?
- Why keep `db/` separate from `public/`?

Practice
- Student runs `npm init -y` and installs a small extra dev dependency (e.g., `npm install --save-dev nodemon`) and adds a nodemon script if desired.
