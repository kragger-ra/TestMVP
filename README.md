# Project

> [Краткое описание — заполнится после /why]

## Статус

🚧 В разработке

## Quick Start

```bash
# Docker (рекомендуется)
cd dist && docker-compose up

# Или напрямую
cd src && python main.py
```

## Структура проекта

```
├── src/           # Исходный код
├── tests/         # Unit-тесты
├── dist/          # Docker-конфигурация
├── SPEC.md        # BDD-спецификация (Gherkin)
├── CLAUDE.md      # Инструкции для AI-агента
├── AGENTS.md      # Роли агентов и изоляция
├── WORKFLOW.md    # Методология AI-разработки
├── SESSION.md     # Чеклист текущей сессии
└── CHANGELOG.md   # История изменений
```

## Для проверяющих

Ключевые файлы для оценки AI-методологии:
- `WORKFLOW.md` — полный процесс разработки с AI
- `AGENTS.md` — изоляция ролей (coder/tester/fixer)
- `CHANGELOG.md` — эволюция проекта
- `SESSION.md` — состояние текущей сессии
- `tests/` — unit-тесты с assertions

## Лицензия

MIT
