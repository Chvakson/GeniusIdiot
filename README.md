# GeniusIdiot

Игра-тест «Гений / идиот»: отвечаешь на вопросы, по числу верных ответов получаешь «диагноз».

Два клиента и общая библиотека:

| Проект | Назначение |
| --- | --- |
| `GeniyIdiotCommon` | Вопросы, пользователи, результаты, диагнозы, файловое хранилище |
| `GeniyIdiotConsoleApp` | Консольное меню: тест, добавить/удалить вопрос, таблица результатов |
| `GeniyIdiotWinFormsApp` | WinForms UI; на ответ даётся **10 секунд** |

## Стек

- .NET 6 (`net6.0` / `net6.0-windows`)
- `GeniyIdiot.sln`

## Запуск

Консоль (кроссплатформенно):

```bash
dotnet run --project GeniyIdiotConsoleApp/GeniusIdiotConsoleApp.csproj
```

WinForms (только Windows):

```bash
dotnet run --project GeniyIdiotWinFormsApp/GeniyIdiotWinFormsApp.csproj
```
