# Assignment 2 — Build Log
 
| Student Name | Reg. No. |
|---|---|
| Doreen Providence Abel | BECE/21/SS/001 |
| Mphatso Kenani | BECE/21/SS/009 |
| Patrick Boma | BECE/22/ME/019 |
 
---

## Bug Write-ups
 
### Bug #0 Mphatso Kenani Missing `alt` attribute
 
**What the bug is:**
The first `<img>` in the feature/service row
has its `alt` attribute removed entirely in `buggy-version.html`.
 
**Why it causes that specific symptom:**
`alt` has two jobs describing the image to assistive technology, and acting
as fallback text if the image fails to load. Removing it breaks both at once,
which I confirmed with two separate tests:

1. **Accessibility panel test:** 

 ELement ---> accessibility 

   ![bug0-accessibility-before](./screenshots/Screenshot1.png)

2. **Blocked-request test:** Using the Network tab, (poor network test).

   ![bug0-broken-image-blocked](./screenshots/Screenshot2.png)

**The exact fix:**

Restoring ALT sttribute:

```html

alt="Rows of young potted seedlings in a nursery greenhouse"

```
![E0restored](./screenshots/Screenshot3.png)

![E1broken-image-blocked](./screenshots/Screenshot4.png)





Date: 24th Aug 2026, 4:00am Doreen Providence Abel
Added the .btn class to style.css as part of the pallette/contrast task, using #B0D136 background with #111111 text to meet WCAG AA. No button element exists in HTM yet since Patrick's nav.hero section is still a placeholder. messaged him to use class="btn" on his CTA once he builds it so the accent styling connect properly.


21 Aug 2026, 10:20 — Patrick Boma addedv: <nav class="site-nav"> with .nav-inner (brand + .nav-links), display: flex; justify-content: space-between;. Added hero section below it (h1, p, .btn). Looked fine on desktop only.

24 Aug 2026, 14:00 — Planted my owned bug (#5) in .nav-links: added padding: 0 2rem; width: 320px; box-sizing: content-box; to override the global border-box reset. Confirmed it makes .nav-links overflow/wrap early in the 600–900px range. See bug-report.md for the full explanation.