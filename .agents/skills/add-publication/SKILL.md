---
name: add-publication
description: Add a new paper to the website (or update an existing one, e.g. when its arXiv ID, DOI or official link appears), in both the English and French pages, with PDF, links, BibTeX and optionally a Selected Publications thumbnail.
---

# Add or update a publication

Inputs to get from the owner (never invent them): title, full author list in order, venue (official name), year, status (published, accepted, preprint, non-archival), PDF file, and any of arXiv ID, DOI, code URL, official link. Ask whether it belongs in Selected Publications.

1. **Verify** the links with `curl -sI` (arXiv, DOI, official link). ResearchGate returns 403 to scripts; that is expected. If an ID is not public yet, leave an HTML comment `<!-- TODO: arXiv link -->` and add a TODO.md item.
2. **PDF**: copy it to `assets/papers/<short-name>.pdf` (lowercase, hyphens).
3. **All Publications** in `index.html`:
   - Find or create the year block (`<h5 class="mt-3">YYYY</h5>` + `<ol reversed start="N">`), newest year first.
   - Add an `<li class="item paper">` by copying a neighbour: title, `.publication-authors` with `<strong>Hughes Perreault</strong>`, `.publication-conference`, `.paper-links` (`pdf`, `arxiv`, `doi`, `code`, `official link`, `bibtex` toggle), then `<pre class="collapse bibtex" id="bib-<key>">`.
   - Renumber the `start` attribute of every `<ol>` so numbering stays continuous (the newest paper has the highest number).
4. **BibTeX**: take it from Crossref (`https://api.crossref.org/works/<doi>/transform/application/x-bibtex`) or arXiv, then clean it to the style of the others: key `lastnameYEARword`, braces around acronyms in titles, `eprint` + `archivePrefix` for arXiv, `@misc` for non-archival workshops. Do not add fields you cannot confirm.
5. **Selected Publications** (only if asked): needs a thumbnail made from a figure of the paper, saved as `assets/images/papers/<short-name>.webp`, ~400px wide, a few KB. Copy an existing `.selected-paper` block, set `width`/`height` to the real image size, a descriptive `alt`, and a short `venue-badge`.
6. **French page** `fr/index.html`: make the same changes with `../` asset paths. Keep the title, venue and BibTeX in English; translate only labels (e.g. "official link" → "lien officiel", "non-archival" → "non archivé"). Use "workshop", never "atelier".
7. **Footer**: update "Last updated" / its French equivalent to the current month on both pages.
8. Usually also add a News item (see `add-news`).
9. Preview (`preview-site`), then report and wait for the owner's OK before committing (`publish-site`).
