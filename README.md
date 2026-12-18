# ChemLab ⚗️

**Live: [chemlab.tapiwa.me](https://chemlab.tapiwa.me/)**

A virtual chemistry lab for **Cambridge AS/A Level Chemistry (9701)** students — built for learners without access to physical lab equipment. Fourteen interactive practicals with 3D apparatus, guided procedures, live worked calculations, and marked past-paper-style questions. Offline-first and phone-friendly, because that's how most of its students will use it.

## Experiments

| Experiment | Paper 3 style | What you practise |
|---|---|---|
| **Acid-Base & Redox Titration** | Q1 (S22 & S21 presets) | Burette control, meniscus reading, concordant titres, mean titre |
| **Iodine Clock Reaction** | Q2 (S23) | Timing, rate = 1000/t, rate–concentration graph, gradient |
| **Enthalpy of Solution** | Q2 (S20) | Cooling correction by extrapolation, q = mcΔT, sign of ΔH |
| **Qualitative Analysis** | Q3 | Cation/anion tests (NaOH, NH₃, HCl, BaCl₂, AgNO₃), observation recording |
| **Water of Crystallisation** | Q2 | Heating to constant mass, gravimetric calculation of x |
| **Molar Gas Volume** | Q2 | Gas syringe collection to constant volume, % purity from your own data |
| **Organic Analysis** | Q4 | 2,4-DNPH, Tollens', Fehling's, dichromate, bromine water, iodoform deduction |
| **Electrochemical Cells** | Enrichment | Wire half-cells, read polarity and E cell, identify an unknown metal from E° |
| **Paper Chromatography** | Enrichment | Develop a chromatogram, measure spot distances, calculate Rf, identify dyes |
| **Flame Tests** | Enrichment | Clean a nichrome loop, observe five cations, diagnose sodium contamination |
| **Simple Distillation** | Enrichment | Fill a Liebig condenser upward, prevent bumping, collect colourless water at 100 °C |
| **Solubility & Crystallisation** | Temperature investigation | Heat five KNO₃ mixtures, record first crystals, plot a solubility curve |
| **Catalytic Decomposition Kinetics** | P3 / P5 rates investigation | Collect O₂ continuously, compare initial gradients, vary one rate factor fairly |
| **Iodine–Propanone Rate Titration** | 9701/34/O/N/24 technique | Quench at 80 s, delay starch, obtain concordant thiosulfate titres, calculate rate |

## Learn mode

- 🎓 **19-unit guided course** with progress tracking (stored locally, no account)
- 🧭 **In-experiment coach** — step-by-step guidance that ticks off as you work
- 📝 **Marked mock papers** — past-paper-style questions marked with tolerance + error-carried-forward, like a real examiner
- 📏 **Meniscus reading trainer** with randomised burette sections

## Built for real-world constraints

- 📴 **Offline-first PWA** — loads with no connection after first visit (2G/3G friendly)
- 📱 **Phone-first** — touch controls, pinch zoom, zoom buttons, portrait & landscape
- 🎚️ **Quality presets** — LOW to ULTRA; ULTRA is explicitly opt-in and never assumed
- 🔬 **Honest physics** — closed stopcocks don't drip, readings quantise like real glassware, marking uses *your* measured values, not the textbook answer

## Tech stack

React 19 · Three.js / React Three Fiber / Drei · Zustand · Tailwind CSS 3 · Vite 8

## Development

```bash
npm ci
npm run dev        # local dev server
npm run build      # production build to dist/
```

Every experiment ships with a Playwright **gate** (`tests/gates/`) asserting the full user flow — from menu click to marked answer — plus mobile usability. CI runs all gates on every push and deploys only when green.
The local runner stays serial because standalone gates share one probe port; GitHub Actions divides the same ordered 29-gate list into four isolated runner shards before the single deploy job.

To run the same browser suite locally:

```bash
uv venv
uv pip install -r requirements-test.txt
uv run playwright install chromium
uv run python tests/run_gates.py
```

## Licensing

The repository does not yet publish a project-level software licence. Bundled
Inter and JetBrains Mono font files retain their SIL Open Font License terms;
the complete upstream notices ship beside the font files.

## Hosting recovery (Vercel)

The intended production URL remains **https://chemlab.tapiwa.me/**. The
repository now includes `vercel.json`: Vite builds `dist/`, existing files
(including prerendered practical pages, fonts, and the service worker) are served
normally, and unmatched paths reach the app's branded not-found view.

To reconnect the site without changing DNS:

1. In the existing Vercel account, choose **Add New → Project**, import
   `tapiwamakandigona/chem-lab`, select the **Hobby/free** plan, and keep the
   repository root, `npm run build`, and `dist` settings. Do not upgrade or
   approve a paid plan. If a project already exists for this repo, reconnect its
   Git repository instead of creating a duplicate.
2. Select the recovery PR branch for a preview, review it, and set production
   to `main` only after the existing checks pass. Vercel's Git integration builds
   independently of GitHub Actions; a Vercel preview is **not** proof that the
   chemistry gates or the existing Appwrite deployment job passed.
3. In **Project → Settings → Domains**, attach `chemlab.tapiwa.me`. If it is
   attached to another project, stop and inspect that project first; do not
   delete it or change DNS blindly. The domain returned Vercel's
   `DEPLOYMENT_NOT_FOUND` on 2026-12-18, so confirm ownership/routing in the
   dashboard before any domain move.
4. Open the live launcher, a practical, guide, and mocks; inspect console and
   network errors, robots.txt and sitemap.xml, and compare the served JS filename
   to `dist/index.html` from the deployed commit.

**Remaining release blockers:** the existing GitHub Actions `deploy` job still
uploads to Appwrite, not Vercel. Its September logs expired, so its historical
exit code cannot be diagnosed more narrowly from logs. The public Appwrite
project configured in `.env.production` returned `project_not_found` on
2026-12-18; classroom/teacher features need the owner to confirm or restore that
backend even after static hosting is repaired. Do not replace that project ID
with a guess. Offline practicals remain independent of the classroom backend.

After the owner confirms the Vercel project and domain, migrate the deployment
job deliberately while preserving **all** build, audit, lint, model and browser
gates and live verification. The connected GitHub App currently lacks Workflows
write permission and cannot push workflow edits. No secrets are required for
Vercel's Git-based static build; authenticated dashboard access is required to
link the project/domain. A free Vercel CLI deployment would also require Vercel
credentials; GitHub Pages would require Pages setup and deployment permissions.
Neither is an authenticated-access-free recovery path here.
