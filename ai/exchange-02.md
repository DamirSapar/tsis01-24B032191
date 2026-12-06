id: 2
date: 2026-12-05
tool: Gemini
model: Gemini 2.5 Pro
stage: design

## Prompt summary
Проектирование архитектуры сайта, wireframes (Desktop/Mobile) и генерирование Mermaid UML-диаграмм карты сайта и последовательности.

## Exact prompt
Сформируй спецификацию дизайна docs/03_design.md, а также файлы Mermaid-диаграмм docs/diagrams/sitemap.mmd и docs/diagrams/architecture.mmd.

## Complete response
Сгенерирована структура sitemap.mmd, отражающая связь одностраничного сайта с кнопками переключения языков, и sequence-диаграмма architecture.mmd, описывающая работу функции setLanguage(lang).

## Output used
Исходники `.mmd` сохранены в папке `docs/diagrams/`, а текстовый раздел дизайна вставлен в `docs/03_design.md`.

## Problems found
Изначальное предложение использовать тяжелые SPA-фреймворки (React) не подходило под условия развертывания на бесплатном субдомене InfinityFree.

## Changes made
Принято архитектурное решение использовать Vanilla JS с вшитым client-side JSON словарем перевода.

## Verification sources
- docs/diagrams/sitemap.mmd
- docs/diagrams/architecture.mmd
- docs/03_design.md