# SOP: Экспертный цикл NotebookLM (Master Guide)

Это главная директива для Ultimate Hub, описывающая как превратить "тему" в "экспертный продукт".

## Шаг 1: Поглощение (Data Ingestion)
1. **Определить источник**:
   - YouTube? -> `yt-to-notebooklm`.
   - Web Search? -> `research_start (mode: deep)`.
   - Документы? -> `notebook_add_text` или `add_drive`.
2. **Результат**: Блокнот наполнен качественными источниками.

## Шаг 2: Анализ и Дизайн (Intelligence)
1. **Сбор фактов**: Использовать `notebook_query` на русском языке.
   - Выделить тезисы для 10 слайдов.
   - Подготовить "Текст спикера" (Storytelling).
   - Извлечь данные для таблиц и сравнений.
2. **NBP-Design**: Сформировать промпты для слайдов на английском языке (Apple Keynote Style).

## Шаг 3: Производство (Studio Production)
1. **Презентация**: `slide_deck_create` (language: ru, format: detailed_deck).
2. **Аудио/Видео**: По запросу пользователя запустить `audio_overview_create` или `video_overview_create`.
3. **Мониторинг**: Опрашивать `studio_status` до появления ссылок.

## Шаг 4: Контроль качества (Verification)
- Соответствие языковому стандарту (Весь текст на русском).
- Проверка ссылок на источники (Source Integrity).
- Создание финального `walkthrough.md`.
