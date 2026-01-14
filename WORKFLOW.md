# AI Development Workflow

## Методология

Spec-driven development с изолированными AI-агентами.

## Этапы

### Этап 1: Проектирование (10-15 мин)

```
/init [название]     → Структура + документация
/why [идея]         → Уточнение концепции
/spec               → SPEC.md с Gherkin-сценариями
```

**Результат**: SPEC.md — контракт поведения

### Этап 2: Реализация (30-60 мин)

```
/mvp                → Код по SPEC.md
/tests              → Unit-тесты с assertions
/commit             → Атомарные коммиты
```

**Результат**: Работающий код + тесты

### Этап 3: Стабилизация (20-30 мин)

```
[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]
/tester             → Black-box тест → Issues

[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]
/fixer              → Исправления

[ЗАКРЫТЬ СЕССИЮ, ОТКРЫТЬ НОВУЮ]
/verify             → Проверка фиксов
```

**Результат**: 0 открытых багов

### Этап 4: Релиз

```
/security           → Аудит безопасности
/release v1.0       → Тег + CHANGELOG
```

## Коммиты

| Type | Описание |
|------|----------|
| init | Начальная структура |
| feat | Новый функционал |
| fix | Исправление бага |
| test | Тесты |
| docs | Документация |
| refactor | Рефакторинг |

## Пример истории коммитов

```
init: project structure with documentation
feat: implement basic calculation (scenario #1)
test: add tests for basic calculation
feat: implement input validation (scenario #2)
test: add edge case tests
fix: handle empty input (#1)
docs: update CHANGELOG
release: v1.0.0
```
