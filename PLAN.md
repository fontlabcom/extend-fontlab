---
this_file: PLAN.md
---

# extend-fontlab: remaining plan

The website catalogue for FontLab extensions, scripts, plugins and templates.

1. Retain THEME.md ownership rules and verify generated desktop/mobile routes, search and downloads before publication.
2. Resolve the Cloudflare rewriting of live pages (Rocket Loader, Web Analytics beacon) or accept it, then rerun the live parity check (`EXTEND_FONTLAB_LIVE=1`, `tests_docs/test_live_parity.py`) after each rebuild; record deployment and live verification separately.

The strict catalogue build uses `bash build.sh` with the locked fly-january 0.1.1 theme. Run the docs boundary suite with `uv run python -B -m unittest discover -s tests_docs -v`.

Keep shared browser behavior in the shared theme project. Preserve existing downloads, public URLs, licence terms and authorship. Never hand-edit generated CSS as the source fix.

Keep implementation, offline verification, native acceptance and delivery as
separate milestones. Record verified scope in CHANGELOG and current checks in WORK.

3. Qualify remaining strict public entity-byte/not-found scope while preserving
   the recorded Cloudflare failure, consent continuation and unmet highlight-URL
   literals. Retain the independently accepted narrower canonical/light/focus/mobile
   observations; do not infer a source/provider cause or add a normalizer/security
   workaround. Keep all-site routes/search/download/live acceptance open. Deliver
   the factual Markdown successor through review, fresh graph/main guards and
   applicable normal CI, referencing the qualified code milestone rather than a
   recursive own-SHA note. For later affected publication retain source/output
   lineage/epoch/parity, the conditional Pages route and its latest-default race.
