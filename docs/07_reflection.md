# Task 08: Engineering Reflection on Vibe-Coding Process

## 1. Evolution from Initial Prompt to Deployed Release
Developing this personal portfolio website served as a structured exercise in applying modern agentic vibe-coding tools within a disciplined software engineering process. Rather than jumping straight into prompt engineering, the project began with formalizing a clear requirements baseline (8 Functional Requirements, 6 Non-Functional Requirements, and 6 User Stories with Acceptance Criteria) alongside explicit boundaries regarding privacy and data disclosure.

Using context-first prompting with LLM tools (Gemini 2.5 Pro), I provided the exact constraints from the course specification upfront: mandatory `data-testid` markers (`lang-kk`, `lang-ru`, `lang-en`, `menu`), explicit `data-section` layout containers, semantic HTML5, utility-first Tailwind CSS via CDN, and vanilla JavaScript for multilingual toggling. This prevented the AI from generating unnecessarily complex framework code (such as Next.js or React) that would create overhead for static hosting deployment on InfinityFree.

Throughout the implementation, human oversight was critical. When the AI initially generated layout components with static language toggle buttons that lacked active state styling, I identified the visual defect during local manual testing and guided the model to refactor `setLanguage(lang)` with dynamic Tailwind CSS class manipulation (`bg-emerald-600` vs `bg-slate-800`).

## 2. Verification and Quality Assurance
Engineering rigor was maintained by establishing traceability between acceptance criteria and test cases in `docs/tests.csv`. All 12 test cases were executed locally and post-deployment:
- **Multilingual Integrity:** Toggling between Kazakh, Russian, and English re-renders DOM text nodes instantly and updates the `<html lang="...">` attribute without full page reloads.
- **Responsive Layout:** Chrome DevTools inspection at 375px viewport confirmed fluid single-column alignment with zero horizontal scrolling.
- **Accessibility & Security:** Semantic HTML tags, WCAG-compliant text contrast (>4.5:1), mandatory `alt` tags on image elements, and `rel="noopener noreferrer"` attributes on external project links were verified.

## 3. Remaining Limitations and Future Improvements
While the released version (`v1.0`) satisfies all mandatory course requirements, known limitations remain due to the static hosting scope:
- **Client-Side Localization:** The i18n engine relies on an inline JavaScript translation object. While ideal for small single-page applications on free subdomains, expanding the site into a multi-page research platform would require structured JSON localization files fetched via dynamic routes.
- **Authentication Scope:** Optional authentication was omitted to avoid cosmetic login anti-patterns that lack true backend access control.

Future improvements will focus on integrating automated CI/CD validation via GitHub Actions, adding interactive WebGL visualizations for machine learning concepts, and expanding project documentation with live API demo sandboxes.