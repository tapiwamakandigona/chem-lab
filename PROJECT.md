# PROJECT.md — ChemLab gauntlet

## Goal

ChemLab at the level of PhET (interaction clarity) and Labster (3D
fidelity): a virtual Cambridge AS/A-Level (9701) Paper 3 practical lab that a
Zimbabwean student on a cheap phone with bad connectivity can open in a
browser and actually *do* the practicals in — apparatus that looks real,
experiments that respond correctly to the chemistry, working fully offline
after first load. Loop runs until Tapiwa stops it.

## Session-start ritual

1. Read this file, `features.json`, and the tails of both progress logs:
   `notes/progress.md` (legacy iterations 1–16) and `progress.md` (current).
2. `npm run lint && npx vite build` must be green before new work.
3. Probe: `uv run python /work/build/chemlab/probe/shot.py <tag>` →
   shots in `/work/build/chemlab/shots/`. Critique blind vs reference.
4. Pick the single most important unfinished feature; work only on that.

## Standing decisions

- Offline-first is non-negotiable: no runtime fetches (fonts, HDRIs, CDNs).
  Target user has intermittent 2G/3G. (2026-08-11)
- Reference bar: PhET for interaction/pedagogy, Labster promo shots for 3D
  look. Judged from probe screenshots each iteration. (2026-08-11)
- Stack stays React 19 + R3F + Zustand + Tailwind + Vite. No new heavy deps
  without need. (2026-08-11)
- Execute directly in one context. Do not spawn subagents, workers or swarms;
  sequence independent research, build and regression work. (Tapiwa's active
  Single-Agent Harness v3.0.1 setup, 2026-08-12)
- Review every new/changed 3D model from multiple camera angles (front,
  side, three-quarter) via probe screenshots before calling it done —
  single-angle review missed a clipped voltmeter. (Tapiwa, 2026-08-12)
- Add a hands-on apparatus-setup mode: learners place and assemble equipment
  themselves, with tactile snap/alignment animation and chemistry-valid setup
  interlocks, rather than every practical beginning preassembled. Build this
  as a reusable interaction system and roll it across practicals. For every
  realism pass, log actual apparatus-photo/technical-diagram references,
  compare proportions and assembly from front/side/three-quarter/mobile, and
  correct models/animation against those sources. (Tapiwa, 2026-08-13)
- Public landing copy leads with the practice outcome, uses only current
  product proof (14 practicals, 19 guide units, 3 marked mock papers),
  carries the independent-product disclaimer and never invents learner
  outcomes, partner logos or Cambridge endorsement. (2026-08-12)
- Public release surfaces use the ChemLab flask mark and the self-hosted
  Inter/JetBrains Mono system; generated social artwork must be rebuilt
  with `python3 tools/generate_social_assets.py` when product counts change.
  (2026-08-12)
- Keep local probes serial because each owns port 8797. In GitHub Actions,
  shard the same canonical ordered gate list across isolated runners; deploy
  only after every shard succeeds. Since 2026-12-19 Vercel deploys `main` on
  push, so this holds by running every shard on the pull request and merging
  only green PRs; post-merge `verify-live` confirms the served bundle. Bound best-effort screenshot waits so a
  slow software renderer cannot advance live simulations by minutes.
  (2026-08-12)
- Keep each CI shard comfortably below its 75-minute job cap; isolate the
  slowest software-rendered simulations rather than raising that outer cap.
  `validate_shards()` must still prove exact, duplicate-free canonical gate
  coverage. (Actions run 31636085980, 2026-08-12)
- Within a probe, keep only one WebGL page alive at a time. Close the desktop
  page before opening its mobile page: simultaneous SwiftShader canvases can
  starve the new page before React mounts, producing false missing-control
  timeouts after all desktop assertions have passed. (Actions run
  31636085980, 2026-08-12)
- State-bearing frame windows use accumulated `clampSimDelta(dt)`, never
  `clock.getElapsedTime()`. One slow SwiftShader frame can exceed a short
  wall-time window entirely; wall clock remains valid only for cosmetic
  animation and UI-only accelerated waits. (Actions run 31636085980,
  2026-08-12)
- CI must install browser-test dependencies from the pinned
  `requirements-test.txt`, lint and audit before building, and verify the
  deployed bundle plus robots/sitemap with bounded retries. Gate defaults are
  repository-relative; machine-specific paths are never the portable default;
  product assertions receive one attempt rather than a retry that could hide
  a deterministic defect.
  (2026-08-12)
- The iodine–propanone timed-rate practical uses sodium thiosulfate titration,
  which the official 2025–2027 syllabus names explicitly and 9701/34/O/N/24
  uses. Delayed starch addition near the pale-yellow endpoint is a scored
  technique with a persistent-complex consequence, not another colour skin.
  (implemented, 2026-08-12)

## Constraints

- SwiftShader probes ≈ 1–10 fps; allow settle time, don't judge perf there.
- Probe port 8797; never run two probes at once.
- Cambridge 9701 numbers (concentrations, ΔH, rate laws) must stay correct —
  the chemistry is the product.

## Current phase

build — fix render-breaking defects first (offline fonts, lighting), then
raise apparatus/scene fidelity, then interaction depth, then mobile polish.

## External critique triage (2026-08-12, from Tapiwa's reviewer)

