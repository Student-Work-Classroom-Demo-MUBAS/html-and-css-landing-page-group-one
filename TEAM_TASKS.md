# Team 1 — Part A Task Handoff

Repo currently has: shared skeleton, font link, box-sizing reset, and Mphatso's
feature row (already committed). Two parts are still open.

A full visual preview (with placeholder nav/hero/palette filled in) has been shared
separately as reference images — **do not copy that code as-is into your commit**.
Use it to see how your part fits the whole page, then write and commit your own part
yourselves so the commit is genuinely yours for the viva.

---

## Patrick Boma — nav + hero/header

**In `index.html`:** replace
```html
<!-- Patrick Boma: nav + hero/header section -->
```
with your `<nav>` and `<header class="hero">` markup. Keep it semantic — a real
`<nav>`, not a generic `<div>`. Plant nursery theme.

**In `css/style.css`:** replace
```css
/*Patrick Boma: nav + hero styles */
```
with your nav/hero CSS. Use placeholder greys for colours — don't hardcode final
colours, Doreen's commit sets those.

**Commit as yourself:**



---

## Doreen Abel — palette, contrast, cascade override

Verified palette (contrast already checked, don't need to redo the maths):
- Background: `#FFFFFF`
- Text: `#111111` (18.88:1 on white)
- Muted/secondary text: `#6B6B6B` (5.33:1)
- Accent/button background: `#B0D136`
- **Button text must be `#111111` (dark), never white** — white-on-lime only
  reaches 1.75:1, fails WCAG AA

**In `css/style.css`:** replace
```css
/*Doreen Abel: colour palette, WCAG AA contrast pass,and the documented cascade override go here */
```
with the palette applied across the page, plus **one deliberate, documented
cascade override** (Part A requirement #4). Pick a real conflict, add a comment
explaining *why* it's overridden — that comment is what earns marks if someone
points at it during the viva.

**Commit as yourself:**


---

## After both commits land

Part A is complete with three individually-attributed commits. Next: Part B
(Bug Gauntlet) each of us duplicates the finished page and plants our own
assigned bug in the buggy copy.