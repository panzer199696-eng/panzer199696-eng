# Даниил

Я инженер ПТО. Пишу программы для задач, с которыми сталкиваюсь на стройке. Собираю закупки с разных площадок, ищу договорённости в записях разговоров и проектирую детали для 3D-печати.

## Проекты

### [УЗЕЛ](https://github.com/panzer199696-eng/uzel) · от записи до поручения

Кулон пишет звук, телефон передаёт его на ПК, а локальные модели расшифровывают разговор и находят поручения. У каждой задачи можно проверить исполнителя, срок и исходную фразу. Например, короткий ответ «Хорошо, в пятницу» не должен создавать вторую задачу с тем же сроком.

[Установка](https://github.com/panzer199696-eng/uzel/blob/main/README.ru.md) · [Сравнение голоса](https://github.com/panzer199696-eng/uzel/blob/main/docs/voice.md) · [Android](https://github.com/panzer199696-eng/uzel/tree/main/bridge/android) · [Сборка кулона](https://github.com/panzer199696-eng/uzel/blob/main/docs/09-сборка-кулона.md)

### [Tenders Parser Open](https://github.com/panzer199696-eng/tenders-parser-open) · закупки без дублей

Парсер собирает лоты в SQLite, объединяет повторы и показывает, с каких площадок пришли неполные данные. Отраслевые правила помогают отличить шаровой кран от мостового. Это можно проверить на примерах без подключения к площадкам.

[Справочник](https://github.com/panzer199696-eng/tenders-parser-open/blob/main/defaults/nomenclature.json) · [Примеры классификации](https://github.com/panzer199696-eng/tenders-parser-open/blob/main/tests/test_nomenclature_example_cases.py)

### [AI 3D-Print Kit](https://github.com/panzer199696-eng/ai-3d-print-kit) · от размеров до STL

ИИ-агент строит параметрическую модель на Python. Валидатор проверяет сетку и размеры относительно стола принтера. В примере с женевским механизмом отдельный расчёт проверяет зазоры между подвижными деталями.

[Инструкция на русском](https://github.com/panzer199696-eng/ai-3d-print-kit/blob/main/README.ru.md) · [Механизм из трёх деталей](https://github.com/panzer199696-eng/ai-3d-print-kit/tree/main/examples/geneva-maltese)

## Инструменты

- **Обработка речи и поиск** · faster-whisper, GigaAM, Ollama, Qdrant, MCP
- **Приложения** · Python, Kotlin, FastAPI, Flask, SQLite, Playwright, Godot
- **Электроника и CAD** · nRF52840, Zephyr, build123d
- **Разработка с ИИ** · Codex, Claude Code
