# Task 08: Deployment and Launch Evidence

## 1. Hosting Environment & Setup
- **Hosting Provider:** InfinityFree Free Web Hosting
- **Subdomain:** `https://tsis01-24B032191.freedev.app`
- **Protocol:** Enforced HTTPS with SSL certificate
- **Target Directory:** `/htdocs`

## 2. Deployment Steps Executed
1. Created free hosting account on InfinityFree dashboard and configured free subdomain.
2. Accessed InfinityFree Online File Manager (`https://filemanager.ai/`).
3. Navigated to the root web folder `/htdocs`.
4. Uploaded `src/index.html` containing static semantic markup, Tailwind CSS CDN link, and client-side i18n JavaScript logic.
5. Verified domain resolution over HTTPS and confirmed zero 404 missing asset errors.

## 3. Post-Deployment Verification Checklist
- [x] Website resolves over secure HTTPS protocol (`https://...`).
- [x] Kazakh, Russian, and English language switching works correctly (`data-testid="lang-kk"`, `"lang-ru"`, `"lang-en"`).
- [x] Layout adapts fluidly on desktop and mobile viewports (375px) with zero horizontal scrollbar.
- [x] All 8 required sections (`data-section`) are present and rendered.
- [x] External project links open safely in a new browser tab (`target="_blank" rel="noopener noreferrer"`).

## 4. Known Hosting Limitations
- Hosting relies on a free shared server IP on InfinityFree.
- Uses a client-side JSON dictionary for dynamic language switching to maintain high performance without database dependencies.