# Архитектура приложения

## Component Diagram

```mermaid
graph TD
    TG[Telegram Bot API] --> Bot[Telegram Bot]
    REST[REST Controllers] --> RS[RecommendationService]
    Bot --> RS
    RS --> DRS[DynamicRuleService]
    DRS --> UDR[UserDataRepository с кешем]
    UDR --> H2[(H2 Database)]
    RS --> RR[RuleRepository]
    RR --> PG[(PostgreSQL)]
```

## Activity Diagram

```mermaid
flowchart TD
    Start([Начало]) --> Input[Получен userId]
    Input --> Static[Проверить статические правила]
    Static --> Dynamic[Загрузить динамические правила]
    Dynamic --> Eval{Для каждого правила}
    Eval -->|Выполнено| Increment[Инкремент статистики]
    Increment --> Add[Добавить рекомендацию]
    Add --> Eval
    Eval -->|Нет правил| Return[Вернуть результат]
    Return --> Stop([Конец])
```