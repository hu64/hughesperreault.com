# AGENTS.md

Single source of truth for any AI agent (Claude Code, Codex, Cursor, Gemini…) working on this repository. Read it fully before acting. Then read [TODO.md](TODO.md) at the start of every session and mention any item that is overdue or relevant to the request.

## What this project is

The personal research website of Hughes Perreault (AI researcher at IREQ, Hydro-Québec), live at <https://www.hughesperreault.com/> with a French version at `/fr/`. It is plain static HTML/CSS: no build step, no framework, no backend, no package manager.

## Working rules

- **Language.** Talk to the owner in French, informally (tutoiement). Write code, commit messages and repository docs in English. Site content exists in both English (`index.html`) and French (`fr/index.html`).
- **Needs the owner's explicit OK first:**
  - `git commit` and `git push`, each separately. "Commit" does not mean "push". The owner sometimes keeps commits local on purpose (e.g. waiting for an arXiv ID to go public).
  - Removing content from the site (a publication, a position, a news item, a section), even if it looks outdated.
  - Any change to `CNAME`, GitHub Pages settings, or the repository settings.
  - Any `sudo` command.
- **Never delete permanently** (files, branches, history rewrites, force-push) without an explicit "yes" for that exact action. Prefer reversible options.
- **Secrets never go in the repo or in the chat.** The site needs none. If a future tool needs one, put it in an ignored local file (`.env`, `.mcp.json`) and document only the variable name.
- **Facts about the owner's career and papers** (authors, venues, dates, who presented what) must come from the owner or a primary source (arXiv, DOI, publisher, the paper PDF). Never guess; ask.
- **Show before committing visual changes**: run a local preview (see the `preview-site` skill) and check both languages, light and dark mode, desktop and mobile.
- Never commit `.DS_Store`.

## Decisions already made (do not re-propose)

- **Hosting stays free on GitHub Pages**, served as-is from `main` at the repository root (legacy Jekyll build, no workflow). No paid hosting, no static-site generator, no build step.
- **Design** (Dec 2026): white page, centred column ≤1100px, Inter for text and Source Serif 4 for headings, outlined link buttons, sticky sidebar on desktop, dark mode following the system with a remembered toggle. HP monogram favicon (blue). Libraries load from CDNs (Bootstrap 5.3.8, Bootstrap Icons, Academicons, Google Fonts).
- **Tone**: sober research profile. Section order: About, Research Interests, News, Positions, Selected Publications, All Publications, Awards, Teaching. The hobby section, the Languages section and the Genetec/Dash positions were removed on purpose.
- **Contact**: "Best reached via LinkedIn". The polymtl.ca address is gone and the domain has no MX record, so no domain e-mail.
- **French page**: use "workshop", not "atelier". Paper titles, venue names and BibTeX stay in English.
- **GVSETS 2023**: the owner did *not* present it; news says "was presented". Its dead NDIA link points to an Internet Archive copy.
- **PolyTrack** venue is the ML4AD workshop at NeurIPS 2021.
- **Rejected suggestions** (do not propose again): a CV PDF, per-position descriptions, a Software/Code section, a scientific service section, a more neutral photo.

## Access

- Repository: `https://github.com/hu64/hughesperreault.com` (public), remote `origin`, default branch `main`. Pushes use the owner's existing git/`gh` credentials on their machine; agents never handle tokens.
- Deployment: GitHub Pages builds automatically on every push to `main` (a few minutes). Custom domain `www.hughesperreault.com` via `CNAME`; HTTPS enforced, certificate managed by GitHub. Check status with `gh api repos/hu64/hughesperreault.com/pages`.
- There are no servers, containers, scheduled jobs, CI workflows, MCP servers or environment variables.

## Architecture and key files

| Path | Role |
|---|---|
| `index.html` | English page: all content, inline JSON-LD (`Person`), Open Graph/Twitter meta, dark-mode script. |
| `fr/index.html` | French page. Mirrors `index.html`; every content change must be made in both. Uses `../` for assets. |
| `assets/css/style.css` | All custom styles; colours are CSS variables (light and dark). |
| `assets/papers/*.pdf` | Paper PDFs linked from the publication lists. |
| `assets/images/papers/*.webp` | Thumbnails for Selected Publications (~400px wide, a figure from the paper). |
| `assets/images/` | Profile photo and leftover icons. |
| `icon.svg`, `favicon.ico`, `apple-touch-icon.png` | Favicon set (HP monogram). |
| `sitemap.xml`, `robots.txt` | Crawler files, with `hreflang` alternates for EN/FR. |
| `CNAME` | Custom domain for GitHub Pages. Do not change. |

Page conventions:
- Publications in **All Publications** are grouped by year (`<h5>`) in `<ol reversed start="N">` lists; `N` is the global number, so adding a paper renumbers the year lists above it.
- Each paper: title, `.publication-authors` with **`<strong>Hughes Perreault</strong>`**, `.publication-conference`, `.paper-links` (pdf, arxiv, doi, code, official link, bibtex toggle) and a collapsible `<pre class="collapse bibtex" id="bib-<key>">`.
- News items: `<li><span class="news-date">Mon YYYY</span> <span>…</span></li>`, newest first.
- The footer has "Last updated: Month YYYY": update it on every content change (both languages).
- `.venv/` (local, untracked) is a uv Python 3.10 environment with `scholarly` and `bibtexparser`. It is not needed by the site and nothing in the repo uses it.

## Skills

Reusable procedures live in `.agents/skills/<name>/SKILL.md` (`.claude/skills` is a symlink to it).

| Skill | Use it to |
|---|---|
| [`add-publication`](.agents/skills/add-publication/SKILL.md) | Add a paper (or update one, e.g. when its arXiv ID appears) on both pages. |
| [`add-news`](.agents/skills/add-news/SKILL.md) | Add a dated News item on both pages. |
| [`preview-site`](.agents/skills/preview-site/SKILL.md) | Serve the site locally and check it before committing. |
| [`publish-site`](.agents/skills/publish-site/SKILL.md) | Commit, push (with OK) and confirm GitHub Pages deployed. |

## Commit conventions

- One logical change per commit, on `main` (no PRs for this repo).
- Subject in English, imperative, sentence case, no trailing period, ≤72 characters, e.g. `Add the CLASP AI2ASE workshop paper`, `Use workshop rather than atelier on the French page`.
- Stage files explicitly (never `git add -A`, to keep `.DS_Store` and local files out).
- Agents may append their own `Co-Authored-By:` trailer.
