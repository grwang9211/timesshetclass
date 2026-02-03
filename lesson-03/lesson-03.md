# Lesson 03 — First Express Server
Timebox: 25–30 minutes
Goal: Create and run a minimal Express server that responds on `/`.

Prereqs
- Lessons 1–2 complete; dependencies installed; folders exist.

Steps
1) Create server file (8–10 min)
   - Create `src/server.js` with:
     ```js
     const express = require("express");
     const app = express();

     app.get("/", (req, res) => {
       res.send("Time Log App is running!");
     });

     const PORT = process.env.PORT || 3000;
     app.listen(PORT, () => {
       console.log(`Server listening on port ${PORT}`);
     });
     ```
   - Explain: express app, route, listen, env port.

2) Run server (5–7 min)
   - `node src/server.js`
   - Codespaces → Ports tab → open forwarded port (3000) in browser.
   - Confirm text appears.

3) Stop server (1 min)
   - In terminal, press `Ctrl + C`.

4) Add JSON middleware for future use (2 min)
   - In `server.js`, add `app.use(express.json());` near top.

5) Save snapshot (5–7 min)
   - `git add src/server.js`
   - `git commit -m "Add basic Express server"`
   - `git push`

Concept checkpoints
- What is a route? (path + handler)
- Why use `process.env.PORT` instead of a fixed number?
- How do you stop a Node process?

Practice
- Student adds another route `/hello` that returns `"Hi there!"` and tests it.
