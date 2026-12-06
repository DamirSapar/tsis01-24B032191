# Task 01: Requirements Baseline and Agile Plan

## 1. Project Boundaries, Audience & Risks
- **Target Audience:** Technical recruiters, university faculty, potential research/hackathon collaborators, and industry peers.
- **User Goals:** Evaluate the candidate's academic foundation, software engineering competencies, portfolio projects, and future research ambitions.
- **Project Scope:** Presentation of KBTU undergraduate studies (ВТиПО major), high school honors (Altyn Belgi), core technical stack (Python, C++, PostgreSQL, PyTorch, LangGraph), personal software projects (AI Self-Development App, Support Copilot API), extracurricular activities (Street Workout, Dombyra, Chess), and post-graduate research vision in AI and Bioinformatics.
- **Project Constraints:**
  - Deployment strictly on InfinityFree hosting using a free subdomain over HTTPS.
  - Development built on semantic HTML5, Tailwind CSS, and Vanilla JavaScript without heavy runtime build steps.
- **Exclusions & Privacy Constraints:**
  - Home address, phone number, exact academic transcripts/grades, government IDs, and private photos of non-consenting individuals are strictly omitted.
- **Risk Assessment:**
  - *Oversharing Risk:* Low (only public academic and technical information published).
  - *Hosting Limitations Risk:* Managed by using lightweight static assets and an inline/client-side JSON translation engine to guarantee high uptime and performance on free hosting.

## 2. Requirements Baseline

### Functional Requirements (FR)
- **FR-01 (Multilingual Language Switching):** The website shall support switching between Kazakh (KK), Russian (RU), and English (EN) across all sections without page reloads or scroll loss.
- **FR-02 (Academic Background):** The site shall present university degree context (KBTU, ВТиПО major) and high school distinction (Altyn Belgi).
- **FR-03 (Project Portfolio):** The site shall render interactive project cards showcasing software repositories with safe external links (`target="_blank" rel="noopener noreferrer"`).
- **FR-04 (Skills & Coursework):** The site shall detail core competencies (Python, C++, Systems Programming, PostgreSQL, PyTorch) and completed coursework.
- **FR-05 (Activities & Hobbies):** The site shall display extracurricular interests (Street Workout calisthenics, Dombyra composition, Chess).
- **FR-06 (Future Vision):** The site shall outline research aspirations in AI, Bioinformatics, and Quantum Computing.
- **FR-07 (Safe Contact & Privacy):** The site shall provide professional contact channels (GitHub, Email) alongside an explicit privacy policy statement.
- **FR-08 (Visual Theme Customization):** The site shall feature a visual dark and light mode toggle.

### Non-Functional Requirements (NFR)
- **NFR-01 (Responsiveness):** Layout must fluidly adapt to mobile viewports down to 375px width without horizontal scrolling.
- **NFR-02 (Accessibility):** Site must adhere to WCAG 2.1 AA standards, including mandatory `alt` text on all images and visible keyboard focus states.
- **NFR-03 (Performance):** First Contentful Paint (FCP) must occur within 1.2 seconds on standard 3G connections.
- **NFR-04 (Security & Deployment):** Application must be deployed exclusively over HTTPS on a free InfinityFree subdomain.
- **NFR-05 (i18n Render Speed):** Language toggling must re-render DOM text nodes within 50ms using client-side JSON dictionaries.
- **NFR-06 (Maintainability):** Clear separation between HTML structure, Tailwind CSS styling, and localized JSON language strings.

## 3. User Stories & Acceptance Criteria

### US-01: Multilingual Language Switcher
- **User Story:** As a visitor speaking Kazakh, Russian, or English, I want to toggle the site language from any main page, so that I can read all portfolio content natively.
- **Acceptance Criteria (AC-01):** Given a visitor viewing the site, When they click a language button (`data-testid="lang-kk"`, `data-testid="lang-ru"`, or `data-testid="lang-en"`), Then all section text nodes instantly update and the `<html lang="...">` attribute updates to `kk`, `ru`, or `en`.

### US-02: Academic Background Inspection
- **User Story:** As a technical recruiter, I want to view the author's university degree and high school honors, so that I can verify their educational foundation.
- **Acceptance Criteria (AC-02):** Given the education section (`data-section="education"`), When rendered in the viewport, Then KBTU, ВТиПО major, and Altyn Belgi honors are accurately displayed.

### US-03: Project Portfolio Exploration
- **User Story:** As a peer developer, I want to explore featured software projects with safe external links, so that I can inspect real code repositories.
- **Acceptance Criteria (AC-03):** Given the projects section (`data-section="projects"`), When I click a repository link, Then it opens the GitHub link in a new tab with `rel="noopener noreferrer"`.

### US-04: Mobile Navigation Experience
- **User Story:** As a mobile phone user, I want an intuitive navigation menu, so that I can smoothly browse portfolio sections on small screens.
- **Acceptance Criteria (AC-04):** Given a screen width under 768px, When I tap the mobile menu button (`data-testid="menu"`), Then a navigation menu drawer opens gracefully without screen overflow.

### US-05: Contact & Privacy Assurance
- **User Story:** As a site visitor, I want clear contact links and an explicit privacy statement, so that I know how to connect and how data is handled.
- **Acceptance Criteria (AC-05):** Given the contact and privacy sections (`data-section="contact"`, `data-section="privacy"`), When inspected, Then verified professional links and a zero-data-tracking privacy notice are displayed.

### US-06: Accessibility Controls
- **User Story:** As a user with visual preferences or assistive technology, I want accessible page elements and high contrast, so that I can comfortably interact with the site.
- **Acceptance Criteria (AC-06):** Given any interactive element or image, When navigated or inspected, Then semantic tags, WCAG-compliant contrast, and descriptive `alt` text are present.

## 4. Prioritized Backlog & Agile Iterations

| Task ID | Summary | Priority | Iteration | Target Checkpoint |
| :--- | :--- | :--- | :--- | :--- |
| **TSK-01** | Formalize SRS requirements, User Stories, and backlog | High | Iteration 1 | Checkpoint #01 |
| **TSK-02** | Prepare Sitemap, low-fi Wireframes, and UML diagrams | High | Iteration 1 | Checkpoint #02 |
| **TSK-03** | Build semantic HTML5 layout with Tailwind CSS & test markers | High | Iteration 1 | Checkpoint #03 |
| **TSK-04** | Implement client-side dynamic i18n language engine | High | Iteration 1 | Checkpoint #03 |
| **TSK-05** | Populate Education, Projects, Skills, Hobbies & Plans content | Medium | Iteration 2 | Checkpoint #03 |
| **TSK-06** | Execute 12-point test matrix (`docs/tests.csv`) | High | Iteration 2 | Checkpoint #04 |
| **TSK-07** | Conduct Agentic Code Review (`docs/05_ai_review.md`) | Medium | Iteration 2 | Checkpoint #04 |
| **TSK-08** | Deploy to InfinityFree HTTPS subdomain & create tag `v1.0` | High | Iteration 2 | Checkpoint #05 |

## 5. Supervision Checkpoint Log
- **Checkpoint #01:** Scope, public/private content boundaries, user stories, and backlog approved. Added client-side JSON i18n architecture to meet free hosting constraints.
- **Checkpoint #02:** Design, sitemap, wireframes, and UML approved. Integrated mandatory `data-testid` (`lang-kk`, `lang-ru`, `lang-en`, `menu`) and `data-section` markers for automated grading validation.