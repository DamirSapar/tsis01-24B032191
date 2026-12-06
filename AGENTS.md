# Agentic Coding Conventions & System Instructions

## Scope & Boundaries
This project is an engineering portfolio site. AI coding assistants must strictly adhere to the following rules:
- **No Heavy Frameworks:** Use HTML5, Tailwind CSS (via CDN), and Vanilla JS.
- **Strict Accessibility:** Ensure WCAG 2.1 AA contrast ratios, mandatory `alt` text on images, and keyboard focus rings.
- **Required Automated Markers:** Never alter or remove `data-testid` or `data-section` attributes in `src/index.html`.

## Coding Conventions
- **HTML:** Semantic tags (`<header>`, `<main>`, `<section>`, `<footer>`). UTF-8 charset declaration.
- **CSS:** Utility-first Tailwind classes. Dark mode default background (`bg-slate-900`).
- **JavaScript:** Client-side i18n JSON object dictionary. No external DOM libraries.

## Automated Check Pointers
- `data-testid="lang-kk"` — Kazakh switch button
- `data-testid="lang-ru"` — Russian switch button
- `data-testid="lang-en"` — English switch button
- `data-testid="menu"` — Mobile navigation button