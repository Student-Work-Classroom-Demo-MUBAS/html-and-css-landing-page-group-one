# Bug #5 — owned by Patrick Boma

Assigned bug:Missing `box-sizing: border-box` — padded flex child overflows its row.

## Where I put it
In `.nav-links` inside `style.css`:

```css
.nav-links {
  padding: 0 2rem;
  width: 320px;
  box-sizing: content-box;
}
```

## Why it breaks
The page has a global rule at the top that makes every element use
`border-box`, so padding normally gets absorbed *inside* an element's
declared width. My `.nav-links` rule is more specific, so it overrides that
just for itself and switches back to `content-box` — where padding gets
added *on top of* the width instead.

So instead of staying 320px wide, `.nav-links` actually renders at:

```
320px + 2rem left padding + 2rem right padding = 384px
```

Since `.nav-links` sits inside `.nav-inner` (a flex row), that extra 64px
has nowhere to go — the nav row wasn't built to fit a 384px child there, so
it overflows instead of sitting neatly next to the logo.

## Why it only shows up sometimes
Below the 600px breakpoint, `.nav-links` switches to `width: 100%` in the
mobile styles, which overrides the buggy fixed width — so the overflow
disappears on phones. It's only visible roughly between 600px and 1100px,
which is where I'll take the screenshot for the Bug Gauntlet.

## The fix
Just delete the override:

```css
.nav-links {
  padding: 0 2rem;
  width: 320px;
}
```

With that gone, `.nav-links` goes back to inheriting `border-box` like the
rest of the page, the padding fits inside the 320px instead of adding to it,
and the row stops overflowing.

## Part E, Q3 (individual)
I owned bug #5 — a missing `box-sizing: border-box`. I planted it by adding
a local `content-box` override on `.nav-links`, since it already had padding
and sat inside a flex row, which matched exactly what the bug description
needed. It took this shape because a single specific selector is all it
takes to quietly cancel a global reset — the kind of thing that's easy to
miss since the rest of the page still looks fine.
