# Lesson 09 — Validation and Errors (Optional Extension)
Timebox: 20–25 minutes
Goal: Add input validation and user-friendly error messages.

Steps
1) Tighten server validation (8–10 min)
   - In POST `/logs`, validate end after start and non-empty strings:
     ```js
     if (!start_time || !end_time || !activity?.trim()) {
       return res.status(400).json({ error: "start_time, end_time, activity are required" });
     }
     if (new Date(end_time) <= new Date(start_time)) {
       return res.status(400).json({ error: "end_time must be after start_time" });
     }
     ```

2) Add client-side checks (5–7 min)
   - In `public/app.js`, before sending fetch:
     ```js
     if (new Date(payload.end_time) <= new Date(payload.start_time)) {
       alert("End time must be after start time");
       return;
     }
     ```

3) Display errors nicely (3–4 min)
   - Add a `<div id="error" style="color:red"></div>` under the form.
   - Replace `alert` with setting `errorDiv.textContent = err.error || "Failed";` and clear on success.

4) Test cases (3–4 min)
   - Submit with missing activity → expect 400 + message.
   - Submit with end before start → expect 400 + message.

Concept checkpoints
- Difference between client-side and server-side validation?
- Why keep server validation even with client checks?

Practice
- Student adds a max notes length (e.g., 200 chars) both client and server.
