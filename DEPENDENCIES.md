---
this_file: DEPENDENCIES.md
---

# Website dependencies

The build installs fly-january 0.2.1 from PyPI. It supplies the theme and
`fly` plugin. ProperDocs 1.6.7 builds the site, MaterialX 10.1.8 supplies the
English search implementation, and pymdown-extensions supplies fenced code.

CI uses Python 3.13 and `uv sync --locked --python 3.13` to install the versions
recorded in `uv.lock`. The docs tests use standard-library unittest and PyYAML.
