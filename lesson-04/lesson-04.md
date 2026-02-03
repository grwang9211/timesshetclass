# Lesson 04 — SQLite Setup
Timebox: 25–30 minutes
Goal: Create SQLite database file and initialize a `logs` table when server starts.

Prereqs
- Lessons 1–3 done.
- `db/` folder exists.

Steps
1) Explain SQLite (2 min)
   - File-based database; good for small projects; single `.db` file.

2) Add DB helper code (12–15 min)
   - Edit `src/server.js` (append near top):
     ```js
     const path = require("path");
     const sqlite3 = require("sqlite3").verbose();

     const dbPath = path.join(__dirname, "..", "db", "time_log.db");
     const db = new sqlite3.Database(dbPath);

     db.serialize(() => {
       db.run(`CREATE TABLE IF NOT EXISTS logs (
         id INTEGER PRIMARY KEY AUTOINCREMENT,
         start_time TEXT NOT NULL,
         end_time TEXT NOT NULL,
         activity TEXT NOT NULL,
         notes TEXT
       )`);
     });
     ```
   - Explain: connect (or create) DB file; ensure table exists.

3) Restart and verify (5–6 min)
   - `node src/server.js`
   - Expect no errors. Press `Ctrl + C` after.
   - Check file exists: `ls db` (should show `time_log.db`).

4) Snapshot (4–5 min)
   - `git add src/server.js db/time_log.db`
   - `git commit -m "Initialize SQLite database and logs table"`
   - `git push`

Concept checkpoints
- Where is the data stored physically?
- What does `CREATE TABLE IF NOT EXISTS` mean?
- Why call `serialize()`?

Practice
- Student opens SQLite CLI: `sqlite3 db/time_log.db` and runs `.tables` then `.schema logs` to inspect table.
