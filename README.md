# Чат-бот поддержки

Веб-приложение «Чат-бот поддержки»: пользователь регистрируется, создаёт сессию диалога
и общается с ботом по HTTP или через WebSocket. Бот отвечает по ключевым словам и
шаблонам регулярных выражений, для остальных вопросов есть ответ по умолчанию.
Все сообщения (пользователя и бота) сохраняются в базе данных.

Стек: Python 3.12+, FastAPI, SQLAlchemy 2 (async), Alembic, Pydantic v2, PyJWT, bcrypt,
SQLite (через aiosqlite), pytest.

## Структура проекта

```
support-chatbot/
├── app/
│   ├── main.py              # точка входа FastAPI, обработчики ошибок, логирование запросов
│   ├── config.py            # настройки из переменных окружения / .env
│   ├── database.py          # async-движок, сессии, базовый класс моделей
│   ├── models.py            # User, ChatSession (таблица sessions), Message
│   ├── schemas.py           # Pydantic-схемы запросов и ответов
│   ├── security.py          # bcrypt-хэш паролей, выпуск и проверка JWT
│   ├── deps.py              # зависимости: сессия БД, текущий пользователь
│   ├── exceptions.py        # доменные исключения с HTTP-статусами
│   ├── logging_config.py    # настройка логирования
│   ├── routers/
│   │   ├── auth.py          # POST /auth/register, POST /auth/login
│   │   ├── chat.py          # POST /chat/session, POST /chat/message, GET /chat/history/{id}
│   │   └── ws.py            # WebSocket /ws/chat
│   └── services/
│       ├── auth.py          # регистрация и проверка пароля
│       ├── chat.py          # сессии, сохранение пары сообщений, история
│       └── bot.py           # правила бота (ключевые слова / шаблоны)
├── migrations/              # Alembic: env.py и версии миграций
├── tests/                   # pytest: фикстуры с временной БД, тесты API, WebSocket, бота
├── alembic.ini
├── requirements.txt
└── .env.example
```

## Установка зависимостей

Нужен Python 3.12 или новее.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Настройка

Скопируйте пример конфигурации и задайте секретный ключ для JWT:

```bash
cp .env.example .env
```

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `DATABASE_URL` | `sqlite+aiosqlite:///./chatbot.db` | строка подключения к БД |
| `JWT_SECRET` | `change-me-in-production` | ключ подписи JWT, **обязательно поменять** |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | срок жизни токена |
| `LOG_LEVEL` | `INFO` | уровень логирования |

## Миграции

База данных создаётся только через Alembic. Команды выполняются из корня проекта:

```bash
alembic upgrade head        # применить все миграции
alembic current             # показать текущую версию
alembic downgrade base      # откатить все миграции
```

Новые изменения моделей оформляются так:

```bash
alembic revision --autogenerate -m "описание изменения"
alembic upgrade head
```

## Запуск

```bash
uvicorn app.main:app --reload
```

После запуска:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc
- Проверка работоспособности: http://127.0.0.1:8000/health

В Swagger UI нажмите **Authorize** и вставьте токен, полученный в `/auth/login`,
чтобы вызывать защищённые эндпоинты.

## Тесты

```bash
pytest -q
```

Тесты используют отдельную временную SQLite-базу в системной папке, которая создаётся
на время запуска. Рабочая база `chatbot.db` не затрагивается. Фикстура `client`
пересоздаёт схему перед каждым тестом.

## Примеры запросов

Примеры для `curl`. Для Windows PowerShell замените `\` на обратный апостроф или пишите в одну строку.

**1. Регистрация**

```bash
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "secret123"}'
```

Ответ `201`: `{"id": 1, "username": "alice"}`

**2. Вход и получение токена**

```bash
curl -X POST http://127.0.0.1:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "secret123"}'
```

Ответ `200`: `{"access_token": "eyJ...", "token_type": "bearer"}`

Дальше сохраните токен в переменную:

```bash
TOKEN="eyJ...вставьте_токен..."
```

**3. Создание сессии**

```bash
curl -X POST http://127.0.0.1:8000/chat/session \
  -H "Authorization: Bearer $TOKEN"
```

Ответ `201`: `{"id": "3f2b8c1e-...", "created_at": "..."}`

**4. Отправка сообщения**

```bash
SESSION_ID="3f2b8c1e-...вставьте_id..."
curl -X POST http://127.0.0.1:8000/chat/message \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"session_id\": \"$SESSION_ID\", \"text\": \"Как узнать статус заказа?\"}"
```

Ответ `200` содержит `user_message` и `bot_message`. Оба сообщения сохранены в БД.

**5. История диалога**

```bash
curl http://127.0.0.1:8000/chat/history/$SESSION_ID \
  -H "Authorization: Bearer $TOKEN"
```

### WebSocket `/ws/chat`

Подключение с параметрами в query-строке, токен и ID сессии проверяются до принятия соединения:

```
ws://127.0.0.1:8000/ws/chat?token=<JWT>&session_id=<UUID>
```

Клиент отправляет JSON:

```json
{"text": "Какие способы оплаты?"}
```

Сервер отвечает:

```json
{
  "type": "message",
  "user_message": {"id": 3, "sender": "user", "text": "Какие способы оплаты?", "created_at": "..."},
  "bot_message":  {"id": 4, "sender": "bot",  "text": "Принимаем банковские карты, СБП ...", "created_at": "..."}
}
```

При ошибке сообщения (например, пустой текст) соединение не закрывается, сервер присылает
`{"type": "error", "detail": "..."}`. Неверный токен или чужая сессия закрывают соединение с кодом `1008`.

## Коды ошибок

| Код | Когда |
|---|---|
| `401` | нет токена, токен недействителен или истёк, неверный логин или пароль |
| `404` | сессия не существует или принадлежит другому пользователю |
| `409` | имя пользователя уже занято |
| `422` | пустой текст, слишком длинная строка, некорректный формат `session_id` |

## Логика бота

Правила из `app/services/bot.py` проверяются по порядку, первое совпадение задаёт ответ.
Темы: приветствие, благодарность, прощание, помощь, отмена заказа, возврат, оплата,
доставка, контакты, статус заказа. Если ничего не подошло, возвращается ответ по умолчанию.
Чтобы добавить тему, допишите правило в список `RULES`.
