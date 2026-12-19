---
name: preview-site
description: Serve the static website locally and check a change in both languages, light and dark mode, desktop and mobile, before committing.
---

# Preview the site locally

1. From the repository root, start a static server in the background:
   ```bash
   python3 -m http.server 8080
   ```
   If the port is busy, use another one (e.g. 8765). Do not kill processes you did not start.
2. Open `http://localhost:8080/` and `http://localhost:8080/fr/` in a browser (or the agent's browser tool).
3. Check:
   - the changed section renders on both pages, with no broken image or link (`curl -s -o /dev/null -w "%{http_code}"` on new local assets);
   - desktop width (two columns, sticky sidebar) and mobile width (~375px, single column, no horizontal overflow);
   - light and dark mode (toggle next to the language link);
   - BibTeX toggles open and close;
   - accents display correctly on the French page.
   Bootstrap and fonts come from CDNs; without network access the layout looks broken. That is not a site bug.
4. Tell the owner the URLs so they can look, then stop the server you started when done.
