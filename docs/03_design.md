# Task 03: Software Design, Architecture & UML Models

## 1. Architectural Overview & System Structure
The application follows a lightweight, client-side Single-Page Application (SPA) static layout architecture built with standard Web API standards:
- **Presentation Layer:** Semantic HTML5 structured with Tailwind CSS utility classes loaded via CDN.
- **Logic & i18n Engine:** Vanilla JavaScript ES6 handling DOM queries, theme persistence, accessibility state, and dynamic multilingual string substitution.
- **Data & Localization Layer:** Embedded/Client-side JSON translation dictionary (`ru`, `kk`, `en`).
- **Hosting & Infrastructure:** Uploaded to InfinityFree free hosting inside the `/htdocs` directory and served strictly over HTTPS.

## 2. Sitemap & Navigation Structure
The page structure is mapped in `docs/diagrams/sitemap.mmd`. Navigation relies on smooth-scrolling inner anchor links (#intro, #education, #projects, #contact) and fixed header controls for i18n language selection (`data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"`) and mobile menu toggling (`data-testid="menu"`).

## 3. Low-Fidelity Wireframes

### Desktop Viewport Layout (>1024px)
+-----------------------------------------------------------------------------------+
| [Damir.dev]   Intro  Education  Projects  Contact    [KK] [RU] [EN]               |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  [INTRO / HERO SECTION]                                                           |
|  Hi, I am Damir — CS & AI Engineering Student at KBTU                             |
|  [Explore Projects] [Contact Me]                                                  |
|                                                                                   |
+-----------------------------------------------------------------------------------+
|  [EDUCATION SECTION]                    |  [PROJECTS SECTION]                     |
|  - KBTU (ВТиПО, 3rd Year)               |  - AI Self-Development App              |
|  - High School (Altyn Belgi Honors)     |  - Support Copilot API Agent            |
+-----------------------------------------------------------------------------------+
|  [SUBJECTS & SKILLS]                    |  [ACTIVITIES & HOBBIES]                 |
|  - Systems Programming, C++, PyTorch     |  - Calisthenics & Street Workout         |
|  - PostgreSQL, LangGraph, Linux         |  - Dombyra Composition & Chess          |
+-----------------------------------------------------------------------------------+
|  [FUTURE PLANS]                         |  [CONTACT & PRIVACY]                    |
|  - Bio-AI MSc & Quantum PhD             |  - GitHub / Contact Links               |
|                                         |  - Privacy: Zero user tracking          |
+-----------------------------------------------------------------------------------+

### Mobile Viewport Layout (<768px)
+----------------------------------+
| [Damir.dev]         [KK|RU|EN] [=]|
+----------------------------------+
| [INTRO SECTION]                  |
| Damir — KBTU CS Student          |
+----------------------------------+
| [EDUCATION SECTION]              |
| - KBTU (ВТиПО)                   |
| - Altyn Belgi Distinction        |
+----------------------------------+
| [PROJECTS SECTION (Stacked)]     |
| [ Project 1 Card ]               |
| [ Project 2 Card ]               |
+----------------------------------+
| [SKILLS & ACTIVITIES]            |
| Python • C++ • Dombyra           |
+----------------------------------+
| [FOOTER & PRIVACY]               |
| GitHub Link • Privacy Disclaimer |
+----------------------------------+

## 4. Multilingual & Storage Approach
- **Mechanism:** Client-side JavaScript reads an inline translation object (`i18n`). Clicking language buttons calls `setLanguage(lang)`.
- **DOM Updates:** The script iterates through elements containing `data-i18n` attributes, substituting text content while simultaneously setting `<html lang="ru|kk|en">` to ensure full compliance with automated testing parsers and screen readers.
- **Storage:** Language preferences and visual state maintain zero server-side state requirements, rendering instantaneously on free static hosting subdomains.

## 5. Key Architectural Design Decisions & Trade-offs

### Decision 01: Client-Side Embedded i18n Engine vs. Multi-Directory HTML Pages (`/en/`, `/ru/`, `/kk/`)
- **Choice:** Client-side JavaScript DOM manipulation backed by inline JSON dictionary objects.
- **Rationale:** Avoids tripling the HTML file maintenance burden, eliminates page load latency during language switching, preserves user scroll position, and guarantees zero broken paths when deployed to sub-folders in free hosting environments.
- **Trade-off:** Requires JavaScript execution for language switching; mitigated by maintaining full Russian language default fallback text directly inside the base HTML tags for zero-JS fallback.

### Decision 02: Utility Tailwind CSS (CDN) + Vanilla JS vs. Heavy SPA Framework (React / Vue)
- **Choice:** Vanilla ES6 JavaScript and Tailwind CSS CDN stylesheet.
- **Rationale:** Delivers extremely fast First Contentful Paint (<1.0s), requires zero complex build pipelines (`npm build`), and allows effortless direct deployment via File Manager / FTP into `htdocs`.
- **Trade-off:** Lacks automated virtual DOM diffing; mitigated by organizing DOM manipulation logic into single-purpose functions with explicit data-attribute selectors.

## 6. Reused Components & Licensing Summary
All reused third-party resources (Tailwind CSS, Google Fonts, SVG icons) are open-source, non-proprietary, and documented inside `LICENSES.md` in accordance with course integrity guidelines.