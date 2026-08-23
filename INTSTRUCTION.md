# INSTRUCTIONS How to Add Your Part

This explains the workflow, not what to build (see `TEAM_TASKS.md` for that).
Follow these steps exactly so your commit is clean and clearly yours.

## 1. Pull the latest before you start

```
git pull origin main
```

Do this every time before you start editing, don't work from an old copy,
or you'll end up fixing merge conflicts that didn't need to happen.

## 2. Open the two files you'll be editing

- `index.html` find the HTML comment with your name in it, e.g.
  `<!-- Patrick Boma: nav + hero/header section -->`
- `css/style.css` — find the matching comment, e.g.
  `/*Doreen Abel: colour palette...*/`

Only touch the section marked with your name. If you need to change something
outside your section (e.g. you need a class added to an element someone else
wrote), leave a comment explaining why rather than silently editing their
part, mention it in the group chat too.

## 3. Replace the comment with your real code

Don't delete the comment and leave nothing, replace it with your actual
markup/CSS. If your part depends on something not built yet (e.g. Doreen's
palette needs a `.site-footer` class that's already there from Mphatso's
footer commit), check the file first rather than assuming.

## 4. Test it locally before committing

Open `index.html` directly in your browser (double-click it, or drag it into
a browser window). Confirm:
- Nothing you added is visually broken
- You haven't accidentally broken someone else's already-committed section
- If you're touching layout, resize the browser to check the 600px breakpoint

## 5. Stage and commit  as yourself

```
git add .
git commit -m "YourFirstName: short description of what you added"
```

Use your own name in the message, matching the style already in the log
(`git log --oneline` to see examples). This matters for Part D (Build Log)
and for the marker checking commit history every member needs commits
that are visibly their own, not one person committing on behalf of others.

## 6. Push

```
git push origin main
```

## 7. Tell the group

Post in the group chat once you've pushed, so the next person knows they
can pull your changes before starting their own part.

---

## If something goes wrong

- **Merge conflict:** don't panic or force-push over someone's work. Paste
  the conflict into the group chat and we'll resolve it together, usually
  it just means two people edited the same TODO line, which shouldn't
  happen if everyone stays inside their own marked section.
- **Not sure if your part is "done":** re-read your row in `TEAM_TASKS.md`
  against what's actually in the file. If in doubt, ask before committing —
  cheaper to ask now than to explain a wrong commit at the viva.