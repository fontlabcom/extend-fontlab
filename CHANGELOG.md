---
this_file: CHANGELOG.md
---

## Unreleased

- Site now uses the fly-january 0.2.1 theme (chrome: fontlab)
- Verified local catalogue routes and fragments, the FontLab menu and footer, and English search indexing for all five authored routes at `81b1bdb` (`tests_docs/test_site.py`).
- Verified the catalogue download's local bytes and published URL in the source at `81b1bdb` (`test_original_catalogue_download_assets_and_licence_are_preserved` and `test_pinned_downloads_match_site_pages`).
- Merged the owner guidance and the Fly migration at `81b1bdb`. The strict build produced 55 files, and the offline suite passed 50 tests with one opt-in live check skipped.

## 2026-11-14 — Functional work order documented

- Added the owner's functional-progress-first guidance and repository-specific priorities, including cross-package compatibility and a later detailed testing pass. Existing mandatory hooks, holds and unfinished work remain in force.
- This change updates guidance and planning only; it establishes no new runtime, installed, native or release result.

## 2026-11-12 — D46 documentation pass

- State at `a42086e`: the https-only redirect refusal (`95869b7`) and the live parity check (`c1519e5`, `632b65b`) above are on main; Documentation CI success on `564df25`, pages build and deployment success on `a42086e`.
- Licence inventory (workspace, Apache-2.0 question): LICENSE is Apache text, no pyproject licence field; optional field recorded as TODO. Live-vs-committed byte differences (Cloudflare) stay open in TODO. No code change.

## 2026-11-11 — https-only redirects for the live parity fetcher (Issue 250)

- `url_fetch` now opens URLs through an opener whose `HttpsOnlyRedirect` handler raises `InsecureRedirect` when a redirect leaves https. `url_fetch` raises that error without retrying. Three new offline tests: the handler refuses an http target and follows an https one, the opener carries the handler, and `url_fetch` does not retry a refused redirect. The existing HTTPError and retry tests now patch `open_url`.

## 2026-11-11 — Live parity check for public routes and download (Issue 250)

- Add `tests_docs/live_parity.py` and `tests_docs/test_live_parity.py`. `compare_live` fetches the 5 pinned routes and the jsDelivr download through an injected fetcher and reports status, sha256 against docs/ or download/, unpinned generated routes and fetch failures. Ten offline tests (fake fetcher, patched urlopen for the HTTPError and retry paths); the live test runs only with `EXTEND_FONTLAB_LIVE=1`.
- First live run (WORK.md): the download matches; all 5 pages differ because Cloudflare Rocket Loader and Web Analytics inject scripts. docs/ is unchanged and the live half stays open.

## 2026-11-10 — live font editing rule (Issue 250, D44)

- AGENTS.md: agents test and edit the font open in FontLab 9, starting from the Desktop VFJs, and may save them.

## 2026-11-10 — Qualification repair integrated; live-byte gate retained

