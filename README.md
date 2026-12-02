# Clark Bikman — Portfolio

**Live site: https://cbik6.github.io**

My portfolio: resume, results, and the software I've built at the intersection of accounting and code.

| Page | What's there |
|---|---|
| [Home](https://cbik6.github.io) | Selected results, career by year, and projects at a glance |
| [Resume](https://cbik6.github.io/resume.html) | Education, experience, ventures, and skills |
| [Projects](https://cbik6.github.io/projects.html) | Bucketbook, Shuttrflow, a firm tie-out tool, and a restaurant go-to-market analysis |

## How it's built

- Written in [Quarto](https://quarto.org); pages are the `.qmd` files in the root
- Styles live in `ledger.scss`; the design system is described in [DESIGN.md](DESIGN.md)
- Rendered with `quarto render` into `docs/`, which GitHub Pages serves from the `main` branch

To update the site: edit a `.qmd` file, run `quarto render`, then commit and push.
