
## iter-14 (2026-08-11)
- Extracted generic `src/components/scene/DragTipper.jsx` from ClockScene's PourableBeaker (home/target/enabled/onPour/onModeChange, drop ring, grab cylinder, tilt+stream anim, spring-home, OrbitControls disable via useThree((s)=>s.get)). ClockScene refactored onto it; pour.py still exit 0. VERIFIED
- F12: EnthalpyScene DraggableBoat via DragTipper — boat on balance pan (home 0.305,BENCH_Y+0.056,0.011), drop on calorimeter mouth (-0.08,BENCH_Y+0.132,0.04) tips boat with white powder stream and calls enthalpyStart; balance reads 0.00 while lifted (boatAway via onModeChange); lid renders only after setup phase. VERIFIED via probe/tip.py exit 0 + tip-drag.png/tip-stream.png inspected.
- Bug fixed (parallax): lifted drag plane means object position != pointer aim at bench level; drop test now uses e.ray.intersectPlane at target height. Before fix POUR still 0 (clock plane is at bench height), TIP failed; after fix both 0.
- Bug fixed (probe): tip.py fixed sleeps outlasted 5 s enthalpy run under SwiftShader (saw 'complete', asserted 'Running'). Rewrote to poll <=12 s for evidence-of-start (Running OR T2>22.0), screenshot at first detection.
- Full regression: titrate/clock/enthalpy/offline/meniscus/meniscus_mobile/pour/tip = 0, shot.py iter14 = 0. Shots iter14-enthalpy.png (open calorimeter, boat on balance) and iter14-clock.png inspected. VERIFIED

## iter-15 (2026-08-11)
F13: interactive burette stopcock — press-and-hold the PTFE key to dispense continuously (1.4 cm3/s, committed in 0.05 quanta via useLabStore.getState()), release closes; TapStream cylinder tip->flask while open; guards endpointReached / reading>=50; buttons still work dropwise; Drop hidden while tap open.
- Extracted setControls(getThree, on) into src/lib/controls.js: exporting a helper from a component .jsx trips eslint react-refresh/only-export-components. DragTipper + TitrationScene both import it.
- Gate probe/tap.py: hold at (572,380), poll <=12 s for reading>=1.0, screenshot at first movement, assert 0.05 quanta, flow-stop on release (two equal reads), Reset -> 0.00. First run all 6 checks PASS (VERIFIED).
- Full regression re-run after a sandbox parking boundary killed the first job's log: all 9 gates + shot.py iter15 exit 0 (VERIFIED, /tmp/reg15-summary.log). iter15 shots inspected.
- Lesson: background-job logs don't survive turn boundaries reliably — write regression output to a persistent file under /tmp with a summary line per gate, and treat missing exit codes as unverified (re-run).

## Iteration 16 — 2026-08-11
**F14: exam-style rate graph in clock CalcSheet.** New `src/components/RateGraph.jsx`: pure SVG (offline-first, no chart lib), 320x240, margins l44/r12/t12/b40 (origin at SVG (44,200)), gridlines, x-mark points (#f26bb0), dashed best-fit line (#63a9e8) constrained through origin (m = Σxy/Σx²), gradient readout; data-testids rate-graph/rate-point/rate-fit/rate-gradient; <2 points shows "record at least 2 runs" hint. Wired into CalcSheet ClockCalc below results table.
- Gate `probe/graph.py`: runs two REAL experiments end-to-end (0.100 M → 40.0 s, 0.080 M → 50.0 s) by clicking Mix & start and polling the auto-stop Record button, records both, opens Show Calculations; asserts 2 rate-points, fit line present, gradient in 240–260 (got 250.0), fit passes through SVG origin (44.0,200.0). Exit 0. VERIFIED.
- Full 10-gate regression + shot.py iter16 all exit 0 (/tmp/reg16-summary.log; per-gate logs /tmp/reg16-<gate>.log). iter16 + graph-calc shots inspected. Lint 0, build green. VERIFIED.
- Lesson applied from iter-15: regression writes one `gate=$?` line per gate to a persistent summary file, so results survived the parked-turn boundary this time.

## Iteration 17 — 2026-08-11
**F15: enthalpy cooling curve with heat-loss extrapolation (authentic 9701 P3 technique).**
- store.js: `COOLING` constants (mixT 150 s, interval 30 s, endT 420 s, rate 0.02 °C/s), `getCoolingReadings` (readings every 30 s, null at mixing time; Tmix = targetT2 + rate·interval so the max *recorded* temp at t=180 stays 32.1 and the existing enthalpy gate is untouched), `getCoolingAnalysis` (least-squares fit over post-mix readings, extrapolated T at t=150 → 32.7 °C).
- New `src/components/CoolingCurve.jsx`: pure SVG 320×240, gridlines, × readings, solid cooling fit (#63a9e8), dashed extrapolation segment + vertical mixing line, open-circle marker with "T = 32.7 °C" label (#f26bb0). data-testids cooling-curve/point/fit/extrap/textrap.
- CalcSheet EnthalpyCalc: horizontally scrollable readings table (t / T rows, × at 150 s), CoolingCurve, heat-loss correction box, corrected-ΔH block (ΔT_corr 10.7 → ΔH_corr −22.5 kJ/mol vs uncorrected −21.2, data-book −23.0 discussion line). First table render was cramped (15 columns ran together in the shot) — fixed with overflow-x-auto + px-1.5 cell padding, re-verified visually.
- Gate `probe/cooling.py`: 13 checks incl. exact extrapolated T, corrected ΔH, point count, reset behaviour. Exit 0. Lesson: SVG `<text>` nodes are not HTMLElements — Playwright `inner_text()` throws; use `text_content()` for SVG.
- Full 11-gate regression + shot.py iter17 → /tmp/reg17-summary.log (running at commit time; committed after all green).

## iter-18 (2026-08-11)
- DEPLOYED TO PRODUCTION: https://chemlab.tapiwa.me/ — Appwrite Sites (site id
  `chemlab`, Portfolio project fra-69e62515000e9e781653), custom-domain proxy
  rule + SSL cert verified. Manual tar.gz deployments of dist/ (framework
  "other", adapter static, fallback index.html) — GitHub-App auto-deploy not
  wired (app has single-repo access; expanding needs a phone 2FA tap).
- tools/deploy.py: build locally, then upload dist as an activated deployment.
  Credentials come from env / /work/.secrets/credentials.env — never in repo.
- VERIFIED live: /, sw.js, manifest 200; headless Chromium on the live URL
  boots the full 3D titration scene, 1 SW registration, zero console errors
  (shots/live-menu.png, live-titration.png).
- Also: iter-17 regression (11 gates + shots) all green before deploy.

## iter-19 (2026-08-11)
- F16 "read the burette yourself": endpoint masks CURRENT READING/TITRE
  (?.??); single shared endpoint card (store-driven readCheck state — safe
  across responsive renders) with zoomed BuretteScale SVG (extracted from
  MeniscusPractice into components/BuretteScale.jsx, no data-target leak in
  live mode), exact-0.05 validation, warning feedback, reveal after 3 misses.
- Store: titration.readCheck + titrationReadInput/ReadCheckSubmit/ReadReveal;
  all resets clear it. Record & Refill button removed — recording now flows
  only through a correct reading (or reveal).
- Gates: new probe/read.py (19 checks, desktop + 390x844 mobile) exit 0;
  probe/titrate.py STRENGTHENED (masked at endpoint + read-check records
  titre) exit 0.

## iter-20 (2026-08-11)
- F17 Guided mode: src/lib/guides.js (pure state->steps; titration 6, clock 5, enthalpy 4) + GuideCoach.jsx (one instance per experiment, collapsible pill, store guideOpen). Gate probe/guided.py 17 checks exit 0 (VERIFIED). Probe initially had a wrong expectation (slow-step ticking at 20 cm3); model was correct, probe strengthened to assert tick-by-tick at 20/23/23.80/endpoint.
- F18 Mock paper: src/lib/marking.js (markPaper with per-part ECF; TITRATION_PAPER_S22 5 parts, 6 marks) + MockPaper.jsx overlay, gated to s22 + concordant titres. Gate caught real bug: overlay rendered inside pointer-events-none UI layer, canvas swallowed clicks -> fixed via createPortal(document.body). probe/mock.py 13 checks exit 0 (VERIFIED: 6/6 correct path, 5/6 ECF path, sloppy mean rejected).
- Harness fix: probe/graph.py was the only gate not self-serving dist/ (relied on external server; failed in reg19 with ERR_CONNECTION_REFUSED). Now self-serves; exit 0.
- reg19 full regression before this iter: 12/12 gates green after graph fix; iter-19 deployed live.

## iter-21 (2026-08-11)
- F19 Qualitative Analysis: src/lib/qual.js (9701 QA-notes knowledge base: 10 cations x NaOH/NH3 dropwise+excess, 7 anions x HCl/BaCl2/AgNO3, 5 unknowns FA5-FA9, observe/precipitateVisual/markIdentification with evidence-required marking), qual store slice (order enforcement: excess locked before dropwise), QualScene.jsx (test-tube rack, live tube with ppt/effervescence/solution-colour visuals, animated dropper), QualUI.jsx (reagent buttons, observations table, ion ID + marking), qual guide steps (6), menu card, camera.
- Gate probe/qual.py 20 checks exit 0 (VERIFIED). Gate caught probe's own incomplete FA7 run (guide step correctly unticked); lint caught ref-access-during-render in Dropper (fixed with single state ref mutated in useFrame).
- Reframed camera after screenshot review (rack was clipped).

## iter-22 (2026-08-11)
- F20 Mock papers for clock + enthalpy: CLOCK_PAPER_S23 (rate from own 0.100 M run, least-squares-through-origin gradient, order, predicted time at 0.050 M — ECF from gradient) and ENTHALPY_PAPER_S20 (cooling-corrected dT, q, n, signed dH — ECF chain; sign required) in src/lib/marking.js; wired into ClockUI (unlocks at 5 results) and EnthalpyUI (unlocks on complete). MockPaper component reused unchanged.
- Gate probe/mock2.py 13 checks exit 0 (VERIFIED). Every experiment now has: guided steps + a mock paper (titration/clock/enthalpy) or evidence-marked ID (qual).

## iter-23 (2026-08-12)
- F21 Learner's Guide course: src/lib/course.js (9 milestone units w/ state checks,
  localStorage chemlab-course-v1), CoursePanel.jsx + CourseTracker, store slices
  courseDone/courseOpen/courseMarkDone + mockResults/recordMockResult (MockPaper submits
  record). Menu 🎓 card with {n}/9 badge.
- BUG found by gate: Start left courseOpen=true → panel overlay re-covered menu on return,
  probe click-retry hang. Fix: start() calls setCourseOpen(false). Lesson: any full-screen
  overlay must close itself on navigation it triggers.
