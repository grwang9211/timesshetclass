# Lesson 10 — Styling and Layout (Optional Extension)
Timebox: 20–25 minutes
Goal: Improve readability with simple CSS; keep mobile friendly.

Steps
1) Add CSS variables and spacing (7–8 min)
   - In `public/index.html` style tag:
     ```css
     :root { --bg: #f8fafc; --panel: #ffffff; --border: #d9e2ec; --accent: #2563eb; }
     body { background: var(--bg); padding: 24px; font-family: "Inter", system-ui, sans-serif; }
     main { background: var(--panel); padding: 20px; border: 1px solid var(--border); border-radius: 8px; box-shadow: 0 10px 20px rgba(0,0,0,0.04); }
     button { background: var(--accent); color: #fff; border: none; padding: 10px 14px; border-radius: 6px; cursor: pointer; }
     button:hover { opacity: 0.9; }
     form { display: grid; gap: 10px; }
     @media (max-width: 640px) { table { font-size: 14px; } }
     ```
   - Wrap form + table inside `<main>`.

2) Make table sticky header (5–6 min)
   - Add: `thead th { position: sticky; top: 0; background: var(--panel); }`

3) Improve inputs (4–5 min)
   - Add: `input { width: 100%; padding: 8px; border: 1px solid var(--border); border-radius: 6px; }`

4) Test responsive (3–4 min)
   - Resize browser; ensure layout stays readable.

Concept checkpoints
- How do CSS variables help?
- Why add media queries?

Practice
- Student picks a different accent color and adjusts hover state.
