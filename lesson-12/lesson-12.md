# Lesson 12 — Shareable Preview (Optional Extension)
Timebox: 15–20 minutes
Goal: Make the running app reachable via Codespaces public port and share link.

Steps
1) Run the server (3–4 min)
   - `npm run start` (or `node src/server.js`).

2) Open Ports tab (3–4 min)
   - Codespaces bottom panel → Ports.
   - Ensure port 3000 is forwarded.

3) Make port public (3–4 min)
   - Right-click port 3000 → "Port Visibility" → "Public".
   - Copy the generated URL.

4) Test externally (3–4 min)
   - Open the public URL in a new browser tab/incognito to verify access.

5) Share safely (2–3 min)
   - Remind student: Public link exposes app while server runs. Stop server or set port back to Private when done.

Concept checkpoints
- What does port visibility change?
- Why stop the server when finished?

Practice
- Student toggles back to Private and confirms external URL stops working.
