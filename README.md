# Life Concepts Lab v1.4.1 Final Polish

A GitHub Pages-ready static learning lab that shows how Math, Physics, Chemistry, and Biology appear in daily life.

## What is included

- 60 real-life STEM scenarios for Class 1–10
- Same visual family as the existing Math, Physics, Chemistry, and Biology labs
- Scenario-first learning flow
- Class band, subject, depth, mission, and search filters
- Simple / Standard / Deep explanation modes
- Concept ladder for Class 1–3, 4–5, 6–8, and 9–10
- Visual Cause → Process → Result reasoning panel
- What-would-happen-if reasoning prompts
- Misconception coach and better-life-decision card
- Guided mission paths
- Teacher/parent lesson planner
- Assessment and progress panel
- Applied investigation planner
- Data-thinking table
- Design improvement challenge
- Reflection notebook saved locally in browser
- Clickable subject-lab reference chips using sibling-folder default paths
- Static, offline-friendly, and GitHub Pages-ready

## Final polish changes in v1.4.1

- Corrected the top navigation version label from v1.3 applied to v1.4.1 final polish.
- Normalized the old `Explorer` depth label to `Middle` so every scenario appears correctly in the depth filter.
- Converted the STEM suite cards and subject references into clickable cross-lab links.
- Cleaned the package structure: final files are at root; previous versions are kept only inside `versions/`.
- Updated manifest, service worker cache name, README, release notes, deployment notes, and STEM home card patch.
- Revalidated 60 scenarios, required scenario fields, and JavaScript syntax.

## Cross-lab link paths

The default subject-lab links assume the full STEM suite is deployed with sibling folders:

- `../math-concepts-lab-v2_0-stable/index.html`
- `../physics_concepts_lab_class1_10/index.html`
- `../chemistry_concepts_lab_github_pages_v1_0_stable/index.html`
- `../biology-concepts-lab-class1-10/index.html`

If your GitHub Pages folder names are different, update `SUBJECT_LAB_URLS` inside `index.html`.

## Deployment

Upload the contents of this folder to a GitHub Pages branch or static hosting folder. `index.html` is the entry point.

## Version status

This is the final close/stable version for the Life Concepts Lab track.
