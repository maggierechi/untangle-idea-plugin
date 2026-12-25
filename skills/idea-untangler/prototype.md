# Step 6: Clickable prototype

Only when they ask for it. Read [ux-rules.md](ux-rules.md) first.

Copy [templates/prototype.html](templates/prototype.html) to `prototype.html` in the idea's folder. Keep the screens, names and order from the agreed wireframe, and now add the look from the plan.

- **Links work by screen id.** `<a href="#details">` opens the screen with `id="details"`. The template handles this, and the back button works.
- **Set colours and type once**, in the variables at the top of the file.
- **The whole main flow works** from start to finish with sample content. Something outside the MVP is either left out or says it comes later. Nothing looks tappable and does nothing.
- **No real accounts, payments or data.** Say in one line what is pretend.
- **One file, no internet needed**, unless the look depends on a web font.

## Check it

If a browser is available, open it at phone size, tap through the whole flow, and look at a screenshot of every screen. Then go through the checklist in [ux-rules.md](ux-rules.md) and fix what fails. If you could not test it, say so.

Set Status to `prototype`, give it to them so they can open it on their phone, and ask what feels wrong.
