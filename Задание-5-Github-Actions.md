## Непрерывная интеграция (Задание 5)

GitHub Actions выполняет:
1. Проверку целостности БД
2. Подсчёт таблиц
3. Тестовые запросы

```yaml
# Файл: .github/workflows/db-check.yml
name: Database CI
on: [push, pull_request]
jobs:
  db-integrity-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: sudo apt-get install -y sqlite3
      - run: sqlite3 database/tourism_bureau.db "PRAGMA foreign_key_check;"
```