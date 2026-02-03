# Lesson 07 — Simple Frontend
Timebox: 25–30 minutes
Goal: Build a minimal web page to submit and view logs using the API.

Prereqs
- Lessons 1–6 complete; POST/GET routes working.

Steps
1) Create HTML shell (8–10 min)
   - File `public/index.html`:
     ```html
     <!DOCTYPE html>
     <html lang="en">
     <head>
       <meta charset="UTF-8" />
       <meta name="viewport" content="width=device-width, initial-scale=1.0" />
       <title>Time Log</title>
       <style>
         body { font-family: sans-serif; max-width: 720px; margin: 24px auto; }
         form { display: grid; gap: 8px; margin-bottom: 16px; }
         label { font-weight: 600; }
         table { width: 100%; border-collapse: collapse; }
         th, td { border: 1px solid #ddd; padding: 8px; }
         th { background: #f5f5f5; text-align: left; }
       </style>
     </head>
     <body>
       <h1>Time Log</h1>
       <form id="log-form">
         <label>Start Time <input name="start_time" type="datetime-local" required /></label>
         <label>End Time <input name="end_time" type="datetime-local" required /></label>
         <label>Activity <input name="activity" type="text" required /></label>
         <label>Notes <input name="notes" type="text" /></label>
         <button type="submit">Save</button>
       </form>
       <table>
         <thead><tr><th>Start</th><th>End</th><th>Activity</th><th>Notes</th></tr></thead>
         <tbody id="log-rows"></tbody>
       </table>
       <script src="app.js"></script>
     </body>
     </html>
     ```

2) Add client JS (8–10 min)
   - File `public/app.js`:
     ```js
     const form = document.getElementById("log-form");
     const rows = document.getElementById("log-rows");

     async function loadLogs() {
       const res = await fetch("/logs");
       const data = await res.json();
       rows.innerHTML = data
         .map(log => `
           <tr>
             <td>${log.start_time}</td>
             <td>${log.end_time}</td>
             <td>${log.activity}</td>
             <td>${log.notes || ""}</td>
           </tr>`)
         .join("");
     }

     form.addEventListener("submit", async (e) => {
       e.preventDefault();
       const formData = new FormData(form);
       const payload = Object.fromEntries(formData.entries());
       const res = await fetch("/logs", {
         method: "POST",
         headers: { "Content-Type": "application/json" },
         body: JSON.stringify(payload),
       });
       if (res.ok) {
         form.reset();
         await loadLogs();
       } else {
         const err = await res.json();
         alert(err.error || "Failed to save");
       }
     });

     loadLogs();
     ```

3) Serve static files (3–4 min)
   - In `src/server.js`, add near top: `app.use(express.static("public"));`
   - Ensure this is before route definitions.

4) Test end-to-end (5 min)
   - `node src/server.js`
   - Open forwarded port → should load form and table.
   - Submit a log; table updates.

5) Snapshot (3–5 min)
   - `git add public/index.html public/app.js src/server.js`
   - `git commit -m "Add basic frontend for time logging"`
   - `git push`

Concept checkpoints
- What does `fetch` return? (Promise, then JSON)
- Why serve static files from Express?
- Why call `loadLogs()` after POST?

Practice
- Student changes table order to newest first by reversing array.