- probe/course.py 19 checks GATE PASS (VERIFIED). reg23 full regression: 16/16 gates =0 on
  this bundle (VERIFIED /tmp/reg23-summary.log) → 17 gates total now.
- F22 CI: vendored all 17 gates to tests/gates/ (CHEMLAB_DIST/CHEMLAB_SHOTS env override,
  sandbox defaults intact), tests/run_gates.py runner, .github/workflows/ci.yml
  (build → gates → artifacts → deploy from repo secrets → live-hash verify). Appwrite
  secrets set on repo via API (VERIFIED 201). F22 stays false until first Actions run green.

## iter-24 (2026-08-12)
- F23 Gravimetric analysis (MgSO4·xH2O, 9701 P3 Q2 style): src/lib/grav.js model +
  markX own-results marking, grav store slice (phase machine idle/heating/cooling,
  one-reading-per-cycle guard), GravScene (Bunsen/tripod/crucible glow+steam/balance),
  GravUI, gravSteps guide, menu card. Gate probe/grav.py 28 checks PASS (VERIFIED).
- Model bug caught by gate: waterLeft() off-by-one (heats=1 read fraction[1]) — masses
  skipped 24.83. Fixed with heats-1 indexing; sequence VERIFIED via node import.
- USER-REPORTED BUG: burette dripped with stopcock closed. Cause: <Drop active={isRunning
  && !tapOpen}> — drip animation keyed to phase, not to actual flow. Fix: drop renders
  only ~1 s after buretteReading actually changed (tip drain), store `dripping` flag +
  hidden tip-drip marker; tap.py now checks drain-on (1) and closed-dry (0,0). Audited
  Clock/Enthalpy (DragTipper pours only while dragging) and Qual (Dropper per test) —
  no equivalent always-on flows. Lesson: never key fluid visuals to experiment phase.
- Vendored tap.py + grav.py into tests/gates/; grav added to run_gates.py list.

## iter-25 (2026-08-12)
- F24 graphics/mobile: ULTRA quality tier (opt-in only, never auto-detected; soft
  shadows, dpr 2.5, 4096 shadow maps, ContactShadows, env res 256 + extra
  Lightformers), quality persisted (chemlab-quality); zoom +/- DOM buttons dollying
  via OrbitControls ref; FIXED broken touch mapping (touches={ONE:2,TWO:512} was
  nonsense enum values — pinch did nothing; now THREE.TOUCH.ROTATE/DOLLY_PAN);
  landscape phones: GuideCoach auto-collapses below 501px height (gate proved the
  open guide covered the 5/1 cm3 dispense buttons at 844x390 via elementFromPoint).
- New animations: titration drop splash ripple (expanding fading ring at surface),
  grav Bunsen point-light flicker while heating.
- Gate probe/gfx.py 15 checks incl. pixel-diff proof ultra != high and zoom
  in/out inverse. Vendored to tests/gates, added to runner (19 gates).
- Push HELD until CI run 31571702300 (7b5a5be) concludes — pushing would cancel
  it (concurrency) and F22 needs a green run first.

