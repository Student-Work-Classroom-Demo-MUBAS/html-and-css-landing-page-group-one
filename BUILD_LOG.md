Date: 24th Aug 2026, 4:00am Doreen Providence Abel
Added the .btn class to style.css as part of the pallette/contrast task, using #B0D136 background with #111111 text to meet WCAG AA. No button element exists in HTM yet since Patrick's nav.hero section is still a placeholder. messaged him to use class="btn" on his CTA once he builds it so the accent styling connect properly.


21 Aug 2026, 10:20 — Patrick Boma addedv: <nav class="site-nav"> with .nav-inner (brand + .nav-links), display: flex; justify-content: space-between;. Added hero section below it (h1, p, .btn). Looked fine on desktop only.

24 Aug 2026, 14:00 — Planted my owned bug (#5) in .nav-links: added padding: 0 2rem; width: 320px; box-sizing: content-box; to override the global border-box reset. Confirmed it makes .nav-links overflow/wrap early in the 600–900px range. See bug-report.md for the full explanation.