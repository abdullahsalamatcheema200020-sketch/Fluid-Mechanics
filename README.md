# Syed Saqib Fluid Mechanics Lab

A virtual fluid mechanics laboratory with twelve interactive 3D experiments, a live student dashboard and a printable report for every experiment. It is a static website: HTML, CSS and JavaScript only, so it runs on GitHub Pages without a server.

Developed and prepared by **Abdullah Salamat** (Registration No. 2025-ME-103)
Instagram: [@abdullah._cheema._](https://www.instagram.com/abdullah._cheema._) · Contact: 0370 7411 829

This is an educational project. It is not an official publication of any university.

## Experiments

| No. | Experiment |
|---|---|
| 01 | Hydraulic Bench — Flow Measurement |
| 02 | Bernoulli's Theorem |
| 03 | Two Small Orifices — Coefficient of Discharge |
| 04 | Coefficient of Velocity and Contraction of Small Orifice |
| 05 | Constant and Varying Head Orifice |
| 06 | Impact of Jet on Vanes |
| 07 | Metacentric Height — Floating Body |
| 08 | Reynolds Number — Flow Regimes |
| 09 | Pipe Friction — Head Loss |
| 10 | Minor Losses in Pipe Fittings |
| 11 | Forced Vortex |
| 12 | Free Vortex |

## What a student can do

- Open an experiment from the home page cards, the quick-access buttons or the selector.
- Work in **Guided mode** (one step at a time, hints, "Show me where") or **Independent lab mode** (no guide).
- Operate the 3D apparatus and the instrument panel (stopwatch, gauges, cylinders, scales), then record readings.
- Watch the observation table, results and graphs update from the recorded readings.
- Read the theory, sample calculations, procedure, discussion, conclusion, precautions and viva questions under the workspace.
- Print the experiment as a report (**Print report** in the top bar; choose "Save as PDF" to export).
- Follow progress on the home-page dashboard. Progress is stored in the browser (localStorage). **Reset all progress** on the dashboard clears it.

## Three kinds of data

Every experiment keeps these apart and labels them:

1. **Original data** — copied from the laboratory report, locked, never changed. Readings the report does not give stay blank.
2. **Student data** — typed by the student into the editable table.
3. **Simulated data** — recorded from the virtual bench. Apparatus constants that the report does not give are marked *Assumed*.

The simulations are simplified, physics-based teaching models. They are not validated CFD and do not replace the real apparatus.

## Folder structure

```
index.html                  home page (splash, dashboard, experiment cards)
assets/
  css/site.css              home page styles
  css/shell.css             top bar, print styles and footer used on experiment pages
  js/experiments.js         experiment titles, descriptions and completion targets
  js/store.js               progress store (localStorage)
  js/site.js                splash, dashboard and cards
  js/previews.js            card sketches
  js/shell.js               experiment top bar, modes, trial tracking, print header
  js/workspace.js           workspace layout (3D + table left, instruments right)
  icons/favicon.svg
experiments/NN-name/
  index.html                page markup
  css/lab.css               styles of that experiment
  js/lab.js                 physics, 3D scene, tables and graphs of that experiment
  js/config.js              guide steps, instruments and viva questions
standalone/                 the twelve single-file versions (each works on its own)
documentation/              audit report, testing report, structure and deployment notes
```

## Running it

Use a web server or GitHub Pages. Opening `index.html` straight from the disk can work in some browsers, but progress may not carry from one page to another there because browsers treat each file as its own origin.

```
python3 -m http.server 8000
```

then open http://localhost:8000/.

Three.js (r128) and Chart.js (4.4.1) load from public CDNs (cdnjs and jsDelivr), so the first visit needs an internet connection. To make the site fully offline, download those three files into `assets/js/vendor/` and change the three `<script src="https://...">` lines in each `experiments/*/index.html`.

## Deploying to GitHub Pages

See `documentation/GITHUB_PAGES.md`.

## Changing the names and details

- Lab name and developer details: `index.html` (splash and footer) and `assets/js/shell.js` (experiment page footer).
- Experiment titles, descriptions and completion targets: `assets/js/experiments.js`.

## Documentation

- `documentation/AUDIT_REPORT.md` — equations checked, errors found and corrected, readings that remain unverified.
- `documentation/TESTING_REPORT.md` — what was tested and what was not.
- `documentation/STRUCTURE.md` — how the pages fit together.
- `documentation/GITHUB_PAGES.md` — deployment steps.
