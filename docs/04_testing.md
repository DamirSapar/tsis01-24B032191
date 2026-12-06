# Task 06: Testing, Security and Quality Improvement Report

## 1. Requirements Traceability Matrix
Every acceptance criterion defined in `docs/requirements.csv` is mapped directly to one or more executed test cases recorded in `docs/tests.csv`.

| AC ID | Target Feature | Mapped Test ID | Verification Status |
| :--- | :--- | :--- | :--- |
| **AC-01** | Multilingual Language Switching (KK / RU / EN) | T-01, T-02, T-03 | **PASS** |
| **AC-02** | Academic Background & KBTU Education | T-04, T-10 | **PASS** |
| **AC-03** | Project Portfolio & Secure External Links | T-05 | **PASS** |
| **AC-04** | Responsive Mobile Viewport & Menu | T-06, T-09 | **PASS** |
| **AC-05** | Public Contact Channels & Privacy Notice | T-07 | **PASS** |
| **AC-06** | Visual Contrast & Accessibility Compliance | T-08 | **PASS** |

## 2. Automated & Automated Check Markers Verification
The application implements explicit HTML attributes required for automated grading scripts:
- **Language Controls:** `data-testid="lang-kk"`, `data-testid="lang-ru"`, `data-testid="lang-en"` toggle the client-side i18n state and update `<html lang="...">` dynamically.
- **Mobile Menu Control:** `data-testid="menu"` triggers navigation visibility on small screens.
- **Section Markers:** `data-section` attributes are embedded across all 8 mandatory content blocks (`intro`, `education`, `subjects`, `activities`, `projects`, `plans`, `contact`, `privacy`).

## 3. Manual User Testing Results
Manual usability testing was performed in collaboration with a fellow student peer:
- **Scenario:** The reviewer navigated the site on both desktop and mobile viewports (375px), switching between Russian, Kazakh, and English.
- **Feedback:** Text string rendering occurs instantly without page flicker. Active language buttons provide clear visual feedback by toggling background highlight styles.
- **Defects Identified & Fixed:** Fixed an initial defect where non-selected language buttons retained static background styles by introducing a dynamic button class updater in `setLanguage()`.

## 4. Security & Quality Review
- **HTTPS Enforcement:** Serves strictly over secure HTTPS on the InfinityFree host.
- **Tabnabbing Protection:** All external links feature `rel="noopener noreferrer"`.
- **Zero Exposed Secrets:** Source code contains no credentials, private phone numbers, home addresses, or secret API keys.