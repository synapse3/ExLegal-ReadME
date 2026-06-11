# ExLegal — биржа юридических услуг

MVP юридического маркетплейса: публикация заявок заказчиками, отклики юристов, выбор исполнителя, real-time чат и уведомления, админ-панель.

## Демо

| | |
|---|---|
| **Сайт** | [http://a8fad83d1337.vps.myjino.ru/](http://a8fad83d1337.vps.myjino.ru/) |
| **API** | `/api` |
| **OpenAPI (Swagger)** | `/api/documentation` |
| **Отчёт покрытия тестами** | `/reports/coverage/index.html` |

---

## Что реализовано

### Заявки (маркетплейс)

- Каталог активных и архивных заявок с фильтрами по категории и поиску по тексту.
- Публичный просмотр карточки заявки (гости и авторизованные пользователи).
- Создание заявки заказчиком: категория, город, заголовок, описание, телефон, формат работы, бюджет.
- Редактирование своей заявки заказчиком (пока заявка не закрыта).
- Жизненный цикл: `active` → выбор юриста → `in_progress` → завершение работы юристом → подтверждение заказчиком → `closed`.
- Вкладки **Активные / Архив** в каталоге.

### Отклики и выбор юриста

- Юрист оставляет отклик (текст, цена) на активную заявку; повторный отклик запрещён.
- Заказчик просматривает отклики и выбирает юриста — после этого открывается чат только между заказчиком и выбранным юристом.

### Чат и WebSocket (мгновенные сообщения)

- Приватный чат в контексте заявки (`chat.{requestId}`).
- Доставка сообщений в реальном времени через **Laravel Reverb** + **Laravel Echo** (протокол Pusher).
- События: `ChatMessageSent`, `BidCreated`, `UserNotificationCreated` — канал `users.{userId}` для уведомлений.
- Звуковое оповещение о новых сообщениях и событиях.
- Список чатов с вкладками **Активные / Архив**; доступ к истории после закрытия заявки для участников.
- Fallback: опрос API каждые 4 с, если WebSocket недоступен.

### Уведомления

- In-app уведомления (новый отклик, события по заявкам).
- Счётчики непрочитанных в шапке сайта; обновление по WebSocket и периодический poll.

### Админ-панель

- **Заявки** — список всех заявок, просмотр и редактирование (статус, категория, поля заявки).
- **Отклики** — список и редактирование статуса отклика.
- **Пользователи** — список, просмотр и редактирование (роль, профиль).
- **Категории услуг** — CRUD, сортировка, загрузка иконки (PNG/SVG).
- Дашборд со сводной статистикой.

### Прочее

- Регистрация и вход (Sanctum Bearer-токены).
- Профиль пользователя.
- Гостевой просмотр каталога; модальное окно авторизации при необходимости действия.
- Адаптивная вёрстка (desktop + mobile): бургер-меню, offcanvas-навигация.
- REST API с OpenAPI-документацией (l5-swagger).

---

## Технологический стек

| Слой | Технологии |
|------|------------|
| **Backend** | PHP 8.4, Laravel 13, Sanctum, PostgreSQL, Redis |
| **Real-time** | Laravel Reverb, Laravel Echo, pusher-js |
| **Frontend** | Vue 3.5, Vue Router, Vite 8, Bootstrap 5.3, Axios |
| **API docs** | OpenAPI 3 (darkaonline/l5-swagger) |
| **Локальная разработка** | Laravel Sail (Docker): PHP 8.4, PostgreSQL 18, Redis, Mailpit |
| **Продакшен** | VPS (Ubuntu 24.04), Nginx, PHP-FPM, Supervisor (Reverb + queue worker) |

---

## Архитектура

### Обзор

Одностраничное приложение (SPA) на Vue 3 обращается к REST API Laravel. Аутентификация — Bearer-токены Sanctum. События `BidCreated`, `ChatMessageSent` и `UserNotificationCreated` транслируются через Laravel Reverb в приватные каналы.

```
┌─────────────┐     HTTP/REST      ┌──────────────┐     SQL      ┌────────────┐
│  Vue 3 SPA  │ ─────────────────► │ Laravel API  │ ───────────► │ PostgreSQL │
└──────┬──────┘                    └──────┬───────┘              └────────────┘
       │ WebSocket (Echo)                 │
       │  ws://домен/app/...              ├──► Redis (cache, queue, sessions)
       └────────────────────────────────►│ Reverb :8080 (Supervisor)
                                          └──► nginx proxy /app → Reverb
```

### Потоки данных

**Создание заявки:** Vue → `POST /api/requests` → PostgreSQL → отображение в ленте `GET /api/requests/feed`.

**Отклик юриста:** Vue → `POST /api/requests/{id}/bids` → событие `BidCreated` → Reverb → канал `users.{clientId}` → обновление счётчиков и уведомлений в SPA.

**Чат:** Vue → `POST /api/requests/{id}/messages` → `ChatMessageSent` → Reverb → канал `chat.{requestId}` → мгновенное появление сообщения у второго участника.

**Админка:** отдельные маршруты `/api/admin/*`, middleware `role:admin`.

### Структура backend

```
app/
  Enums/UserRole.php              # client | lawyer | admin
  Events/                         # BidCreated, ChatMessageSent, UserNotificationCreated
  Http/Controllers/Api/           # Auth, LegalRequest, Bid, Chat, Notification, Admin/*
  Http/Middleware/                # LogApiRequests, EnsureUserRole, OptionalSanctumAuth
  Http/Requests/                  # валидация входных данных
  Models/                         # User, LegalRequest, Bid, ChatMessage, LegalCategory, …
  Support/LegalRequestAccess.php  # правила доступа к заявкам и чату
routes/
  api.php                         # REST API
  channels.php                    # авторизация private-каналов Reverb
  web.php                         # SPA fallback (Vue Router)
```

### Структура frontend

```
resources/js/
  pages/client/       # создание и редактирование заявок, отклики
  pages/lawyer/       # отклики, мои предложения
  pages/admin/        # заявки, отклики, пользователи, категории
  composables/        # useChatChannel, useHeaderBadges
  echo.js             # подключение Laravel Echo к Reverb
```

### Приватные каналы WebSocket

| Канал | Кто подписывается | События |
|-------|-------------------|---------|
| `users.{userId}` | владелец аккаунта | `bid.created`, `notification.created` |
| `chat.{requestId}` | заказчик и выбранный юрист | `chat.message` |

Авторизация каналов: `routes/channels.php` + `POST /broadcasting/auth` (Sanctum).

### Безопасность

- Пароли хешируются (bcrypt).
- API защищён `auth:sanctum`; гостевой доступ только к публичным эндпоинтам.
- Ролевой доступ: middleware `role:client` / `role:lawyer` / `role:admin`.
- Чат доступен только заказчику и выбранному юристу (`LegalRequestAccess`).
- Логирование API: middleware `LogApiRequests` → `storage/logs/api.log`.

---

## Схема базы данных

### Основные таблицы

**users** — пользователи (`client`, `lawyer`, `admin`). Поля профиля: phone, city, company, about.

**legal_categories** — категории услуг (name, slug, icon, icon_path, sort_order).

**legal_requests** — заявки заказчиков.

| Поле | Назначение |
|------|------------|
| client_id | автор заявки |
| category_id | категория услуги |
| selected_lawyer_id | выбранный юрист (после отклика) |
| title, description | содержание |
| status | `active`, `in_progress`, `closed` |
| city, contact_phone, budget, deadline_at, work_format | детали задачи |

**bids** — отклики юристов (message, price, status). Уникальность: один отклик юриста на заявку.

**chat_messages** — сообщения чата (legal_request_id, sender_id, body).

**user_notifications** — in-app уведомления (type, title, message, read_at).

**chat_read_states** — отметки прочтения чата (user_id, legal_request_id, last_read_at).

**personal_access_tokens** — токены Sanctum.

### ER-диаграмма

```mermaid
erDiagram
    users ||--o{ legal_requests : creates
    users ||--o{ bids : submits
    legal_requests ||--o{ bids : receives
    legal_requests }o--|| users : selected_lawyer
    legal_categories ||--o{ legal_requests : categorizes
    legal_requests ||--o{ chat_messages : contains
    users ||--o{ chat_messages : sends
    users ||--o{ user_notifications : receives
```

### Индексы

- `legal_requests (status, created_at)` — быстрая лента активных заявок.
- `chat_messages (legal_request_id, created_at)` — история чата.
- `user_notifications (user_id, read_at)` — непрочитанные уведомления.

---

## Наблюдаемость (мониторинг и алерты)

### Реализовано в MVP

| Компонент | Назначение |
|-----------|------------|
| **Health-check** `GET /up` | Проверка доступности приложения |
| **Middleware `LogApiRequests`** | Лог API: метод, путь, user_id, статус, duration_ms |
| **Supervisor** | Автозапуск `reverb:start` и `queue:work` |
| **Production** | OPcache, config/route/view cache, Redis |

### Метрики и пороги алертов

| Метрика | Алерт | Зачем |
|---------|-------|-------|
| `http_request_duration_seconds` p95 API | > 500 ms | деградация UX ленты и чата |
| `api_errors_total` 5xx | > 1% RPS | сбои backend |
| `pgsql_connections_active` | > 80% max | риск исчерпания пула БД |
| `redis_memory_used_bytes` | > 85% | cache/queue/reverb |
| `reverb_connections` | аномальный рост | утечки WS или атака |
| `queue_jobs_failed` | > 0 за 5 мин | фоновые задачи |
| Supervisor: reverb / queue | ≠ RUNNING | падение real-time |
| Uptime `/up` | 2 проверки ≠ 200 | недоступность сайта |

### Логи и трейсинг (roadmap)

- Структурированные JSON-логи канала `api` → Loki / ELK.
- OpenTelemetry `trace_id` в middleware для сквозной трассировки HTTP → broadcast → DB.
- **SLO:** availability 99.9%, error budget на деплой.

### Горизонтальное масштабирование (roadmap)

1. **API** — несколько stateless-инстансов Laravel за load balancer.
2. **PostgreSQL** — read replicas для ленты; PgBouncer.
3. **Redis** — кластер для Reverb, cache, очередей.
4. **Reverb** — несколько нод + Redis pub/sub.
5. **Очереди** — Laravel Horizon для workers.

### Кэширование (roadmap)

- Лента заявок: `Cache::remember`, TTL 30–60 с, инвалидация при новой заявке.
- Карточка заявки и счётчик откликов — отдельные ключи Redis.

### Безопасность на масштабе

- Rate limiting (`throttle`) на login и создание заявок.
- WAF перед балансировщиком.
- Ротация Sanctum-токенов.

---

## Тестирование

Запуск (локально через Sail):

```bash
./vendor/bin/sail artisan test
```

С отчётом о покрытии:

```bash
./vendor/bin/sail artisan test --coverage-html storage/reports/coverage
```

Отчёт: `storage/reports/coverage/index.html` (на демо-сервере — `/reports/coverage/index.html`).

### Статистика

- **~40 автоматических тестов** (PHPUnit 12)
- **Feature-тесты** — HTTP API, роли, бизнес-сценарии
- **Unit-тесты** — enum ролей (`UserRole`)

### Feature-тесты

| Файл | Что проверяет |
|------|----------------|
| `ApiAuthenticationTest` | 401 JSON для неавторизованных API-запросов |
| `PublicAccessTest` | Гостевой доступ к категориям, ленте и карточке заявки |
| `LegalRequestTest` | Создание заявки, права ролей, лента, архив |
| `RequestFeedTest` | Пагинация ленты, поиск |
| `ClientUpdateRequestTest` | Редактирование заявки заказчиком, запрет для чужих/закрытых |
| `BidTest` | Отклик юриста, просмотр откликов, запрет дубликата |
| `LawyerBidTest` | Свой отклик на карточке, список своих откликов |
| `SelectLawyerTest` | Выбор юриста, открытие чата, доступ после закрытия |
| `RequestCompletionTest` | Завершение работы юристом, подтверждение заказчиком |
| `RequestShowAuthTest` | Доступ к заявке по ролям и токену |
| `RequestShowMarketplaceTest` | Просмотр чужих активных заявок |
| `ChatConversationTest` | Список чатов client/lawyer, доступ до/после выбора юриста |
| `NotificationTest` | Уведомление при отклике, endpoint счётчиков |
| `BroadcastAuthTest` | Sanctum на `/broadcasting/auth` |
| `AdminAccessTest` | Доступ admin к API, запрет client, редактирование заявки |
| `ProfileTest` | Просмотр и обновление профиля |

### Unit-тесты

| Файл | Что проверяет |
|------|----------------|
| `UserRoleTest` | Метки и enum ролей (`client`, `lawyer`, `admin`) |

Покрытие сфокусировано на **API и бизнес-правилах**; E2E браузерные тесты не входят в scope MVP.

---

## Быстрый старт (разработка)

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev
```

WebSocket (отдельный терминал):

```bash
./vendor/bin/sail artisan reverb:start
```

Открыть: [http://localhost](http://localhost)

---

## Деплой (кратко)

Продакшен без Docker: Ubuntu, Nginx, PHP 8.4-FPM, PostgreSQL, Redis, Supervisor (Reverb + queue). WebSocket проксируется через nginx (`location /app` → `127.0.0.1:8080`).

```bash
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
```

---

## Лицензия

MIT (Laravel framework). Проект выполнен в рамках тестового задания ExLegal.
