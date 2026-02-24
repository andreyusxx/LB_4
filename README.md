# REPORT.md: Code Review — BadStoreApp.java

## 🕵️‍♂️ Результати аналізу коду (Code Detective)

Нижче наведено перелік знайдених проблем у файлі `BadStoreApp.java`, класифікованих за категоріями згідно з вимогами лабораторної роботи.

| # | Категорія | Де (файл/рядок) | Проблема | Чому це погано | Як виправити |
|---|------------|----------------|----------|----------------|--------------|
| 1 | Security | DB_PASS | Hardcoded credentials | Витік доступів | Використати env variables |
| 2 | Security | login() | SQL Injection | Можливий злам БД | PreparedStatement |
| 3 | Security | main() | Логується пароль | Витік секретів | Прибрати пароль з логів |
| 4 | Correctness | buildReport() | Off-by-one | IndexOutOfBounds | i < lines.size() |
| 5 | Maintainability | query() | Не закривається Connection | Витік ресурсів | try-with-resources |
| 6 | Architecture | BadStoreApp | God class | Порушення SRP | Розділити на шари |

## Висновок

Найкритичніші проблеми — Security (SQL Injection, логування паролів, hardcoded credentials).
EOF
