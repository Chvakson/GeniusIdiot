# GeniusIdiot

Игра-тест «Гений / идиот»: отвечаешь на вопросы → получаешь «диагноз» по числу верных ответов.

<!-- ![GeniusIdiot](docs/screenshot.png) -->

> 📷 **Скриншоты:** картинок в репо нет. Имеет смысл положить:
> - `docs/console.png` — меню консоли  
> - `docs/winforms.png` — окно теста (с таймером 10 сек)  
> и раскомментировать/добавить `![](...)` здесь.

## Состав

| Проект | Назначение |
| --- | --- |
| `GeniyIdiotCommon` | Вопросы, пользователи, результаты, диагнозы, файлы |
| `GeniyIdiotConsoleApp` | Консольное меню: тест, CRUD вопросов, таблица результатов |
| `GeniyIdiotWinFormsApp` | WinForms UI; на ответ **10 секунд** |

## Стек

- .NET 6 (`net6.0` / `net6.0-windows`)
- `GeniyIdiot.sln`

## Запуск

Консоль:

```bash
dotnet run --project GeniyIdiotConsoleApp/GeniusIdiotConsoleApp.csproj
```

WinForms (Windows):

```bash
dotnet run --project GeniyIdiotWinFormsApp/GeniyIdiotWinFormsApp.csproj
```