Verdict: the headline is correct — the live domain is weeks stale because CI
has never gone green, so deploy never fired. Deploy-blocking work stays first.
Triage of the rest, against the CURRENT (undeployed) build:

Already fixed in the undeployed build (ships with next green CI):
- designed flask favicon.svg (emoji data-URI gone); og:/twitter/canonical
  meta prerendered in index.html; independent-Cambridge disclaimer + footer
  (data-testid=independent-disclaimer, FAQ entry); manifest description says
  fourteen practicals; robots.txt + sitemap.xml real files; landing page with
  pitch/proof/screenshots; viewport allows pinch zoom (maximum-scale removed);
  quality auto-detect by device (store.js detectQuality) with LOW/MED/HIGH/ULTRA.

Implemented in iter-44, queued behind the current release verification:
- B1 soft-404 view: explicit branded not-found state, noindex metadata and a
  canonical return action on unknown paths.
- B3 HTML-shell first paint: useful branded status works before JavaScript and
  states an evidence-bound ~1 MB compressed first visit; CI enforces the size
  budget.

Accepted, new backlog (do after deploy is green):
- B2 progress export/import: localStorage progress → export code / file and
  import on another device (shared phones are the norm, not the edge).
- B4 defer three.js vendor chunk off the launcher (import behind LabViewport)
  so the menu/guide/mock papers are readable before 3D loads.
- B5 WebGL-failure fallback message with the text practicals still usable.
- B6 teacher layer (class code + milestone visibility) — biggest product
  lever; needs design; likely server or share-code based.
- B7 exam-timer mode for mock papers (Paper 3 time pressure is a scored skill).
- B8 contact/report-an-error link in footer.
- B9 launcher: title visible on 390px first paint; label the guide badge.
- B10 light theme / high-brightness mode for outdoor low-nit screens.
- B11 "lite" text-only mode (guide + mocks, no 3D) for data-capped users.
- B12 hands-on setup mode: reusable drag/place/snap apparatus assembly with
  valid-setup interlocks and polished animation; begin with a representative
  Paper 3 practical, then expand across the library.
- B13 reference-led apparatus realism pass: source log of real lab photographs
  and technical diagrams; correct dimensions, glass thickness, joints,
  clamps, liquids, materials, lighting and motion across multiple angles.

Explicitly out of scope for the build loop (business decisions for Tapiwa):
pricing/licensing, analytics choice, demand-test
kill gate, NGO/press outreach. Documented so the loop stops re-deciding them.

## Standing decision (2026-08-13): classroom / teacher tier
Owner approved building a teacher-class tier. Architecture decisions, made to protect the
two properties that make the product work (offline-first, no learner account):

1. **Driver interface, not a hard Appwrite dependency.** `src/lib/classroom.js` defines the
   operations (createClass, listClasses, publishAssignment, joinClass, fetchAssignment,
   submitResults, listSubmissions) and takes a driver. `localDriver` persists to
   localStorage with zero network — this is what the probe gates run against, so classroom
   gates stay deterministic and offline. `appwriteDriver` talks to Appwrite for real use.
2. **Learners stay accountless and pseudonymous.** Joining a class needs a 6-character code
   and a learner-chosen alias — never an email, never a real name. Schools deal with minors;
   collecting identity would be a liability and would break the offline-first promise.
   Submission payload is the existing `chemlab-progress` export format (already versioned).
3. **Assignments are cacheable data, not live sessions.** Fetch the assignment once, complete
   it offline, submit when a connection exists. Nothing about doing a practical requires
   the network.
4. **Teacher accounts are the only real accounts** (Appwrite Auth, email + password, verified).
   Blocked pending an Appwrite API key with `databases.*` + `users.read` scopes; the current
   key is deploy-scoped only.

## Standing decision (2026-08-13): product name is "ChemLab"
Owner directive: "just name it Chemlab". The `ZW` suffix is dropped everywhere — titles, meta,
PWA manifest, disclaimer, social cards, boot screen, README. The wordmark keeps its two-tone
identity by moving the cyan accent from `ZW` onto `Lab`: Chem**Lab**. Gate assertions on the old
copy were updated in the same commit (an owner-directed spec change, not a weakened check).
Domain stays chemlab.tapiwa.me, which now matches the name exactly.

## Standing decision (2026-08-13): classroom tier is live on Appwrite
Backend provisioned and verified: database `chemlab`, collections `classes`, `assignments`,
`submissions`, unique index on join codes. Provision with `tools/provision_appwrite.py`
(idempotent). Two keys exist on purpose — the original deploy key and a separate 12-scope data
key — so a data-key mistake cannot break deploys. Web platforms registered for
`chemlab.tapiwa.me` and `localhost`.

Client config in `.env.production` (endpoint + project id) is public by design; the server key
never reaches the browser. Driver selection is a runtime decision so the shipped bundle is the
bundle the gates exercise: `localStorage['chemlab-driver'] = 'local'` forces the offline driver.

Owner's teacher/admin account exists and is email-verified (Appwrite user
`6a7e0b740a04269e8642`, `tapiwamakandigoner@gmail.com`); the password is in the sandbox secrets
file, not in this repo.

Open owner decisions unchanged: analytics (never silently enabled), pricing/licensing for the
teacher tier, demand testing, NGO outreach, press.
