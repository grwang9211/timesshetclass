# Lesson 06 — API: List Logs (GET /logs)
Timebox: 20–25 minutes
Goal: Return all time logs as JSON.

Prereqs
- Lesson 05 done; database has at least one row.

Steps
1) Add GET route (10–12 min)
   - In `src/server.js`, add after POST route:
     ```js
     app.get("/logs", (req, res) => {
       db.all("SELECT * FROM logs ORDER BY id DESC", [], (err, rows) => {
         if (err) {
           console.error(err);
           return res.status(500).json({ error: "Failed to fetch logs" });
         }
         res.json(rows);
       });
     });
     ```
   - Explain `db.all` returns all rows; ordering newest first helps UI.

2) Test (8–10 min)
   - `node src/server.js`
   - Browser: open forwarded port `/logs` to see JSON array.
   - Or use curl: `curl http://localhost:3000/logs`.
   - Stop server (`Ctrl + C`).

3) Snapshot (3–5 min)
   - `git add src/server.js`
   - `git commit -m "Add GET /logs to list entries"`
   - `git push`

Concept checkpoints
- Difference between `db.run` and `db.all`?
- Why return JSON instead of HTML here?
- Why order results?

Practice
- Student changes order to `ORDER BY start_time DESC` and checks output.
