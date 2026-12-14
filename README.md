---
this_file: README.md
---

# extend-fontlab

The website catalogue for FontLab extensions, scripts, plugins and templates.

Edit Markdown in `src_docs/md/` and configuration in `src_docs/mkdocs.yml`. `docs/` is generated output; `download/` contains downloads. Read THEME.md for shared theme ownership.

## Development

With uv and Python 3.13, run `bash build.sh` for a strict clean build into
`docs/`. Both the local wrapper and CI use `src_docs/build.sh` and
`src_docs/mkdocs.yml`. Run the docs suite with
`uv run python -B -m unittest discover -s tests_docs -v`.

Keep shared browser behavior in the shared theme project. Preserve existing downloads, public URLs, licence terms and authorship. Never hand-edit generated CSS as the source fix.

Use an isolated checkout. Read [AGENTS.md](AGENTS.md) for workflow and
[TODO.md](TODO.md) for pending work. The Issue 230 documentation reconciliation
does not establish a new runtime, native or release result.

## Existing usage and reference

# extend-fontlab

Extensions, scripts, plugins, templates for the FontLab font editor

## Build the website

ProperDocs renders `src_docs/md/` with the fly-january 0.2.1 theme installed
from PyPI. GitHub Pages serves the generated `docs/` directory.

<!-- shared-theme-integration:start -->

## Shared FontLab theme integration

The theme supplies the FontLab menu and footer. The menu label is “Extend FontLab”.
Site-specific styles live in `src_docs/md/css/site.css`. See [THEME.md](THEME.md)
and the [fly-january adoption guide](https://pypi.org/project/fly-january/0.2.1/).

<!-- shared-theme-integration:end -->

## Main-branch publication

`build.sh` runs the strict clean builder using the existing uv lock. The builder
uses the checkout date unless `SOURCE_DATE_EPOCH` is provided. Actions captures
the source date once and reuses it for both builds, including the immutable
commit containing generated output.

Every main push builds the exact event commit. Only generated `docs/` may be
committed, after a fresh remote-main check; ordinary push rejects competing
writers. A dependent read-only checkout rebuilds that exact output commit and
requires complete output parity. A normal main push with unchanged output uses
the automatic Pages build; bot-generated output or a deliberate manual main
dispatch explicitly requests a legacy Pages build. Pages must use default `main`
and `main:/docs`. The API builds latest
default; before/after head checks expose, but cannot atomically prevent, drift
during its request. Actual run/deployment/live proof is separate from local tests.