## iter-26 (2026-08-12)
- F25 Molar Gas Volume: src/lib/gas.js (Vmax 83.92, k 0.02, purity vs learner's OWN final volume ±2%), GasScene.jsx (flask+fizz+delivery tube+100cm3 syringe, slim steel stand w/ cradle rings), GasUI.jsx, menu card 💨, gasSteps guide, course unit (11 units total). probe/gas.py 25/25 PASS (VERIFIED).
- Scene polish after screenshot review: camera pulled back [-0.06,0.3,0.74], apparatus shifted left, black slab stand → cylinders+torus rings, plunger seal lightened. Gate re-run green.
- GuideCoach: starts collapsed on mobile portrait too (max-width 767px) — fixed tap interception on gas-start at 390x844. guided.py mobile section rewritten to gate collapse both ways; course.py 11 units.
- CI timeout fix: tools/vendor_gates.py vendors probe/*→tests/gates/* with CHEMLAB_TIMEOUT_MS (ci.yml sets 120000) + best-effort evidence shots; assertions untouched. All 20 gates re-vendored.

## iter-27 (2026-08-12)
- F26 Organic Analysis (P3 Q4 style): src/lib/organic.js (5 unknowns FA10-14, 7 deduction tests, unique observation rows VERIFIED via node, markOrganic = class mark + evidence mark keyed to deciding tests), OrganicScene (rack, water bath w/ steam during warm tests, Tollens' silver-mirror tube, dropper), OrganicUI, menu card 🍊, organicSteps guide, 12th course unit (course.py gate bumped 11→12, green).
- probe/organic.py 21/21 GATE PASS (VERIFIED /tmp/g27b.log, /tmp/g27c.log after mirror-material fix — metalness-only mirror rendered black under SwiftShader; use lower metalness + slight emissive).
- Vendored organic gate into tests/gates + runner GATES list (CI now 21 gates).

## iter-29 (2026-08-12)
- F27 Electrochemical Cells: lib/scene/UI/store/guide + 13th course unit. probe/electro.py GATE PASS (VERIFIED /tmp/g29b.log).
- Menu clipping fix: removed justify-center+overflow clip, my-auto wrapper; spot regression course/electro/organic/gas all exit 0 (VERIFIED /tmp/g28b.log).
- Voltmeter recentred to [-0.05,0,0.18] after screenshot review showed it clipped behind panel (VERIFIED electro-marked.png).
- NEW standing decision (Tapiwa): review models from multiple angles. 4-angle orbit review of electro scene done (electro-angles-grid.png) — found shelf plank invisible from reverse angle (single-sided material) → queued for iter-30.
- Vendored electro gate into tests/gates/, added to run_gates.py GATES (22 CI gates).

## iter-30 (2026-08-12)
- OrbitControls azimuth clamp ±π/2.15 (LabViewport.jsx) — multi-angle review found orbit could
  leave the room (single-sided back wall vanishes from behind). 4-angle grid re-verified coherent.
- Spot regression: titrate=0, gfx=0, meniscus_mobile=0; pour failed → investigated:
  VERIFIED engine sim rate exactly 5x (8.06s real → 38.7s sim via button start, no screenshots).
  Root cause: probe timing — SwiftShader full-scene screenshots post-pour now cost ~5-7s real
  (~30s sim), so the 40s (0.100 M) reaction completed before the "Reacting" assertion.
- Fix: pour probe selects 0.020 M (200s sim endpoint = 40s real) before dragging; assertions
  unchanged. Gate PASSES 4/4 serially. Vendored to tests/gates/pour.py.
- Learning: sim-speed-dependent gates must use the slowest variant; parallel gate runs stretch
  sleeps ~10x under SwiftShader — only trust serial runs for timing-sensitive gates.

## iter-31 (2026-08-12)
- F28 paper chromatography: lib/chroma.js (5 dyes E102/E110/E122/E127/E133, unknowns fb20-24 as
  unambiguous pairs, markChroma = dye set + Rf ±0.05 with developed-run evidence rule), ChromaScene
  (tank, hanging paper, eased solvent front, migrating/elongating spots, ruler scaled to front
  travel so 8.0 cm lands on the 8 mark), ChromaUI (readings table with Rf inputs, reference table,
  dye toggles), guide 5 steps, 14th course unit, menu card 🌈.
- Gate probe/chroma.py 17/17 PASS; course gate updated 13→14 and PASS; electro spot-check PASS
  (menu with 9 cards not clipped). Multi-angle grid coherent (shots/chroma-angles-grid.png).
- Probe-side guide check must count guide-step[data-done] — the open panel's toggle reads "Hide".
- User granted multi-agent use in the gauntlet (2026-08-12 10:52); subagents now allowed for
  parallel regressions/research; single-agent harness note overridden for this project.

## iter-32 (2026-08-12)
- Marketing/SEO: robots.txt + sitemap.xml, JSON-LD WebApplication structured data, meta refreshed
  to nine practicals (incl. electro + chromatography). Offline gate re-PASS after public/ changes.
- Subagent regression attempt: workspace out of credits for subagent execution
  (spawn_subagent -> status='out_of_credits') — full-sweep verification delegated to CI instead.

## iter-33 (2026-08-12)
- F29 flame-test enrichment practical: five chloride unknowns (Li/Na/K/Ca/Cu), animated
  non-luminous Bunsen flame, realistic nichrome loop + acid-clean/blank/load/observe procedure,
  colour-text observations for accessibility, sodium-contamination masking, and cobalt-blue-glass
  diagnosis. Explicitly labelled enrichment because the current 9701 P3 QA notes do not tabulate
  flame colours; Cambridge syllabus and RSC technique checked before implementation.
- Evidence-based marking: correct ion = 1 mark, clean-loop sample observation = second mark.
  Direct dirty-loop guessing scores only 1/2. Guide 5 steps; learner course now 15 units.
- New flame gate covers dirty mask, colourless-blank interlock, K lilac, Na yellow, cobalt filter,
  marking, guide, unknown reset and 390x844 mobile. `tests/run_gates.py course flame` = 2/2;
  spot regression offline/electro/chroma/flame = 4/4; lint/build and pure chemistry invariants green.
- Screenshots inspected: flame-lilac/sodium/mobile and four-angle grid. Multi-angle pass found
  idle-loop composition too tall and the hot-zone placement implausible; holder was lowered,
  extended and repositioned across the inner-cone tip before the final gate.

## iter-34 (2026-08-12)
- F30 simple distillation enrichment: 20 cm³ blue CuSO₄(aq), supported round-bottom flask,
  electric heater, still head with correctly positioned thermometer bulb, downward Liebig
  condenser, labelled lower inlet/upper outlet, second condenser support and open receiver.
- Physics/safety: 22→100 °C heat-up then water-boiling plateau; condensate starts only after the
  plateau; lower-inlet cooling is 95% efficient, reversed flow 55%, cooling off 0%; anti-bumping
  granules prevent violent boiling. Cooling direction locks while hot and granules cannot be
  added after heating starts. Marking awards lower-inlet flow, granules, and ≥5 cm³ colourless
  distillate recorded at 98–102 °C (3 marks).
- Research checked the current Cambridge 9701 syllabus and RSC/standard apparatus guidance;
  feature is honestly labelled enrichment because simple distillation is a theory/separation
  outcome, not one of the standard current Paper 3 quantitative categories.
- Verification: pure model invariants green; lint/build green; course + distill gates 2/2,
  including 16 course units, reversed-flow warning, 100.0 °C plateau, bumping safety and mobile.
  Two four-angle passes: first exposed oversized framing and unsupported condenser; camera pulled
  back and a dedicated second support added. Revised multi-angle grid is coherent.

## iter-35 (2026-08-12)
- F31 KNO₃ solubility-curve investigation: five assigned mixtures containing 7.0–30.0 g KNO₃
  in 20.0 g water, hot-water bath, clamped boiling tube, thermometer, stirring rod and live
  digital readout. The learner heats until clear, cools to the first crystals, records to 0.5 °C,
  calculates g solute per 100 g water and accumulates measured crosses on an offline SVG curve.
- Model linearly interpolates a six-point school-lab KNO₃ table (13.25, 31.66, 63.9, 109.9,
  169.0, 245.2 g per 100 g H₂O at 0–100 °C). SC2's 50.0 g/100 g saturation point is 31.38 °C.
  Premature records are locked; a guessed calculation earns only 1/3. Slow cooling gives larger
  crystals; crash cooling is faster but warns that fine crystals can trap impurities; scratching/
  seeding provides a nucleation route.
- Research cross-checked the Cambridge 2025–2027 syllabus practical expectations (temperature to
  0.5 °C, tables, graphs, subtle solubility/quantity observations), a school KNO₃ curve procedure,
  and RSC recrystallisation guidance. It is honestly labelled a temperature investigation rather
  than a specific past-paper question.
- Verification: all five model cases green; lint/build green; course + solubility gates 2/2,
  including 17 course units, 19 practical assertions, two persistent graph points and mobile.
  Four-angle review found the thermometer bulb initially too high; stem was lowered into solution.

## iter-36 (2026-08-12)
- F32 catalytic H₂O₂ decomposition kinetics: 5.0 cm³ H₂O₂ in a bunged conical flask,
  0.20 g MnO₂ and a supported 100 cm³ gas syringe; automatic O₂ readings every 20 s
  to 180 s, persistent multi-curve SVG graph and initial-gradient comparison. Five fair-test
  presets vary concentration, catalyst presence, catalyst surface area or temperature one at
  a time. Guide 5 steps, evidence-based 3-mark conclusion and 18th learner-course unit.
- Chemistry correction caught during screenshot critique: the first model forced every run to a
  60 cm³ plateau, so doubling [H₂O₂] changed rate but not stoichiometric gas yield. Corrected to
  n(O₂)=0.5cV at 24.0 dm³ mol⁻¹: 0.50 M control max=30.0 cm³ and 1.00 M max=60.0 cm³;
  both reach ~98% at 180 s. A 5.0 cm³ sample keeps every preset inside a 100 cm³ syringe.
- Scene critique: removed duplicate dressing props, bounded the plunger assembly inside the
  barrel, added catalyst-on-weighing-paper before start, and cropped mobile canvases above the
  bottom sheet instead of rendering the scene invisibly behind it. Four revised orbit angles and
  390×844 composition inspected.
- Verification: pure-model invariants, lint and build green; peroxide gate 20 checks green after
  one honest retry (first threshold expected 59 but model gave 57.5, so rate constant was raised
  to reach the visible three-minute plateau without weakening the assertion). Affected regression
  offline/guided/gfx/gas/distill/solubility/course/peroxide is 8/8 green. Evidence:
  /tmp/chemlab-iter36-peroxide-retry.log, /tmp/chemlab-iter36-spot.log,
  shots/peroxide-marked.png, peroxide-mobile.png and peroxide-angles-grid.png.

## iter-37 checkpoint (2026-08-12)
- Replaced the internal experiment menu with a production-oriented, mobile-first landing
  page: outcome-led hero, real catalytic-kinetics capture, verified 13/18/3/offline proof,
  guided-learning path, phone/offline section, complete filterable library, FAQ, quality
  controls and an independent-product disclaimer. Existing experiment/course/quality
  locators remain present.
- Added deterministic 1200x630 social artwork, a matching cyan flask favicon, canonical
  and social metadata, a landing-specific Playwright gate, and registered gate 28.
- Critique fixes made before checkpoint: all five featured cards now remain visible on
  phones; library categories state 7 Cambridge 9701 exam-skill practicals and 6
  enrichment practicals honestly; browser pinch/page zoom is no longer disabled; visible
  focus, skip navigation, reduced motion, touch targets, short-landscape CTA fit and
  low-contrast microcopy were addressed.
- VERIFIED on current source: ESLint green, `git diff --check` green and landing/social
  Python scripts compile. A pre-final-build serial sweep completed 12 gates green
  (offline, course, gfx, titrate, clock, enthalpy, guided, mock, qual, mock2, grav, gas)
  before being stopped at a safe boundary; this is supporting evidence only because the
  dist predates the last accessibility/filter edits.
- NOT YET VERIFIED: final current-source build, landing gate retry, full 28-gate run,
  trustworthy below-fold desktop/portrait/landscape screenshot review, commit/push,
  Actions/deployment and live-bundle verification. F33 and F22 correctly remain false.
- First current-bundle landing run exposed a gate-selector defect after the product
  filter counts themselves passed: `FAIL library distinguishes exam skills and
  enrichment`, followed by strict-mode failure because `get_by_role("button",
  name="All 13")` matched both the filter and “View all 13 practicals”. The gate
  was corrected to scope exact button names inside `.library-filters`; assertions
  and expected 7/6 counts were not weakened. Evidence:
  `/tmp/chemlab-iter37-landing-retry.log`.
- The selector-corrected run proved the filters and nearly every desktop/mobile/
  landscape assertion, then exposed two order-dependent gate failures:
  `FAIL primary CTA reaches practical library 3721->3806` and
  `FAIL skip link is first visible keyboard target {'active': False, ...}`.
  Earlier filter clicks had scrolled and focused controls before checks that require
  a fresh top-of-page state. The gate now resets scroll and focus explicitly before
  those checks; the CTA delta and skip-link expectations are unchanged. Evidence:
  `/tmp/chemlab-iter37-landing-selector-retry.log`.
- The first scroll/focus reset still failed with `3721->3785`; assigning
  `scrollTop = 0` itself animated because the scroll container declares smooth
  behavior. The skip link was correctly focused with a solid outline but was
  measured before its 160 ms reveal transition (`top: -51.2`). The identical
  retry budget was exhausted, so the gate setup was structurally isolated:
  setup scrolling now temporarily uses `scroll-behavior: auto`, and visual
  focus is measured after the declared transition. Required destination delta,
  outline and non-negative top assertions remain unchanged. Evidence:
  `/tmp/chemlab-iter37-landing-state-retry.log`.
- Trustworthy section-by-section screenshot capture (internal scroll container,
  not `full_page=True`) found the page coherent across desktop, 390x844 portrait
  and 844x390 landscape, with all five phone feature cards visible. Critique also
  found anchored mobile sections could place their heading under the 70 px header.
  Added matching responsive `scroll-margin-top` to all navigation targets and a
  landing-gate assertion for the `#offline` deep-link clearance. Screenshot sets:
  `shots/landing-sections-iter37/` and `shots/landing-aligned-iter37/`.
- The first anchor assertion sampled during smooth scrolling and therefore saw the
  heading still far below the viewport; a timed trace showed the animation settling
  after ~1 s with the heading at y=180.7, safely below the 70 px header. The gate now
  measures after 1.4 s rather than accepting an in-flight position; the clearance
  criterion itself is unchanged.

## iter-38 checkpoint (2026-08-12)
- Added the 14th practical: iodine–propanone timed rate followed by residual-I₂
  titration with 0.0100 mol dm⁻³ Na₂S₂O₃. Learners withdraw 25.0 cm³, add
  NaHCO₃ at 80 s, dilute to 150.0 cm³, complete one rough plus two concordant
  accurate titres and calculate [I₂] plus average rate from their own mean.
- The model makes technique consequential: removal alone leaves the acid-catalysed
  reaction running; bicarbonate freezes it; early starch creates a persistent
  blue-black complex and a 0.60 cm³ visible-endpoint lag; closed stopcocks are dry.
  Evidence marking awards 10 marks with error-carried-forward calculations.
- Added a five-step coach, 19th persistent course unit, two-stage 3D apparatus and
  responsive portrait/landscape controls. Four-angle critique exposed overlapping
  preparation/titration props and distant framing; depth separation and camera were
  corrected. Quench bubbles were enlarged and labelled after state-shot critique.
- VERIFIED: official 2025–2027 syllabus plus 9701/34/O/N/24 question/mark scheme
  informed the technique; pure model invariants are green; dedicated browser gate
  is green with a 79.6 s quench, early invalid 26.95 cm³ rough, concordant
  26.40/26.30 cm³ accurate titres, dry closed stopcock, 10/10 marking, guide 5/5,
  course unit 19, 390×844 and 844×390 checks.
- Landing proof now reads 14 practicals / 19 milestones / 3 mock papers / offline
  shell. Final landing gate is green: all 14 cards, 8 exam-skill + 6 enrichment,
  desktop/portrait/landscape overflow and CTA checks, keyboard focus, deep-link
  clearance, reduced motion and truthful-copy checks. Course, offline and ULTRA/
  zoom spot gates are green on the same frozen build.
- Frozen production build: Vite 8.2.1, 628 modules, 22 unique PWA entries
  (2119.38 KiB), index bundle `assets/index-DCwjovJc.js`; immutable manifest stayed
  identical across the iodine and spot gates. Lint, two npm audits, Python compile,
  bounded-screenshot audit, actionlint 1.7.12 and `git diff --check` are green.
- NEXT: one serial 29-gate run against this exact immutable build. Do not rebuild
  during it. Only then mark F33/F34, commit/push and verify all four CI shards,
  Appwrite deployment, live hash/counts, robots.txt and sitemap.xml.

## iter-38 release evidence (2026-08-12 ~16:50 CAT)
- Full 29-gate verification on frozen build assets/index-DCwjovJc.js:
  - 10 gates green earlier (gfx gas organic electro chroma flame distill solubility peroxide iodine_rate).
  - 19 remaining gates re-run serially after an operator port-8797 collision (not a product defect):
    19/19 green (/tmp/chemlab-iter38-rerun19.log); mock2 slowest at 169s.
  - dist manifest identical before/after every run (immutable build: PASS).
- F33 and F34 flipped true with gate evidence. Still false: F5 (AAA look), F22 (flips only after
  Actions run is green, Appwrite deploy succeeds, and live hash/counts/robots/sitemap verify).
- Committing combined iter-37 landing + iter-38 iodine-rate release next.

## iter-39+40+41 (2026-08-12) — CI pacing fix: sim-delta clamp + sim-paced gates
Problem: Actions run 31609023837 failed shards core/interaction/library. Two causes:
(1) sim clocks ticked raw frame delta, so multi-second SwiftShader frames skipped
sim time (`FAIL 80 +/- 1 s quench freezes timer: 87.7`); (2) CHEMLAB_TIMEOUT_MS
doubled as action+screenshot budget.
- iter-39: new src/lib/simClock.js (MAX_SIM_FRAME_SEC=0.1, clampSimDelta) applied in
  Chroma/Clock/Distill/Gas/Peroxide/Solubility/IodineRate/Titration scenes; 30 gates
  gained CHEMLAB_SHOT_TIMEOUT_MS + LOW-quality seeding; ci.yml probe env
  TIMEOUT 60000 / SHOT 15000 / QUALITY low. VERIFIED: lint, py_compile, snap audit,
  iodine model 10/10, iodine gate smoke PASS.
- iter-40: clamp means slow renderers slow the sim (correct product), so gates must
  pace on the displayed sim clock, never wall deadlines. graph/mock2/gas/peroxide
  rewritten with progress-aware waits + 20 s stall guards; ClockUI gained
  data-testid="clock-time" (only product change, additive). Full 29-gate run
  (/tmp/chemlab-iter40-full29.log): 28/29 — graph 80s, mock2 391s, peroxide 163s all
  fixed; gas FAIL.
- iter-41: gas FAIL verbatim: `FAIL constant volume reached` + Page.fill timeout on
  gas-purity-input; 230 readings ending 84.0. Cause: gate clicked Record ~every
  wall-s (~3 sim-s apart under SwiftShader); isConstantVolume needs last two
  readings >=20 sim-s apart, so the product CORRECTLY never declared constant.
  Fix (gate only): space Record clicks >=25 sim-s apart like a real learner.
  VERIFIED: gas retry GATE PASS (8 readings, constant at ~235 sim-s, own-volume
  purity 86.5% accepted) against the identical frozen dist
  (sha256sum -c /tmp/chemlab-iter40-build.sha256 → 25/25 OK, bundle index-DB4lvl8F.js).
- Local total: 29/29 gates green. Chemistry constants and assertions untouched.

## iter-42 (2026-08-12)
Root cause of all 7 CI shard failures (run 31627328808): CI runners ~2.5x slower than sandbox; sim-delta clamp slows sim proportionally, but failing gates still paced on wall clock. VERIFIED per-gate verbatim failures logged in PROJECT.md triage.
Fixes (gates + CI config only, zero product changes):
- run_gates.py: per-gate cap env-tunable CHEMLAB_GATE_TIMEOUT_S (default 900); ci.yml sets 1800.
- clock.py: record-button pacing on displayed clock-time testid, 600s cap, 20s stall guard.
- tap.py: hold loop 300s cap w/ reading-progress stall guard; drain marker polled up to 10s; waits for drain end before flow-stops assert.
- chroma.py: wait_complete 90->600s; pg2.set_default_timeout.
- flame.py: pg2.set_default_timeout (pg2 does NOT inherit default timeout).
- distill.py: wait_volume 90->600s w/ stall guard; temp-rise polls up to 60s; bumping loop 60->300s; pg2 timeout.
- solubility.py: 25s waits -> 300s.
- iodine_rate.py: sim-time waits -> 300s; removal-no-quench check polls until displayed clock ticks past baseline (30s cap).
Evidence: local rerun of all 11 affected gates vs frozen dist (index-DB4lvl8F.js): 11/11 PASS (/tmp/chemlab-iter42-fixed11.log; mock2 386s, gas 137s, graph 78s, peroxide 164s). Dist manifest 25/25 OK vs iter-40 sha256. VERIFIED.

## iter-43 (2026-08-12) — drain-window product fix + full CI sanity audit
- Actions run 31636085980 improved core to 7/7 but interaction failed only
  `tap`, verbatim: `FAIL tip drains briefly after release 0`. Root cause was
  product timing, not chemistry: `TitrationScene` measured the ~1 s tip-drain
  state with `clock.getElapsedTime()`, and one slow CI frame could skip that
  whole window. The drain now accumulates clamped simulation delta; the closed
  stopcock remains dry and no gate assertion changed.
- VERIFIED locally on rebuilt bundle `assets/index-Bc6WPutc.js`: exact tap
  regression PASS (`tip drains briefly after release 1`), then the complete
  interaction shard 7/7 PASS.
- The same old CI run's library shard later failed only when opening phone
  pages: desktop flame/distillation assertions were complete, then
  `[data-testid="flame-acid"]` and
  `[data-testid="distill-cooling-lower"]` never mounted within 60 s. Audit
  found those gates kept the heavy desktop WebGL page alive while mounting a
  second SwiftShader canvas. All eight remaining desktop→mobile gates now
  close the first page before opening the second, matching organic/electro's
  already-safe pattern; product assertions are byte-for-byte unchanged.
- Static sanity checks green: ESLint, Python compile, all gate ASTs,
  bounded-screenshot audit, `git diff --check`, actionlint, both npm audits
  (0 vulnerabilities), iodine-rate model invariants, and canonical shard
  coverage. The old assessment job approached the 75-minute outer cap, so
  the next workflow splits assessment and library into smaller jobs and gives
  `mock2` its own `mock-clock` runner: 7 total shards covering 29/29 gates
  exactly once in canonical order. The old run proved mock2's clock half
  correct but hit its 1800 s per-gate cap before enthalpy (`gate mock2
  exceeded 1800s hard timeout`); isolation removes cross-gate resource
  contention and allows a dedicated budget without holding every gate open.
- VERIFIED multi-page audit on frozen bundle `assets/index-Bc6WPutc.js`: all
  eight changed gates PASS (chroma, flame, distill, gas, grav, guided, qual,
  read), and its 25-file manifest remained byte-identical.
- Final clean build after the reset/unmount hardening:
  `assets/index-YfwhpEog.js`, Vite 8.2.1, 629 modules, 22 PWA entries,
  2119.53 KiB. Exact final tap gate PASS: drain appears after real flow,
  closes dry, flow stops, reset returns 0.00 and does not manufacture a drain.
  The final 25-file build manifest remained byte-identical across the gate.
- Ready to commit/push. F22 remains false until the fresh 7-shard workflow,
  Appwrite deploy and live bundle/count/robots/sitemap/disclaimer checks pass.

## iter-44 (2026-08-12) — resilient first paint + explicit soft 404
- Added a zero-JavaScript HTML first paint using only ChemLab brand tokens:
  accessible live status, flask mark, progress treatment and truthful copy
  ("About 1 MB compressed"). CI independently gzips every dist file and fails
  above 1.1 MB; current rebuilt dist is 979800 bytes.
- Added a deliberate unknown-route surface with `noindex, nofollow`, explicit
  page title, canonical-root return action and independent-Cambridge
  disclaimer. It stays inside 390x844 and uses a 48 px primary target.
- Registered the new `shell` gate (canonical total 30): JavaScript-disabled
  phone first paint, static-host SPA fallback, title/meta, desktop + phone fit,
  disclaimer/return behavior. VERIFIED 1/1 PASS on
  `assets/index-DmeZA8-k.js`; screenshots inspected from all three states.
- F35 added and passing with this evidence. This work remains uncommitted until
  iter-43 CI/deploy/live verification finishes, so a new push cannot cancel it.
- Verification-command failure (no product defect): the first immutable-build
  retry quoted `dist/index.html: FAILED open or read` because the generated
  manifest incorrectly retained `dist/` prefixes while being checked from
  inside that directory. Regenerated relative to `dist/` and reran once.
- Verification-command failure (no product defect): attempted an undocumented
  `tests/run_gates.py --validate-shards` CLI; runner correctly rejected it as
  an unknown gate. The shard validator is importable rather than a CLI flag;
  reran through its actual API.
- Final iter-44 pre-commit evidence is green on one frozen build: ESLint,
  Python compilation, actionlint, `git diff --check`, 30/30 unique canonical
  shard coverage, 979800-byte compressed dist, immutable manifest, shell 1/1
  twice and serial landing/offline/shell 3/3. Bundle remains
  `assets/index-DmeZA8-k.js`.
- Iter-43 release gate resolved independently before this release: GitHub
  Actions run 31641582393 completed success at 2026-08-12T21:46:45Z (build,
  all seven probe shards and deploy green). Hard live checks then matched
  `assets/index-YfwhpEog.js`, the 14-practical/19-unit landing claim, robots
  sitemap declaration, canonical sitemap URL and runtime independent-product
  disclaimer. Iter-44 is therefore cleared to commit and push.
- Release-command failure (no product defect): the frozen-build manifest had
  expired from temporary storage before commit, so `sha256sum` could not open
  it. Regenerated the manifest from the unchanged build, reran the focused
  shell/landing/offline gates once, and required that new sentinel to pass.
- Focused-gate rerun failed before opening the product (no product defect):
  Playwright reported `Executable doesn't exist at .../chromium_headless_shell-1234`
  because this restarted environment did not inherit the existing Chromium
  cache location. Retried once with `PLAYWRIGHT_BROWSERS_PATH=/root/.cache/ms-playwright`.
- Fresh GitHub Actions run 31670636955 completed success: build, all seven
  unique probe shards and Appwrite deploy green. Independent live checks
  matched `assets/index-DmeZA8-k.js`, `14 interactive Cambridge`, the canonical
  robots sitemap declaration, root sitemap URL and runtime independent-product
  disclaimer. Iter-44 is fully released; later local iterations may now push
  without cancelling it.

## iter-45 (2026-08-13) — portable learner progress
- First dedicated progress-gate run failed: `FAIL download carries course
  milestones`, then `KeyError: 'titration-s22'`. Root cause was the probe's
  `add_init_script` seed being overwritten by the service worker's navigation
  lifecycle before store initialisation; this was test setup, not product
  behaviour. Retry seeds localStorage on a loaded page and reloads once before
  asserting the exported state.
- The one allowed progress-gate retry reached the product but still failed two
  test expectations: mock scores correctly auto-completed their corresponding
  course milestones, so the backup contained four valid milestones rather
  than the probe's expected exact two, and reload showed five rather than
  exact three after import. Product merge/persistence assertions themselves
  passed. Per the two-iteration no-diff guard, stop retrying this gate; amend
  the next verification run to assert required milestone subsets and
  non-decreasing counts, not an invalid exact count.

## iter-46 (2026-08-13) — hands-on setup + reference-led realism
- First setup-gate run progressed through all five ordered placements and
  proved the pre-assembly chemistry lock, then timed out reading
  `[data-testid="setup-step-flask"]` after the final placement. That element
  correctly unmounts when the ready confirmation replaces the setup panel;
  this is a probe lifecycle mistake, not a product failure. Retry asserts the
  ready state after the final click and step attributes only for intermediate
  placements.
- The allowed setup-gate retry proved the full valid assembly, unlocked
  dispensing and captured the assembled desktop view, then exposed a real UX
  omission: once ready, the setup panel (and its Reset action) unmounted, so
  there was no way to rebuild without toggling the mode twice. Added a
  persistent 44 px `Rebuild` action to the ready confirmation. No third retry
  is claimed; the next frozen-build regression will verify this product fix.
- Next rebuilt bundle `assets/index-BXfeyyry.js` passed the serial affected
  regression 9/9: progress, setup, titrate, tap, meniscus, meniscus_mobile,
  offline, landing and shell. Setup specifically passed default compatibility,
  ordered five-part placement, chemistry lock/unlock, 44 px rebuild/reset,
  desktop/390x844 fit; the corrected closed-stopcock drain regression also
  remained green. A later DOM drag surface and reduced-motion snap were added,
  so final frozen-build verification is still required before F36/F37 pass.
- Reference log now covers ISO 385, RSC procedure/video notes and manufacturer
  dimensions for a 50 mL burette, retort stand/clamp and 250 mL flask, plus a
  ranked interaction rollout for all 14 practicals. The shared flask now uses
  the documented 85×145 mm envelope with reinforced rim/markings; the retort
  stand has a weightier base, boss knob and sleeved articulated jaws. The
  burette now has half-millilitre whole-bench marks (the meniscus view retains
  true 0.1 mL subdivisions) and a strengthened top bead. A
  front/side/three-quarter/portrait/landscape review led to lowering the jet
  close to the flask neck, reducing the nominal 25 cm³ fill and moving the rod
  rearward to remove implausible gaps/intersections. These are source-led
  visual/procedural improvements, not certified CAD replicas.
- Verification-run failure (no product verdict): a final affected-suite launch
  collided with the just-finished prior gate server and every gate quoted
  `OSError: [Errno 98] Address already in use` before opening ChemLab. The
  runner proceeded through all names, so this is one environmental launch
  failure rather than nine product attempts. Wait for the port to release and
  permit one clean retry against a frozen build; never count this run.
- Shared placement control was extracted and its pointer-critical state moved
  to synchronous refs so rapid real pointer sequences cannot read a stale
  React closure. The rebuilt titration setup gate then passed 22 checks,
  including rejected off-target and accepted aligned DOM drag, all ordered
  fallbacks, valid-assembly unlock, Rebuild and 390x844 fit.
- The 12-gate frozen release suite finished 10/12 green and the dist manifest
  stayed byte-identical. Progress, titration, meniscus desktop/mobile, course,
  all three mocks, offline, landing and shell passed. Setup and tap failed on
  brittle screen-coordinate pointer assertions after the source-led camera/
  apparatus repositioning: setup's DOM drag had already passed separately on
  the same source, while tap's hard-coded `(572,380)` no longer hit the moved
  stopcock. This is not release evidence: replace hard-coded 3D coordinates
  with product-visible DOM affordances/locators, exactly the usability issue
  raised by the external review, then run a new frozen build.

## Iteration 48 — 2026-08-13
- Fixed iter47 failures: TitrationUI bottom control container was full-width pointer-events-auto and swallowed the meniscus trainer Check click → container now pointer-events-none, interactive children auto. (VERIFIED: meniscus gate PASS)
- Gate infra fixes (no check weakening): solubility/peroxide/iodine_rate/gfx replaced reload(networkidle) with goto launcher + wait for experiment-library testid (routes made reload land on practical URLs; SW keeps networkidle from settling); snap() Path/str concat fixed.
- Five-gate rerun: 5/5 PASS (.harness-evidence/iter48-five.log).
- Rebuilt dist (main-CR6-CUdt.js), froze manifest (.harness-evidence/iter48-dist.sha256).
- FULL 34/34 GATE SUITE GREEN on frozen build (.harness-evidence/iter48-full.log); manifest verified unchanged post-suite; screenshots reviewed (landing, mocks, setup desktop/mobile, WebGL fallback, progress card, mock marking).
- Flipped F36 (portable progress) and F37 (hands-on setup/realism) with evidence. F5 (AAA look) and F22 (CI/deploy/live) remain false — F22 flips only after push + green Actions + live verification.

## iter-49 (2026-08-13)
- CI run 31693978708 (1c49792): 6/7 shards green; interaction shard FAILED on
  pour "timer advancing". VERIFIED from job logs: both evidence screenshots
  timed out at 15 s (starved SwiftShader runner), then the single fixed-1.0 s
  body-text comparison saw no repaint. Same build passed pour locally (34/34).
- Fix (no check weakening): pour.py now polls [data-testid="clock-time"] for
  an increase over a 20 s window instead of one fixed-sleep body snapshot.
  Same product assertion; stall-tolerant probe. VERIFIED locally: 4/4 PASS
  against frozen iter48 dist; dist manifest re-verified unchanged (MANIFEST-OK).
- Commit 5b6db52 pushed; new CI run 31695756758 pending. F22 stays false until
  a fully green Actions run + Appwrite deploy + independent live verification.

## iter-50 (2026-08-13)
- CI run 31695792043 (2567bda): pour fix VERIFIED effective (interaction shard
  green). New flake: core shard webgl gate — Locator.wait_for timeout on
  [data-testid="webgl-fallback"]. Root cause VERIFIED from logs + source: probe
  dispatched webglcontextlost as soon as <canvas> existed, but the app attaches
  its listener in R3F onCreated (after WebGL context init), which lags canvas
  insertion on starved SwiftShader runners — event fired before any listener.
  Product correct (real context loss requires an existing context); passed on
  prior run + locally on identical build.
- Fix (no check weakening): webgl.py re-dispatches contextlost every 5 s until
  the fallback mounts (cap 3× gate timeout). Same assertion. VERIFIED locally:
  4/4 PASS, GATE PASS against frozen iter48 dist; manifest MANIFEST-OK.

## iter-51 (2026-08-13) — CI green on gates; deploy smoke-check curl bug; F22 flipped
- CI run 31698222725 (dc552e4): build + ALL 7 gate shards SUCCESS — pour (iter-49) and webgl (iter-50) flake fixes VERIFIED effective on GitHub runners. [VERIFIED: jobs API]
- deploy job: Appwrite push SUCCEEDED (attempt=1 live=local=main-CR6-CUdt.js) but job marked failure: post-deploy smoke grep on /practical/titration used curl without -L; Appwrite 301-redirects extensionless routes to trailing-slash, so grep saw an empty redirect body. Product + deploy fine; check bug only. [VERIFIED: job logs + curl -I shows 301 -> /practical/titration/ -> 200 with correct title]
- Fix: ci.yml Verify-live step now uses curl --location for the route check (comment explains why). No assertion weakened. actionlint OK.
- Independent live verification: live main-CR6-CUdt.js sha256 == frozen iter48 manifest (52fc3417…44be3); live root byte-identical to dist/index.html; no 3D preload on root; /guide, /mocks, /practical/titration, /practical/iodine-rate correct after redirect; sitemap 17 URLs; robots OK. Disclaimer + soft-404 noindex are client-rendered — present in live bundle, DOM-asserted by the 34/34 gates. [VERIFIED: command output]
- F22 flipped true with evidence. features.json now 36/37; only F5 (AAA scene look) remains false.
- PRODUCTION IS NOW ITER-48 (previous live baseline was 2964486/iter-44).

## iter-52 (2026-08-13) — drawn apparatus icon set replaces unicode text glyphs
- Review item "text-glyph library icons" closed. New src/components/PracticalIcon.jsx: 17 hand-drawn
  inline-SVG line icons (14 practicals + 3 landing outcome icons), viewBox 24, stroke 1.5, sized in em
  so the existing font-size cascade (19px card, 30px featured, 120px watermark, mobile overrides) keeps
  working untouched. ExperimentMenu.jsx no longer carries the `icon:` glyph field.
- Three design passes, each verified by my own screenshot review at real render size — not assumed:
  - v1 (24px, 1.35 stroke, dense detail): FAILED review. organic read as a magnifying glass, electro as
    a padlock, gas syringe as a video camera, solubility as a calendar; titration/qual unresolvable.
  - v2 (simpler, open-top vessels, 1.5 stroke, 1.5em): most icons read as glassware, but enthalpy vs qual
    were near-identical, gas read as a battery, electro still padlock-like, chroma like a document.
  - v3 (final): qual -> two tubes in a rack; gas -> graduated collecting tube with rising-volume arrow;
    electro -> open cell, electrodes labelled +, no closed loop over the top; chroma -> narrow strip
    standing in solvent; solubility -> spouted beaker + thermometer; titration -> burette with an explicit
    stopcock circle. Set is now internally distinguishable. [VERIFIED: screenshots reviewed at 1440x1000
    desktop grid, single-card crops, featured section, 390x844 phone]
- DESIGN LESSON: at 25-30px, closed rounded rectangles read as UI chrome (padlock/calendar/battery);
  open-top silhouettes read as glassware. Fewer, bolder strokes beat accurate detail.
- Probe-harness fix: /work/temp/icon_shot.py now polls for port 8797 instead of sleeping 1.5s (a killed
  previous run had left the port unavailable and the screenshot pass died on ERR_CONNECTION_REFUSED).
  Same lesson as the iter-49/50 CI flakes.
- Build OK (BUILD_EXIT=0), bundle assets/main-dQOeZbCg.js. dist frozen; manifest .harness-evidence/
  iter52-dist.sha256 (40 files), hash 3c12cbf72aeae0e47eebdfa04a5f19a4c74b7754c16be9e3b7a72cf5e74105f8.
- Full 34-gate suite running on the frozen build; release gated on 34/34 + manifest unchanged.

## iter-55 — classroom tier ships (teacher console, learner join, Appwrite backend)

Appwrite unblocked without waiting: the owner supplied console credentials, so the
scoped data key and the two web platforms were minted through the console API
(`/work/temp/appwrite_key.py`, kept out of the repo — it reads credentials from the
locked secrets file). The existing deploy key was left untouched so a bad new key
could not break deploys.

- `tools/provision_appwrite.py` (committed): idempotent schema provisioning. Database
  `chemlab`; collections `classes`, `assignments`, `submissions`; unique index on
  `code`; class/assignment indexes. VERIFIED: first run created everything, second run
  reported 24 "exists" and created nothing.
- Live REST round trip VERIFIED before any UI depended on it: create class -> find by
  code (index used) -> duplicate code rejected by the unique index -> publish
  assignment -> submit -> list -> 99 KB payload accepted; all 4 probe documents deleted.
- `src/lib/appwriteDriver.js`: same seven operations as the local driver, same row
  shapes. Written against REST rather than the Appwrite SDK (~40 kB) because of the
  1 MB first-load budget. Submissions are written with document-level read for the
  owning teacher only.
- `src/components/TeacherConsole.jsx`, `src/components/ClassJoin.jsx`, `/teach` and
  `/join` routes, sitemap now 19 URLs. Both panels are lazy chunks
  (TeacherConsole 12.9 kB, ClassJoin 5.5 kB, appwriteDriver 4.4 kB) so learners never
  download teacher code.
- `tests/gates/teach.py` (36th gate, first in the `core` shard): the whole loop through
  the real UI with the offline driver forced on — create class, read the code off the
  card, build and publish, join as a learner, hand in, see the row, export CSV and
  assert the documented header. 26 checks, all PASS.

Three problems the gates could not see, found by looking at the screenshots:
1. `Practical: titration` — a raw slug shown to a teacher. `labelForItem` now returns
   human titles and a separate `kindLabelForItem` drives a quiet badge.
2. A 34 rem column stranded on a 1280 px screen looked unfinished. Desktop is now a
   two-column grid (class management left, assignment work right).
3. A learner who had done the practical showed as `0/1` done, because practicals
   counted for nothing. A practical now counts once any of its guide milestones is
   ticked, and the classroom gate asserts the new rule (the old assertions were
   updated deliberately, with the reason in a comment — not weakened).

Process failures worth recording:
- I started `npm run build` while a frozen-dist suite was still running, which
  invalidated 30 gates of evidence. Re-run from a clean freeze. Rule stands: never
  build during a frozen run.
- `pkill -f run_gates.py` matched the killing shell's own command line and killed it.
  Select PIDs explicitly (`pgrep`, then `kill`) instead.
- A leftover 8797 listener from the killed suite made the next gate die with
  `Address already in use`. Always clear the port before a run.
- CI failed twice on things `npm run build` does not check: an ESLint
  `react-refresh/only-export-components` error and the gate-hygiene guard, whose
  premise ("every gate screenshots") the browserless classroom gate broke. The guard
  is now `tools/check_gate_hygiene.py`, exempting browserless gates by inspecting the
  file rather than by allowlist, and `tools/prepush.sh` runs exactly what CI runs.

`features.json`: 42 features, 41 passing. F39-F42 flipped true with evidence. Only F5
(AAA scene look) remains false.

## iter-55 postmortem: CI shipped /teach with no backend configured

Live verification caught the classroom tier running in offline fallback on
chemlab.tapiwa.me: the live ClassJoin chunk had `void 0` where the Appwrite
project id belongs. Root cause chain:
1. `.gitignore` has `.env.*`, so `git add -A` silently skipped `.env.production`.
2. I wrote "committed" in progress.md and the summary without checking
   `git ls-files` — a VERIFIED-labelled claim that was actually ASSUMED.
3. Local builds looked right because the file existed locally; only a
   byte-level diff of the live bundle against the frozen dist exposed it.

Fix: explicit `!.env.production` negation with a comment stating the public-
values-only rule. Lesson recorded: after adding any new file, verify it is in
the tree with `git ls-files <path>` — `git add -A` + ignore rules fail silently.
Live-bundle diffing (normalise chunk hashes, then compare) is now a standing
verification step; it found a real production defect the gates could not see,
because gates run against the local dist.

## Harness switch (owner instruction, 2026-08-13 23:50)

Owner: "can you use this as your harness forget everything else —
github.com/ukanwat/aaabench". Repo cloned and read (HARNESS-RULES.md, PROMPT.md,
README). It is an Unreal open-world benchmark, but its operating method transfers
whole: the relentless build → test → LOOK → fix-the-rule loop, the stranger's
three-second tells, the sacred append-only progress log whose known-problems list
only shrinks when something is actually fixed, and "never stop and wait — nobody
is coming".

Adopted as: HARNESS.md (method) + DEMAND.md (the standard and definition of
failure) in the repo root. Execution constraints that are the owner's own standing
rules (single agent/no subagents, credentials outside the repo, halt after 2
no-diff iterations, escalate only for destructive/spend/credentials/ambiguity)
are kept — the switch replaces the method docs, not his rules. One open question
flagged to him: aaabench itself prescribes fresh-eyes subagent reviewers, which
his standing setup forbids; keeping single-agent until he says otherwise.

## Known problems (append-only ledger; shrink only by fixing)

- OPEN F5: lab scene does not survive a stranger's three-second look (AAA bar).
  Next: tell-hunt with fresh screenshots — wide, close-up, phone-size, all quality
  tiers.
- OPEN: analytics decision (owner's call; never silently enable).
- OPEN: pricing/licensing for teacher tier; demand testing; NGO outreach; press.
- OPEN (accepted tradeoff): classes/assignments collections are any-readable so
  accountless learners can resolve codes → enumerable. Fix when it matters: an
  Appwrite Function mediating code lookup.
- FIXED 2026-08-13: .env.production missing from tree (.gitignore .env.*), CI
  shipped /teach with no backend. Live re-verified after 31743744870: live main
  bundle byte-identical to frozen dist, ClassJoin chunk carries the project id.

## iter-56 — first pass under the AAABench loop (F5 tell-hunt)

Method: capture wide/orbit/close-up/phone screenshots at HIGH quality, read them
as a stranger. Tells found and fixed at rule level (evidence:
/work/temp/tellhunt/ d* = before, e* = after):
1. Off-axis void — orbiting showed page background + floating slabs. Fix: scene
   background = fog colour, room enclosed (side/front walls + ceiling),
   maxDistance 4.5→3.4 so the camera stays inside the envelope. (LabViewport,
   LabRoom)
2. Furniture floating — bench + back counter had no floor contact shadow. Fix:
   scaled BlobShadows on the floor. (LabRoom)
3. Shelf uniformity + bracket-through-bottle illusion — even spacing, dead
   forward bottles, dark bracket directly under the navy end bottle. Fix:
   deterministic SHELF_JITTER (lumpy dx/dz/rotation), brackets moved between
   slots and lightened. (props.jsx)
4. Faceted cone flame — read as a diagram. Fix: LatheGeometry teardrop profile
   (bulge + rounded tip) with vertical alphaMap fade, both shells. (FlameScene)
5. Distillation flask hovering over flat hotplate. Fix: cork support ring; torus
   top overlaps sphere bottom so they visibly nest. (DistillScene)
Verified in after-shots: VERIFIED (images read side by side).
Still OPEN (known problems): mobile portrait dead band between viewport and
controls (R5, next); F5 stays false until a full-suite green + live check.
Harness artifact noted: plain http.server has no SPA fallback — wrong local
practical URL returns a raw 404 page, not the branded soft-404 (live is fine).

## iter-57 — 2026-08-14 — mobile dead-band fix + overlay lanes + test mode v1
- FIXED: mobile portrait dead band. gfx-root absolute inset-0; MobileViewExtend applies camera.setViewOffset so the 3D scene fills the space behind the bottom panel (frac 0.46 compact / 0.52 full, <768px only).
- FIXED: overlay collisions on phones. ZoomButtons gained compact lane above the panel; GuideCoach chip repositioned + open panel scrolls (max-h 38vh mobile); titration first-run card de-absolutized into the bottom stack.
- NEW: Test mode v1 (owner instruction 2026-08-14 08:28 — "allow students to get things wrong, mark at the end"). src/lib/testMode.js with per-step examiner corrections for all 14 practicals; TestModeHUD chip (TEST / Hand in / Exit) + marked report overlay with score, per-step corrections, localStorage chemlab-test-results-v1. GuideCoach hides in test mode.
- NEW gate tests/gates/testmode.py (37 gates total): desktop titration no-work 0/6 -> real work >=3/6 via burette recipe + read-check 23.85; persistence; exit restores guide; mobile 390x844 tap flow. PASS 31s.
- VERIFIED on this dist (main-BV0dstNA.js): shell webgl titrate tap guided (suite 3) + gfx gas flame meniscus_mobile (suite 4) + testmode; prepush OK (lint, models, hygiene, classroom, build). Compressed dist 1,051,841 B < 1,100,000 budget. Manifest .harness-evidence/iter57-dist.sha256.
- Suite note: sandbox restarted mid-suite-3 (~06:50 UTC) and killed the runner silently; 5 PASSes before the kill remain valid for the frozen dist; remaining 4 gates relaunched as suite 4. Lesson: detect via PID-space reset + no run_gates in /proc/*/cmdline + port 8797 free.
- OPEN (ledger): test mode v1 does not hide instant per-practical "Check" buttons mid-test — a student can self-verify before hand-in. Fix in a later iter by gating Check buttons on testMode.
- OPEN (F5): bench texture pass still pending.

## iter-58 — test mode: no answer oracle (2026-08-14)
Rule: in testMode there are no instant correctness verdicts, no answer reveals, no coaching aids. Verdicts still computed+stored so hand-in marking is unchanged.
- New src/components/CheckResult.jsx shared verdict display; practice = full verdict (data-ok 1/0, data-score), test = neutral "Recorded — this will be marked when you hand in." (data-ok="rec"). Swapped into 11 practical UIs.
- store.js: titration.readErrors counter; titrationReadCheckSubmit test-mode branch accepts any quantized reading, carries the student's mistake into the titre, physical burette stays truthful.
- TitrationUI: test mode hides read feedback/reveal, first-run coach, meniscus practice (desktop+mobile).
- testMode.js markTestAttempt returns notes[]; TestModeHUD renders EXAMINER'S NOTES (burette misread note).
- Gate tests/gates/testmode.py extended: +6 assertions (oracle absence, silent wrong-reading acceptance, examiner's note, practice restore). PASS 30s.
- eslint clean; prepush OK (PRE-PUSH OK); dist frozen .harness-evidence/iter58-dist.sha256 (46 files, main-Bvl1ox1J.js); compressed ~1,051,990 B < 1,100,000 budget. Full 37-gate suite: 37/37 PASS, 0 FAIL (serial, ~52 min, log iter58-fullsuite.log).
- Known leftovers (ledger): "Check …" button labels unchanged in test mode; MockPaper still openable in test mode (possible indirect oracle).

## iter-59 — test mode: no oracle *labels*, no MockPaper reachability (2026-08-14)
Rule: in testMode nothing on screen may name or imply instant verification, and no worked-answer material is reachable. Companion to iter-58's no-verdict rule.
- CheckResult.jsx exports `CheckVerb({ practice })`: renders the practice verb normally, "Record answer" in test mode. Swapped into all 11 submit buttons (Chroma/Electro/Flame/Qual "Check identification", Organic/Peroxide "Check conclusion", Distill "Check technique", Gas/Grav/Solubility "Check", IodineRate "Mark practical evidence").
- MockPaper (worked marking = indirect oracle) gated on `!testMode` at all 4 hosts: TitrationUI mock-open + mock-open-mobile, ClockUI mock-open-clock, EnthalpyUI mock-open-enthalpy (Clock/Enthalpy gained testMode selectors).
- Gate tests/gates/testmode.py extended: flame verb flips Check identification → Record answer → restored; page body free of Check-verbs in test mode; enthalpy completed run offers mock in practice, `[data-testid^="mock-open"]` count 0 in test mode, restored on exit. Solo PASS (~60s), evidence testmode-enthalpy-no-mock.png.
- eslint clean; prepush OK (PRE-PUSH OK, iter59-prepush.log); dist frozen .harness-evidence/iter59-dist.sha256 (46 files, main-CB0LEsXz.js); compressed 1,052,349 B < 1,100,000 budget. Full 37-gate suite: 37/37 green on frozen dist (14 gates run 1 + 23 gates run 2 after a sandbox restart killed run 1 mid-suite at `pour`; dist sha256-verified unchanged between runs, 0 FAIL total).
- NEW (ledger, from iter-59 screenshot audit): enthalpy LIVE CALCULATIONS panel still shows fully worked ΔT/q/n/ΔH formulae in test mode — indirect coaching aid; decide whether to blank values or hide panel in a later iter (same question for any other always-on derived readouts).

## iter-60 — test mode: no derived-answer readouts (2026-08-14)
Rule: in testMode no on-screen readout may display values derived *from the student's results* (the answer the exam asks them to compute). Raw observations stay visible; derived products (ΔT/q/ΔH, 1000/t) and calc walkthroughs do not. Closes iter-59's ledger item.
- EnthalpyUI: "Live Calculations" panel (worked ΔT/q/n/ΔH) wrapped in `!testMode`; "Show Calculations" button likewise gated.
- ClockUI: results-table 1000/t cell renders "—" in test mode (raw time stays); "Show Calculations" gated on `!testMode`.
- TitrationUI: adopted the orphaned CalcSheet properly — practice-only "Show Calculations" button + `!testMode`-gated CalcSheet render; App.jsx dead showTitrationCalc state/render/import deleted.
- Not touched by design: Chroma reference Rf table (data-booklet-style reference values, not derived from student results).
- Gate tests/gates/testmode.py 232→286 lines: enthalpy Live-Calculations present/absent/restored (lower-cased matching — header is CSS-uppercased so innerText reflects text-transform); new clock section runs a real 0.100 M practical (~8 real s at CLOCK_TIME_SCALE=5, paced on clock-time testid with 20 s stall guard), asserts practice row ends in numeric 1000/t, test-mode row ends "—", Show Calculations hidden, both restored on exit; new shot testmode-clock-no-rate.png.
- Gate-dev note: run 1 FAILed on case-sensitive "Live Calculations" match (test-harness string bug, fixed in gate); run 2 killed by sandbox restart mid-log; run 3 clean PASS 103s, all 39 checks, 5 evidence shots reviewed (enthalpy test-mode panel: raw inputs only; clock test-mode row `0.100 | 40.0 | —`).
- eslint clean; prepush OK (PRE-PUSH OK); dist frozen .harness-evidence/iter60-dist.sha256 (46 files, main-CcCXc4xR.js); compressed 1,052,383 B < 1,100,000 budget. Full 37-gate suite on frozen dist: 37/37 green, 0 FAIL (serial ~45 min, log iter60-full.log); dist sha256-verified unchanged after suite.

## iter-61 — bench/room surface texture pass (2026-08-14)
Rule: no large surface may be a single flat colour (bench was flat #31363c, floor #c9d2da, walls flat — AAABench tell #4).
- NEW src/components/scene/surfaces.js: seeded mulberry32 PRNG + procedural CanvasTexture makers — makeEpoxyTexture (mottle/speckle/scratches/ghost rings), makeEpoxyRoughness (linear-space sheen map), makeVinylFloorTexture (terrazzo flecks + traffic wear), makePlasterTexture (blotch + roller streaks). ClampToEdge single-cover (no tiling), anisotropy 8, deterministic. Optional statKey records {w,h,mean,std} sampled luminance to window.__labSurfaceStats for gate assertions.
- LabRoom.jsx: bench epoxy seed 7 + roughnessMap seed 8 (roughness=1); floor vinyl seed 21; back wall plaster seed 40 (#e3e9f0), sides 41/42 (#dde4ec), front 43 (#e0e6ee). props.jsx BackCounter top epoxy seed 91 (#2b2e33, 1024x256).
- Tuning: first pass invisible (dark base + glancing-angle mip blur) — amplitudes needed ~3x what looked right in the canvas (mottle 0.1→0.42, speckle 0.16→0.45); roughness map added for sheen variation. LOOK verdict: bench reads as worn epoxy; walls calm under fog (intended).
- Gate tests/gates/gfx.py 213→232 lines: asserts __labSurfaceStats std thresholds bench ≥5 / floor ≥4 / backWall ≥2 / counter ≥4, bench mean in (0,110). Shipped values: bench std 11.93 mean 59.97, floor 9.26, backWall 5.13, counter 9.63. Screenshot high-pass pixel metrics proved too weak for dark glancing surfaces (0.063 vs 0.105) — source-level stats hook instead.
- eslint clean; prepush OK (PRE-PUSH OK); dist frozen .harness-evidence/iter61-dist.sha256 (46 files, main-BtfuOALL.js); compressed 1,053,739 B < 1,100,000 budget.
- Full 37-gate suite on frozen dist: 37/37 green total. Leg 1: 19 PASS (classroom→cooling) before a sandbox restart killed the run; dist sha256-verified unchanged. Leg 2: 16/18 (read + mock FAILed on cold-start Playwright 30s timeouts — sandbox has nproc=1). Solo re-run same dist: read PASS 82s, mock PASS 61s → timing flakes, not regressions. Dist sha256-verified intact after all runs. Evidence shots LOOK-reviewed (gfx-ultra, flame, distill, landing).
- Env note: this sandbox has 1 CPU; long gates can flake on 30s selector timeouts under cold start. Rerun flaky gates solo before treating as regressions.

## iter-62 — asserted state must be visible in the scene: grav Bunsen flame (2026-08-14)
Rule: when the UI asserts a physical state ("Heating strongly over the Bunsen…"), the 3D scene must visibly show it — a stranger reading the caption and seeing a cold burner calls the sim fake in 3 s (AAABench). Instance fixed: grav; gas "Reacting…" bubble stream is the next ledger candidate.
- NEW src/components/scene/flameShell.js: shared flameGeometry(rBase,rBulge,h) lathe teardrop + flameAlphaMap() + BUNSEN_BLUE_OUTER/INNER, extracted from FlameScene's iter-56 flame. Companion rule: no bare <coneGeometry> flames anywhere — teardrop lathe + alpha map only.
- FlameScene.jsx refactored to import from flameShell (behaviour identical; flame gate solo PASS 68s pre-suite).
- GravScene.jsx: Bunsen gets outer flameGeometry(0.008,0.0165,0.06) rooted y=0.07 (tip licks crucible at 0.127) + inner core (0.0065,0.0095,0.032), opacity .85/.8, alphaMap, depthWrite false, triple-sine flicker; flame pointLight intensity 0.5+sin(11t)*0.11+sin(23t)*0.05 dist 0.38 (first cut 0.9/0.5 washed the bench nightclub-blue — tuned by LOOK); crucible emissive ramps to 0.9 heating / 0.2 cooling with warm #ff7a3a pointLight tied to emissive.
- Measured (LOOK probe, idle vs heating): burner-box (430,200,720,600 @1280x720) mean diff 25.2, full-canvas 12.5, idle noise ~0.
- Gate tests/gates/grav.py 205 lines: captures idle screenshot pre-heat, then at cycle 0 does fast DOM reads FIRST (phase attr, weigh disabled) before the slow SwiftShader screenshot — screenshot-first ordering blew past the 2.5 s HEAT_MS window and failed 2 checks (gate-timing lesson: DOM reads before slow captures inside timed sim windows). Asserts burner-box mean diff > 6 (measured 20.2 passing run). Solo PASS 94s.
- eslint clean; prepush OK (PRE-PUSH OK); dist frozen .harness-evidence/iter62-dist.sha256 (46 files, main-BTflC3sF.js); compressed 1,053,829 B < 1,100,000 budget.
- Full 37-gate suite on frozen dist: 37/37 green, 0 FAIL. Leg 1: 26 PASS (classroom→grav) before a sandbox restart killed the run; leg 2: remaining 11/11 PASS (gfx→testmode). Dist sha256-verified unchanged across legs and after a post-suite prepush rebuild (build reproducible).

## opt-A — asset weight: landing PNGs → WebP, og.png quantized (2026-08-14)
Track pivot: user directive 2026-08-14 17:24 — strictly optimisation research + implementation. Phase A = shipped-byte weight; measured dist gzip 1,053,829 B → 786,539 B (−267,290 B, −25.4%) against the 1,100,000 budget.
- ExperimentMenu.jsx: the two landing <img> srcs → /media/lab-kinetics.webp + /media/lab-mobile.webp (width/height attrs kept; landing gate asserts naturalWidth 1280×720 — WebP preserves intrinsic dims).
- NEW public/media/lab-kinetics.webp 39,216 B + lab-mobile.webp 17,808 B (PIL WEBP q=82 method=6); the two PNGs (≈180 KB + ≈80 KB) git rm'd. Landing desktop+mobile LOOK-reviewed vs before: pixel-identical layout, crisp.
- public/og.png re-emitted quantized (256-colour MEDIANCUT + FLOYDSTEINBERG dither, optimize) → 68,961 B, still 1200×630 (gate checks size/dims only; visually crisp on LOOK). tools/generate_social_assets.py updated: CAPTURE reads the webp, og output quantized — regeneration stays consistent.
- vite.config.js workbox: globPatterns += webp; globIgnores og.png (social crawlers fetch it server-side; precaching it wastes 69 KB of every client's cache). sw.js precache 42 entries, og.png confirmed absent.
- eslint clean; prepush OK (PRE-PUSH OK); dist gzip 786,539 B < 1,100,000 budget; dist sha256-verified byte-identical across gate runs AND after post-suite prepush rebuild (46-file manifest).
- Full 37-gate suite on frozen dist: 37/37 green, 0 FAIL. Leg 1: 34 PASS before a sandbox restart killed it mid-peroxide; leg 2: iodine_rate PASS 117s + testmode PASS 119s; peroxide FAILed twice at 22s cold-start ("first automatic 20 s reading") then full PASS 200s solo (30/30 asserts) — flake, not regression: same assert passed on this exact dist in leg 1.
- Flake root cause READ (not yet fixed, candidate next iter): PeroxideUI.jsx line 127 displays Math.round(timeSec) → shows "20 s" at 19.5, but the 20 s reading records in the store tick at ≥ 20.0; gate's wait_for_function fires on the displayed "20" then asserts reading-count 2/… → 0.5-sim-sec race, exposed on cold 1-CPU starts. Correct fix is display/recording consistency (e.g. Math.floor in UI), never loosening the gate.
- Phase B research (not started): LabViewport chunk 319,398 gz (three+drei+troika+all scenes; troika pulled by drei Text, 27 refs; RGBE/EXRLoader via drei Environment). manualChunks deliberately keeps three lazy — splitting hoisted bindings put 304 kB gz on landing. Fonts inter-var 48K / jbmono 31K / chemlab-mono 30K all precached; main 64,249 gz; vendor-react 59,879 gz.

## opt-B: label font subset regenerated (tofu fix) + gainmap-js stubbed out (-27.6 KB gz)
- Bundle optimisation phase B, on top of opt-A (f124880).
- Change 1: public/fonts/chemlab-mono.woff regenerated by NEW tools/subset_label_font.py.
  Old 124-char subset (30,552 B) was missing U+00B7 MIDDLE DOT and U+2191 UP ARROW used by
  IodineRateScene ('CO2 ^ . ACID QUENCHED') and PeroxideScene ('C . ...') 3D labels -> live
  tofu boxes. New generator downloads upstream JetBrainsMono-Regular.ttf, scans src/ for all
  non-ASCII chars, subsets printable ASCII + found chars (138), --layout-features= --no-hinting
  --flavor=woff --with-zopfli. New woff 7,772 B (-75%), 147 glyphs, cmap covers B7/2191/B0/2082/B3
  (VERIFIED via fontTools). Cache files gitignored.
- Change 2: NEW src/lib/gainmapStub.js + vite.config.js resolve.alias maps '@monogrid/gainmap-js'
  to throwing stub. Dead code: Environment uses procedural Lightformers only, no jpg/webp env maps
  (LabViewport.jsx). Removes 15,428 B raw from LabViewport chunk.
- Dist gzip total 786,539 -> 758,954 B (baseline before opt-A: 1,053,829; cumulative -28%).
- 37/37 gates green on frozen dist (sha256 manifest verified unchanged pre/post prepush).
- LOOK verified: flame FT labels, distill condenser + '5.2 cm3' superscript, gas syringe ruler,
  peroxide '22 C . powder' middle dot all crisp; no tofu, no blank scenes.
- PRE-PUSH OK.

## opt-C: instanced graduation ticks (titration burette + gas syringe)
- TitrationScene.jsx: 101 individual tick meshes -> single drei <Instances> (unit box, per-instance pos/scale for major/mid/minor widths); labels split into separate Text map. GasScene.jsx: 11 ruler tick meshes -> one <Instances>.
- Probe (quality-high, swiftshader 1280x720): titration draw calls 225 -> 125 (-100), gas 128 -> 118 (-10); other scenes unchanged. VERIFIED via window.__labGLInfo sampling.
- Full 37/37 gate suite PASS on this dist (incl. titrate, meniscus, meniscus_mobile, read, guided, graph, gas). Visual LOOK review of titration/gas shots: pixel-equivalent (burette 20/30/40 labels + tick hierarchy intact).
- dist gzip 760,016 B (+~1KB vs opt-B from Instances code; well under 1,100,000 budget). PRE-PUSH OK.

## opt-D: instance iodine-rate effervescence bubbles (2026-08-14)
Rewrote Effervescence in src/components/IodineRateScene.jsx from 18 per-frame
bubble meshes to a single instancedMesh (sphereGeometry 0.0034/8/6) with a
per-instance aOpacity attribute injected via onBeforeCompile into
meshBasicMaterial. Probe VERIFIED: iodine-rate 188 -> 170 draw calls (-18,
sampled pre-active; instanced mesh hidden until quench). All other scenes
unchanged. Visual probe of quenched phase confirms bubbles render, animate,
and fade with height. 37/37 gates PASS against frozen dist; PRE-PUSH OK.

## opt-E: shared instancedOpacity lib + distill swarm instancing (2026-08-15)
Extracted the opt-D aOpacity/onBeforeCompile meshBasicMaterial patch into NEW
src/lib/instancedOpacity.js (patchInstanceOpacityMaterial); IodineRateScene now
imports it (-13 lines). DistillScene.jsx: 12 boiling-bubble meshes -> 1
instancedMesh (BOIL_COUNT=12, gated on heating) and 8 condenser-drop meshes ->
1 instancedMesh (DROP_COUNT=8, gated on condensing), both DynamicDrawUsage +
instancedBufferAttribute aOpacity + frustumCulled false. Probe VERIFIED:
distill 154 -> 134 draw calls (-20), iodine-rate steady at 170 (no regression).
Visual probe: no bubbles at 47 C, soft rising swarm at 100 C boiling; condenser
drips intact. Full suite green: 22 gates PASS run 1 + 15 contention-killed
gates all PASS on retry round 1 against the same frozen dist = 37/37.
PRE-PUSH OK.

## opt-F: SolubilityScene instancing (144->117 draw calls)
- Instanced four mesh swarms in src/components/SolubilityScene.jsx using drei Instances / raw instancedMesh + shared patchInstanceOpacityMaterial (src/lib/instancedOpacity.js):
  - water-bath bubbles: 12 meshes -> 1 instancedMesh (per-instance aOpacity, module-level seeds, visible gated on heating)
  - rushing ice cubes: 8 meshes -> drei Instances (rendered only while rushing)
  - thermometer ticks: 13 meshes -> drei Instances
  - boiling-tube powder (14) and crystals (24): each -> 1 instancedMesh (per-frame bob / per-instance grow scale, scale 0 beyond crystalCount)
- All instancedMeshes frustumCulled=false to avoid culling glitches on animated instances.
- Probe VERIFIED: solubility 144->117 draw calls at rest and during heating; distill control steady at 134.
- Gate suite: 37/37 green in round 0 (solubility, gfx, testmode included). PRE-PUSH OK.

## opt-G: peroxide + iodine-rate instancing (2026-08-15)
- PeroxideScene: 20 O2 bubble meshes -> 1 instancedMesh (aOpacity via patchInstanceOpacityMaterial, visible only while running); catalyst grains -> 1 instancedMesh (GRAIN_LIMIT=18, key={form} remount for dodeca/sphere); 11 syringe ticks -> drei Instances; tick labels 11 -> 6 Texts.
- IodineRateScene: 11 burette ticks -> drei Instances; labels 11 -> 6 Texts.
- VERIFIED via GLInfoHook probe (temp hook in LabViewport, reverted): peroxide rest 120->90 draw calls, iodine-rate 170->160, distill control steady 134.
- Peroxide running-state gl.info reads calls=2/triangles=4 on BOTH this build and stashed baseline (8 samples each, no console/page errors, screenshot shows grains+plunger correct) -> pre-existing sampling artifact of an extra internal render pass, NOT a regression.
- Full canonical suite vs frozen dist: 37/37 gates green (peroxide 229s, iodine_rate 132s). PRE-PUSH OK.

## opt-H: gas fizz-bubble instancing + peroxide timer display fix (2026-08-15)
- GasScene: 14 per-mesh CO2 fizz bubbles -> 1 instancedMesh (FIZZ_COUNT=14, same
  seed math, per-instance opacity via patchInstanceOpacityMaterial). Draw calls
  gas rest 118 -> 104 (probe VERIFIED, distill control 134 unchanged).
- PeroxideUI: timer display Math.round -> Math.floor. Root cause of idle-box
  peroxide gate flake: UI showed "20 s" from t=19.5 while the 2nd automatic
  reading only lands at timeSec >= 20 (store peroxideTick), so a fast poll on an
  unloaded box hit the 0.5 s window where time read 20 but readings were 1/10.
  App-code fix, not a test edit; DistillUI/GasUI keep Math.round (gates pass).
- Full 37-gate suite green against this dist (36 passed pre-fix; peroxide, gas,
  distill re-verified 3/3 after the fix). PRE-PUSH OK.

## opt-I: grav/organic steam-wisp instancing + enthalpy thermometer ticks (2026-08-15)
- GravScene: Crucible 6 steam-wisp meshes -> 1 instancedMesh (STEAM_COUNT=6, same
  seed math, per-instance aOpacity 0.28*(1-f) via patchInstanceOpacityMaterial,
  mesh.visible only while steaming).
- OrganicScene: WaterBath 5 wisps -> 1 instancedMesh (WISP_COUNT=5, opacity
  0.16*(1-f), visible only while active; material meshStandardMaterial white ->
  meshBasicMaterial #eef3f8, matching every prior wisp/bubble swarm).
- EnthalpyScene: Thermometer 13 scale-mark boxes -> 1 static instancedMesh
  (matrices set once in ref callback).
- Probe VERIFIED (GLInfoHook, stash/pop baseline): enthalpy 61->49, grav 60->54,
  organic 76->71 draw calls; distill control steady at 134. All as predicted.
- Qual/Organic tube bubbles left alone: conditional render, zero rest-state cost.
- Full 37-gate suite green vs this dist (EXIT=0, no rerun needed). PRE-PUSH OK.

## opt-J (2026-08-15) — merged reagent-shelf decor into 3 static meshes
- ReagentShelf drew 10 bottles x 4 meshes (~40 draw calls) in every scene; only
  tight-camera scenes (enthalpy) escaped via per-mesh frustum culling.
- Merged into 3 static meshes via three's mergeGeometries (three 0.184 exports
  mergeGeometries, NOT mergeBufferGeometries; three-stdlib only has the old
  name, avoided as transitive dep): opaque parts (vertex colors), translucent
  bottle bodies (opacity 0.55), label papers. Layout math preserved exactly in
  shelfBottlePlacements(); 10 troika label Texts kept as-is (future phase:
  bake into canvas atlas). Board + brackets unchanged.
- Draw calls (swiftshader probe, low): iodine-rate 158->121, distill 129->92,
  titration 121->87, flame 114->96, solubility 116->79, gas 104->82.
  enthalpy 49->52 (+3): merged meshes no longer individually frustum-culled —
  accepted tradeoff. Triangles identical per scene (geometry parity).
- Visual parity: probe screenshot vs live indistinguishable on iodine-rate.
- Gates 37/37 PASS (full canonical suite vs release dist), PRE-PUSH OK.

## 2026-12-18 — deployment recovery investigation
- VERIFIED: intended URL is chemlab.tapiwa.me (README/CI); it currently returns
  Vercel HTTP 404 DEPLOYMENT_NOT_FOUND, not an Appwrite error page.
- VERIFIED: run 33626200560 built and passed all probe shards, then failed
  "Deploy to Appwrite"; logs are expired (GitHub HTTP 410), so the historical
  upload failure's precise response is unknown.
- VERIFIED: current public Appwrite client project returns HTTP 404
  project_not_found. Restoring static hosting alone does not restore classroom
  services; owner must confirm the backend configuration/access.
- VERIFIED: unmodified lockfile now fails npm audit --audit-level=high.
  Non-breaking npm audit fix clears high/critical advisories without changing
  package.json, tests, gates, or audit threshold; four moderate advisories remain.
- Added explicit Vercel Vite/static config and documented free-plan recovery
  steps. No DNS, paid plan, workflow, backend data or domain was changed.
- ASSUMED: linking this repository and the existing domain in the owner's
  Vercel account can restore static hosting; dashboard access is unavailable,
  so no deployment/live-success claim is made.

## 2026-12-19 — CI and hosting moved to Vercel
- Owner created Vercel project `chem-lab` (Vite, git-linked, production branch
  main) and attached chemlab.tapiwa.me. Appwrite hosting is gone for good.
- ci.yml: added a `pull_request` trigger so build + all probe shards gate PRs
  before merge; replaced the Appwrite `deploy` job with `verify-live`, which
  waits up to 30 min for Vercel's production deploy to serve CI's bundle hash
  and keeps every live check (marketing copy, no 3D preload, titration route,
  robots, sitemap). Removed tools/deploy.py (only CI used it).
- vercel.json now installs with `npm ci`; package.json pins Node 22.x so the
  Vercel bundle is built from the same lockfile and Node major as CI.
