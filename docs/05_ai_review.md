# Task 07: AI Workflow & Agentic Review Log

## Agentic Code Review Summary
An AI agent reviewed the codebase against performance, maintainability, accessibility, and course compliance rules. The evaluations and implemented changes are documented below.

## Review Decisions Table

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| :--- | :--- | :--- | :--- | :--- |
| **R-01** | Dynamically update language switch button CSS classes (`bg-emerald-600` vs `bg-slate-800`) inside `setLanguage()` | **accepted** | Ensures clear visual feedback showing which language is currently active | `src/index.html`, `docs/tests.csv` (T-01..T-03) |
| **R-02** | Add `rel="noopener noreferrer"` to all external project repository links | **accepted** | Eliminates security tabnabbing vulnerabilities when opening external links | `src/index.html` (projects section) |
| **R-03** | Wrap content blocks with explicit `data-section` and `data-i18n` data attributes | **accepted** | Guarantees compliance with automated evaluation scripts and multilingual text substitution | `src/index.html`, `docs/04_testing.md` |
| **R-04** | Use dynamic PHP server-side translations instead of a client-side JS translation object | **corrected** | Modified to stick with client-side JavaScript to allow deployment on static free subdomains without server-side PHP dependencies | `submission.json`, `docs/03_design.md` |
| **R-05** | Implement a client-side JWT local storage login authentication form | **rejected** | Authentication is optional scope for TSIS #01, and cosmetic frontend-only login pages introduce bad security practices without real access control | `submission.json` (`has_auth: false`) |