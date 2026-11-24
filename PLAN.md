---
this_file: PLAN.md
---

# extend-fontlab: remaining plan

The owner’s 2026-11-12 hold on extend-fontlab and extend.fontlab.com applies to every item below. Wait for the owner to lift it before starting this work.

1. Check catalogue package names, routes and download targets against their maintained providers. Prioritize broken navigation, search and downloads. Use focused smoke checks for fixes and preserve public URLs, licence terms and authorship.

2. Verify fly-january on the generated desktop and mobile routes before publication. Follow THEME.md for shared-theme ownership. Check the FontLab menu and footer, local English search, focus on Escape, the TypeRig screenshot controls and downloads.

3. Obtain the owner’s decision on Cloudflare Rocket Loader and Web Analytics for extend.fontlab.com. The owner can disable both or accept the page rewrites. Keep raw live-byte comparisons and record any resulting differences.

4. Deliver the reviewed documentation after fresh graph and remote main checks, then verify both Documentation CI jobs and the applicable Pages publication. Check the source SHA and epoch, the generated commit’s parent and docs-only diff when present, and byte parity after rebuilding. Verify the automatic Pages build or the conditional request for bot-generated output or manual dispatch. Record the deployed revision where available and check for default-branch drift around an explicit request.

5. Check deployed page and download bytes, not-found responses and outstanding highlight URLs. After deployment, rerun `EXTEND_FONTLAB_LIVE=1 uv run python -B -m unittest discover -s tests_docs -p test_live_parity.py -v`. Record raw results separately from CI. Verify the outstanding highlight-URL literals and not-found behavior separately from the five pinned pages and download.
