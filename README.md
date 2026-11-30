<p align="center">
  <img src="static/icons/logo.svg" width="80" height="80" alt="">
</p>

# LMS Redesign

Учебный проект по редизайну Moodle для Astana IT University. Студент может открыть расписание, найти аудиторию на карте кампуса, отметиться на занятии и сдать работу по ссылке. Преподаватель видит сдачи и выставляет баллы, а Registrar Office управляет курсами и расписанием.

**Стек** · Python 3.10+ · Flask · PostgreSQL · HTML, CSS и JavaScript без сборки

## Демо за минуту

Для знакомства с интерфейсом достаточно Python и Flask. Выполните в корне проекта команды для вашей системы.

**Windows · PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install flask
.\.venv\Scripts\python tools/mock_server.py . 5000
```

**macOS и Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install flask
.venv/bin/python tools/mock_server.py . 5000
```

Откройте [LMS на localhost](http://127.0.0.1:5000). Демо-сервер использует тестовые данные в памяти и принимает любой пароль. Выберите роль по адресу входа.

| Роль | Демо-логин | Что посмотреть |
| --- | --- | --- |
| Студент | `260002@astanait.edu.kz` | Расписание, задания, оценки и карта кампуса |
| Преподаватель | `teacher@astanait.edu.kz` | Материалы курса, сданные работы и журнал оценок |
| Администратор | `admin@astanait.edu.kz` | Управление курсами, расписанием и объявлениями |

## Запуск с PostgreSQL

Для работы с постоянными данными установите PostgreSQL и создайте пустую базу `lms_db`. При первом запуске приложение создаст таблицы и заполнит их демо-данными. Если демо-сервер уже запущен, остановите его сочетанием `Ctrl+C`, чтобы освободить порт 5000.

Команды ниже используют виртуальное окружение из предыдущего раздела. В строке подключения замените `YOUR_PASSWORD` паролем локального пользователя PostgreSQL.

**Windows · PowerShell**

```powershell
$env:DATABASE_URL = "postgresql://postgres:YOUR_PASSWORD@localhost:5432/lms_db"
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python app_postgresql.py
```

**macOS и Linux**

```bash
export DATABASE_URL='postgresql://postgres:YOUR_PASSWORD@localhost:5432/lms_db'
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app_postgresql.py
```

Откройте [LMS на localhost](http://127.0.0.1:5000) и используйте один из логинов выше. Начальный пароль демо-аккаунтов — `Lms#2026demo`. Чтобы задать свой, установите переменную `DEMO_PASSWORD` до первого запуска на пустой базе.

## Документация

| Раздел | Что внутри |
| --- | --- |
| [Устройство проекта](docs/PROJECT.md) | Структура репозитория, роли, API, схема базы и настройки сервера |
| [Посещаемость](CHECKIN.md) | Отметка на занятии по NFC и QR, симулятор считывателя |
| [Материалы курсов](MATERIALS.md) | Ссылки на видео и учебные ресурсы |
| [Сдача заданий](SUBMISSIONS.md) | Отправка работы по ссылке и просмотр сдач |
| [Журнал оценок](GRADES.md) | Выставление баллов и просмотр результатов |

## Проверка

Из корня проекта запустите тесты интерпретатором окружения с установленными зависимостями. В macOS и Linux используйте `.venv/bin/python`.

```powershell
.\.venv\Scripts\python -m unittest discover -s tools -p "test_*.py"
```
