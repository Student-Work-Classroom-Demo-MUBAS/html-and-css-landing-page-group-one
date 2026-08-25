# Assignment 2 — Build Log

| Student Name | Reg. No. |
|---|---|
| Doreen Providence Abel | BECE/21/SS/001 |
| Mphatso Kenani | BECE/21/SS/009 |
| Patrick Boma | BECE/22/ME/019 |

---

## Timeline

**21 Aug 2026, 10:20 — Patrick Boma**
Added `<nav class="site-nav">` with `.nav-inner` (brand + `.nav-links`),
`display: flex; justify-content: space-between;`. Added hero section below
it (`h1`, `p`, `.btn`). Looked fine on desktop only at this point — mobile
not yet checked.

**21 Aug 2026, Mphatso Kenani**

pushed the page  with services row and styled it as shown bellow

 ![25%pagesBuilt](./screenshots/25%.png)


**24 Aug 2026, 04:00 — Doreen Providence Abel**
Added the `.btn` class to `style.css` as part of the palette/contrast task,
using `#B0D136` background with `#111111` text to meet WCAG AA. No button
element existed in the HTML yet since Patrick's nav/hero section was still
a placeholder at this point — messaged him to use `class="btn"` on his CTA
once he built it, so the accent styling would connect properly.

**24 Aug 2026, 14:00 — Patrick Boma**
Planted my owned bug (#5) in `.nav-links`: added `padding: 0 2rem; width:
320px; box-sizing: content-box;` to override the global `border-box` reset.
Confirmed it makes `.nav-links` overflow/wrap early in the 600–900px range.
Full write-up below.

---



## Bug Write-ups

### Bug #0 — Mphatso Kenani — Missing `alt` attribute

**What the bug is:**
The first `<img>` in the feature/service row has its `alt` attribute
removed entirely in `buggy-version.html`.

**Why it causes that specific symptom:**
`alt` has two jobs — describing the image to assistive technology, and
acting as fallback text if the image fails to load. Removing it breaks both
at once, confirmed with two separate tests:

1. **Accessibility panel test** (Elements → Accessibility pane): the buggy
   image's computed **Name** field was empty, while the other two images
   (which still have `alt`) showed their actual descriptive text.
   ![bug0-accessibility-before](./screenshots/Screenshot1.png)

2. **Blocked-request test** (Network tab, blocked the image URL, poor-network
   simulation): with `alt` missing, the browser showed only a broken-image
   icon with no descriptive text anywhere.
   ![bug0-broken-image-blocked](./screenshots/Screenshot2.png)

**The exact fix:**
Restore the attribute with genuinely descriptive text:

```html
alt="Rows of young potted seedlings in a nursery greenhouse"
```

**Confirmed fixed:**

![bug0-accessibility-after](./screenshots/Screenshot3.png)

![bug0-image-after-fix](./screenshots/Screenshot4.png)


### Bug #5 — Patrick Boma — Missing `box-sizing: border-box`

**What the bug is:**
In `buggy-version.css`, `.nav-links` has `padding: 0 2rem; width: 320px;
box-sizing: content-box;` added — deliberately overriding the page's global
`* { box-sizing: border-box; }` reset for just this one element.

**Why it causes that specific symptom:**
With `content-box` (the CSS default), `width` only sets the content area —
padding gets added on top of it instead of being included in it. So the
declared `320px` becomes `320px content + 2rem left padding + 2rem right
padding` in actual rendered width, well over 320px. Because `.nav-links`
sits inside a flex row (`.nav-inner`) alongside the `.brand` link, that
oversized child pushes the row wider than its container can comfortably
hold, causing it to overflow or wrap earlier than intended — specifically
in the 600–900px range, before the 600px stacking breakpoint would
naturally kick in.

**Screenshot of broken behaviour:**
*[Patrick to add: screenshot of `.nav-links` overflowing/wrapping in the
600–900px range in `buggy-version.html`.]*

**The exact fix:**
Remove the `box-sizing: content-box` override so `.nav-links` inherits the
page-wide `border-box` reset like every other element:

```css
.nav-links {
  padding: 0 2rem;
  width: 320px;
  /* box-sizing: content-box;  <- removed, inherits border-box from * reset */
}
```

With `border-box`, the declared `320px` becomes the full rendered width —
padding is absorbed inside it instead of added on top.

**What I learned:**
*[Patrick to add: 2–3 sentences, e.g. why this bug is realistic —
`box-sizing` resets are easy to assume are global and forget can still be
locally overridden, which is exactly what makes this bug sneaky in real
codebases.]*

---

### Bug #3 — Doreen Abel — `!important` blocking `:hover` / `:focus`

*[Doreen to complete: what the bug is — which selector has `!important`,
and why it specifically blocks hover/focus states from applying even
though those rules would normally win on specificity. Include the exact
fix (removing the `!important` and/or raising the legitimate selector's
specificity instead), and a screenshot showing hover/focus visibly not
working in `buggy-version.html`.]*

---