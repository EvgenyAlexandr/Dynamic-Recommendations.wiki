# Инструкция по развертыванию

## Требования
- JDK 17
- PostgreSQL 14+

## Переменные среды

### Linux / MacOS
```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/recommendations_db
export SPRING_DATASOURCE_USERNAME=user_Recommend_db
export SPRING_DATASOURCE_PASSWORD=123456
export TELEGRAM_BOT_TOKEN=ваш_токен_от_BotFather
export TELEGRAM_BOT_NAME=Dynamic_Recommendations_Bot