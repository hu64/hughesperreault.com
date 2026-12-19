---
name: add-news
description: Add a dated item to the News section of the website, in both English and French, keeping the list in reverse chronological order.
---

# Add a News item

1. Get the event, its month and year, and a link (arXiv, publisher, employer page) from the owner. Check who did what: e.g. do not write "presented" if the owner did not present it.
2. In `index.html`, find `<ul class="news list-unstyled">` and insert, at its chronological place (newest first):
   ```html
   <li><span class="news-date">Mon YYYY</span> <span>Text with a <a href="…" target="_blank">link</a>.</span></li>
   ```
   Use English three-letter months (`Jan`, `Dec`).
3. In `fr/index.html`, add the French version at the same place, with French abbreviated months (`janv.`, `déc.`, `août`), in the same sober tone. Keep paper and venue names in English and say "workshop", not "atelier".
4. Keep about 5 to 7 items; if the list grows longer, ask the owner before removing old ones.
5. Update "Last updated" in the footer on both pages.
6. Preview, report, and wait for the OK before committing.
