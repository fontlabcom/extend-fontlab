---
this_file: THEME.md
---

# Extend FontLab theme

The catalogue uses the published fly-january 0.1.1 theme on ProperDocs and
MaterialX. Both the local builder and GitHub Actions read `src_docs/mkdocs.yml`.

## Configuration

- `theme.name: fly-january` selects the templates. Keep the `fly` plugin and the
  bare `search` plugin with English as its indexed language.
- `extra.fly.chrome: fontlab` supplies the FontLab menu and footer.
  `extra.fly.chrome_options.site-label` sets the menu label to “Extend FontLab”.
  Fly 0.1.1 renders both bars dark. The catalogue keeps a light page palette.
- Keep catalogue-specific styles in `src_docs/md/css/site.css`. Configure
  shared colour and typography through the theme’s `extra.fly` options.
  Body text uses locally available Outfit or the system sans serif.

## Build and verification

Run `bash build.sh` to rebuild `docs/`, which GitHub Pages serves at
[extend.fontlab.com](https://extend.fontlab.com/). Run
`uv run python -B -m unittest discover -s tests_docs -v` for the docs checks.
Inspect generated pages for theme assets, a single FontLab menu and footer,
and the English search index at `docs/search/search_index.json`.

Browser verification covers desktop and mobile navigation, opening search,
following a result, returning focus on Escape, and the TypeRig screenshot
controls. Preserve public page paths and extension downloads.

The package README documents control ownership, component styling and font
roles. [fly-january 0.1.1 on PyPI](https://pypi.org/project/fly-january/0.1.1/)
