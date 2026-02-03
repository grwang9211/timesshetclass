# Lesson 05 — API: Create Log (POST /logs)
Timebox: 25–30 minutes
Goal: Accept JSON payload and insert a time log into SQLite.

Prereqs
- Lessons 1–4 complete; DB and table exist.

Steps
1) Add POST route (12–15 min)
   - In `src/server.js`, under middleware, add:
     ```js
     app.post("/logs", (req, res) => {
       const { start_time, end_time, activity, notes } = req.body;

       if (!start_time || !end_time || !activity) {
         return res.status(400).json({ error: "start_time, end_time, activity are required" });
       }

       const sql = `INSERT INTO logs (start_time, end_time, activity, notes)
                    VALUES (?, ?, ?, ?)`;
       db.run(sql, [start_time, end_time, activity, notes || null], function (err) {
         if (err) {
           console.error(err);
           return res.status(500).json({ error: "Failed to save log" });
         }
         res.status(201).json({ id: this.lastID });
       });
     });
     ```
   - Explain placeholders `?` to prevent SQL injection.

2) Test with curl or HTTP client (8–10 min)
   - Start server: `node src/server.js`
   - In new terminal pane: 
     ```bash
     curl -X POST http://localhost:3000/logs \
       -H "Content-Type: application/json" \
       -d '{"start_time":"2026-02-01T09:00","end_time":"2026-02-01T10:00","activity":"Study","notes":"Math"}'
     ```
   - Expect `{ "id": 1 }`.
   - Stop server when done (`Ctrl + C`).

3) Snapshot (5 min)
   - `git add src/server.js`
   - `git commit -m "Add POST /logs to create time entries"`
   - `git push`

Concept checkpoints
- What does status code 201 mean?
- Why validate inputs before inserting?
- How do placeholders work in SQL queries?

Practice
- Student tries sending a request missing `activity` and observes 400 error.
