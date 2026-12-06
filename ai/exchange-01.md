id: 1
date: 2026-12-05
tool: Gemini
model: Gemini 2.5 Pro
stage: planning

## Prompt summary
Анализ официального руководства TSIS #01, формализация границ проекта, SRS-требований (FR/NFR) и формирование CSV-бэклога.

## Exact prompt
Что тут надо сделать? [Прикреплен PDF-файл Lesson 14 - Software Engineering - TSIS 01.pdf]

## Complete response
В представленном документе содержится задание TSIS #01... Сформирована базовая спецификация требований: 8 функциональных требований (FR-01..FR-08), 6 нефункциональных требований (NFR-01..NFR-06) и 6 пользовательских историй (US-01..US-06) с критериями приемки (AC-01..AC-06).

## Output used
Текстовые формулировки были использованы для создания файлов `docs/01_requirements.md` и `docs/requirements.csv`.

## Problems found
На этапе анализа исходной методички не учитывались конкретные HTML-маркеры для автопроверки скриптами препода.

## Changes made
После предоставления дополнительного руководства `TSIS #01 Submission Guide 1.pdf` требования были дополнены обязательными маркерами `data-testid` и `data-section`.

## Verification sources
- TSIS #01 Assignment Specification & Submission Guide
- docs/requirements.csv