# Lesson 11 — Time Aggregation (Optional Extension)
Timebox: 20–25 minutes
Goal: Add endpoint and UI to summarize total time per day.

Steps
1) Add aggregation query (8–10 min)
   - In `src/server.js`, add:
     ```js
     app.get("/stats/daily", (req, res) => {
       const sql = `SELECT date(start_time) as day, SUM((julianday(end_time) - julianday(start_time)) * 24) AS hours
                    FROM logs
                    GROUP BY day
                    ORDER BY day DESC`;
       db.all(sql, [], (err, rows) => {
         if (err) return res.status(500).json({ error: "Failed to load stats" });
         res.json(rows);
       });
     });
     ```
   - Explain: julianday difference returns days; multiply by 24 for hours.

2) Add UI block (7–8 min)
   - In `public/index.html`, add a `<section>` for stats with table `<tbody id="stats-rows"></tbody>`.
   - In `public/app.js`, add:
     ```js
     const statsRows = document.getElementById("stats-rows");

     async function loadStats() {
       const res = await fetch("/stats/daily");
       const data = await res.json();
       statsRows.innerHTML = data
         .map(r => `<tr><td>${r.day}</td><td>${r.hours.toFixed(2)}</td></tr>`)
         .join("");
     }

     async function refreshAll() {
       await loadLogs();
       await loadStats();
     }

     form.addEventListener("submit", async (e) => {
       e.preventDefault();
       // ...existing code...
       if (res.ok) {
         form.reset();
         await refreshAll();
       }
     });

     refreshAll();
     ```

3) Test (3–4 min)
   - Add a few logs; check daily totals render with two decimals.

Concept checkpoints
- What does `GROUP BY` do?
- Why convert date/time before grouping?

Practice
- Student changes output to minutes instead of hours (multiply by 24*60 and format).
