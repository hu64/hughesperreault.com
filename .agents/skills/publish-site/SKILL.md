---
name: publish-site
description: Commit website changes, push them to main with the owner's OK, and confirm that GitHub Pages deployed the new version.
---

# Commit, push and confirm deployment

Commit and push each need the owner's explicit OK. "Commit" alone means do not push.

1. `git status` and `git diff`: make sure only intended files changed, and that both `index.html` and `fr/index.html` got the same content change.
2. Stage files by name (never `git add -A`; `.DS_Store` and local files must stay out).
3. Commit with an English, imperative, sentence-case subject without a period (see AGENTS.md), e.g. `Add the CLASP arXiv link, PDF and selected-paper thumbnail`.
4. Only when the owner says to push: `git push origin main`. Never force-push.
5. Confirm deployment after a few minutes:
   ```bash
   gh api repos/hu64/hughesperreault.com/pages/builds/latest --jq '.status,.commit'
   curl -s https://www.hughesperreault.com/ | grep -c "<a distinctive string from the change>"
   ```
   `status` should be `built` and `commit` the pushed SHA.
6. Report the commit SHA and whether the live site shows the change. Remind the owner that browsers cache CSS and favicons: a hard refresh (`Cmd+Shift+R`) or a private window shows the new version.
