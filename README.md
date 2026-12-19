# hughesperreault.com

Source of [www.hughesperreault.com](https://www.hughesperreault.com/), the research website of Hughes Perreault, AI researcher at the Institut de recherche d'Hydro-Québec (IREQ). It lists positions, news, publications (with PDFs and BibTeX), awards and teaching, in English and French ([/fr/](https://www.hughesperreault.com/fr/)).

The site is plain HTML and CSS served as-is by GitHub Pages from the `main` branch. There is nothing to build or install.

## Run it locally

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080/> and <http://localhost:8080/fr/>.

## Documentation

| File | Contents |
|---|---|
| [AGENTS.md](AGENTS.md) | Rules, decisions, architecture and conventions, for AI agents and humans alike. |
| [TODO.md](TODO.md) | Open manual tasks. |
| [.agents/skills/](.agents/skills/) | Step-by-step procedures (add a publication, add news, preview, publish). |
| [CLAUDE.md](CLAUDE.md) | Pointer to AGENTS.md plus Claude Code notes. |

## Repository layout

```
index.html              English page
fr/index.html           French page
assets/css/style.css    Styles (light and dark themes)
assets/papers/          Paper PDFs
assets/images/          Photo and paper thumbnails (images/papers/*.webp)
icon.svg, favicon.ico, apple-touch-icon.png   Favicons
sitemap.xml, robots.txt Crawler files
CNAME                   Custom domain for GitHub Pages
.agents/skills/         Agent skills (.claude/skills links here)
```

## License

See [LICENSE](LICENSE).
