# TSIS #01 — Vibe-Coded Personal Portfolio Website

A multilingual, responsive personal portfolio website built for the Software Engineering course at KBTU. Developed using an agentic vibe-coding workflow with full traceability from requirements to deployment.

## Project Scope
- **Target Audience:** Recruiters, engineering peers, and academic supervisors.
- **Core Features:** Dynamic i18n support (Kazakh, Russian, English), technical project showcase, educational background, hobbies, and future research vision.
- **Tech Stack:** Semantic HTML5, Tailwind CSS, Vanilla ES6 JavaScript, UTF-8 encoding.
- **Deployment:** InfinityFree free hosting with custom subdomain and enforced HTTPS.

## Repository Structure
tsis01-/
├── README.md
├── AGENTS.md
├── LICENSES.md
├── submission.json
├── src/
│   └── index.html
├── docs/
│   ├── 01_requirements.md
│   ├── 02_content_privacy.md
│   ├── 03_design.md
│   ├── 04_testing.md
│   ├── 05_ai_review.md
│   ├── 06_deployment.md
│   ├── 07_reflection.md
│   ├── 08_checkpoints.md
│   ├── requirements.csv
│   └── tests.csv
└── submission/
└── 04_Demo.txt

## Commands & Local Development
No build step or server environment required.
1. Clone repository: `git clone https://github.com/DamirSapar/tsis01-24B032191.git`
2. Open `src/index.html` directly in any modern browser.
3. Test language toggles and responsive breakpoints using DevTools (375px+).

## Acceptance Criteria
- Fully functional `data-testid` attributes (`lang-kk`, `lang-ru`, `lang-en`, `menu`).
- Instant `<html lang="...">` switching.
- Zero broken links, missing assets, or insecure HTTP requests.