- [Code b793dfe](https://github.com/fontlabcom/extend-fontlab/commit/b793dfe8147b399e5197b531a2176d147e2c8177) is independently accepted at six-path source/main/recovery scope. Both [Documentation jobs](https://github.com/fontlabcom/extend-fontlab/actions/runs/42829099020) pass 37 tests, source epoch and immutable parity.
- Independent finite review accepts [Pages' three successful jobs](https://github.com/fontlabcom/extend-fontlab/actions/runs/42829097619), the 50-file body/OID/archive-mode match and current-source 4212-byte download. Neither the script nor an installation protocol was executed.
- Keep the sole 51-request Cloudflare 403/1010 failure, initial consent failure/single continuation and all unmet inherited highlight-URL literals. Four narrower canonical/light/focus/mobile observations and eight planned screenshots do not establish strict bytes/not-found or full publication acceptance.
- Remove only verified source integration. Keep theme/all routes/search/download/live tasks open; no collector replay, new normalizer, security-rule change, source defect or native/cohort acceptance is inferred.

## 2026-11-10 — Qualify immutable docs output locally

- Require the declared output at HEAD, an exact sole source parent for a nonempty docs-only generated child, and the source commit's build epoch. Check parity against HEAD and include ignored untracked docs files.
- Preserve the existing publisher, race guards, builders, action pins and conditional public Pages request. Eight intended old-guard assertion failures here now become rejections within the same ten scenarios: two valid states pass and eight invalid states fail, with fixture preservation verified.
- The locked 31-distribution environment passed all 37 unrestricted docs tests, Ruff on the changed test module and actionlint. Strict building preserved all 50 generated files. The explicit `check=False` fixture correction preserves expected adverse results.
- Independent combined review, graph analysis, normal main delivery, actual CI/generated qualification, deployment and live verification remain separate. Existing theme, search, download and publication acceptance tasks stay open.

## 2026-11-06 — Issue 233 avoid duplicate source Pages requests

The final Pages request now runs for a bot-generated output commit or a deliberate
manual main dispatch. A normal main push with unchanged output still completes
both immutable build/test/parity jobs and uses its automatic Pages deployment.
The request helper, freshness guards and publication permissions remain unchanged.

The 20-case suite, GitHub expression-engine scenario/mutation checks and actionlint
pass locally. All 56 rendered files and SSG inputs remain exact; no owned-site rebuild
or hosted Pages request ran for this workflow-only correction. The underlying
managed deployment cancellation is unproved. A fresh reviewed source commit is a
bounded recovery attempt, not an established backend reset or live success.
Earlier search, focus and accessibility limits remain. Independent review and
actual delivery/deployment/live verification are still separate gates.



## 2026-11-06 — Issue 233 search pointer layering

Raised only the reparented local search dialog above its outside-click overlay
in the authored site CSS. Strict rebuilding and the unchanged 20-case docs suite
pass locally. Chromium at 1280×900 and 390×900 follows ordinary search-result
clicks to the owned fixes route and exact heading anchor. Escape closes search
and returns focus to its opener; desktop outside-click still closes search.
A deliberate blocked-layer control still prevents the result click.

Exact baseline/corrected-CSS comparison retains the existing outside-focus gap:
focus stays briefly in the hidden input, then moves to the body rather than the
opener. Earlier no-result intermittency and incomplete accessibility checks stay
unresolved. These isolated local checks do not establish full live acceptance.
Independent review, ordinary delivery, Actions, Pages and fresh live verification
remain separate. No native or owner installation acceptance follows.



## 2026-11-06 — Issue 233 light catalogue and guarded Pages workflow

Added a two-job main-push docs workflow with exact source/output checkouts,
source-bound reproducible dates, guarded docs-only ordinary pushes and an
explicit Pages build request after full immutable-output rebuild parity.
Retained ProperDocs 1.6.7, MaterialX 10.1.5, the complete uv lock, all authored
catalogue pages, download bytes, assets, licences, routes and custom domain.
Selected one default/light palette and explicit light menu/footer.
A local paragraph-link underline fixes the measured colour-only link defect;
the original stylesheet prefix and all other authored payloads are retained.

Local strict baseline/build and the 20-case docs suite passed, including remote
failure, permission, stale-source, competing-writer and cross-midnight parity
cases. Independent review, normal integration, actual Actions/token/Pages and
live verification remain separate pending gates. No native or owner installation
acceptance follows. Earlier entries below remain unchanged history.


## 2026-11-05 — approved documentation applied

Task 3 received independent SPEC PASS / QUALITY APPROVED review. Its 52 guides
were applied on 2026-11-05 at 12:48 UTC. The review and application receipts are
`verification/issue-230/task-3-review.md` and `task-3-apply.json` in the workspace.
Both receipts retain their original identities. The application preserved all 21
repository heads, branches, indexes and non-selected diffs.

This entry corrects the current documentation state. The proposal statements below
record the earlier authoring stage. Issue 230 has no milestone commit or push.
Integration, product/native acceptance, installation and publication remain separate.

## 2026-11-05 — inspected documentation scope

Confirmed the current repository layout and verification prerequisites by reading
its files. This entry records inspection only; the proposed guide changes still
need independent review and canonical application. No new product test, native
acceptance, artifact, integration or publication result is claimed.

<!-- workspace-handoff:2026-11-03 -->
## 2026-11-03 — documentation handoff for November 2–3

No new November 2–3catalogue/runtime delivery is attributed here; shared-theme ownership remains unchanged.

No shared CSS/theme build, rendered-site verification or publication occurred in this task.

Observed canonical checkout: `main` at `6adea0b3ab62`. No source integration is performed by this update.

Updated the requested AGENTS/TODO/PLAN/CHANGELOG/README documentation and
recorded the paused state. Existing project text, examples and history remain;
no runtime source, installation, native session, branch/ref, release or site was
changed by this documentation maintenance. Source/archive/ordinary/native and
promotion acceptance remain separate claims. Detailed workspace evidence is
recorded in the root CHANGELOG and retained verification reports.
<!-- /workspace-handoff -->

# Changelog

## 2026-11-10 — Issue 250 documentation round

- AGENTS.md describes the delegation, integration and release workflow.
- WORK.md reset to the current round; the earlier bytes are archived on the owner's workspace data volume, not public.

## 2026-09-23

- Migrated the website from Jekyll to ProperDocs and MaterialX.
- Preserved Markdown content, page routes, downloadable files and specimen assets.
- Added shared FontLab chrome, light/dark mode, search and scoped Basecoat/daisyUI.
- Added uv build dependencies and a reproducible `./build.sh` entry point.


## 2026-11-07 — Exact frontend notices and English search assets

Added exact upstream frontend notices and source-map provenance for the existing MaterialX 10.1.5 payload. Explicit English configuration and a small build hook reject language, corpus, reference, asset-set or hash drift before omitting the 34 unused language helpers. All nine retained core assets, original product legal files, guides, catalogue rows, media, runtime and dependency/build locks are preserved.

The strict site build and all 35 documentation tests pass. The complete new hook has 100% statement/branch coverage; real Git staging, checkout and archives preserve exact legal bytes. An independently installed matching lock reproduces all 50 output bytes and modes. Existing immutable source/output, epoch, concurrency and full-parity workflow checks remain active. Browser and independent review evidence are separate from these local checks.

The public site still requires reviewed source integration, actual hosted Actions, exact generated output and publication/browser qualification.
No product release or installation is claimed. Prior ordinary artifacts remain bound to their recorded revisions; a later Git revision changes genuine hatch-vcs metadata. Full current source archives include these documentation additions; no unchanged-sdist or whole-wheel identity is asserted. Native acceptance and owner installation remain separate.

## 2026-11-10 — integration-round guidance

Require independent verification, fresh upstream/team reconciliation and normal nonforce integration after important rounds. Move only verified solved TODO scope into cumulative history, update remaining plans and continue authorized work; existing preservation and admission holds remain unchanged.
