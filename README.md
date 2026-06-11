# ExLegal — биржа юридических услуг

MVP юридического маркетплейса: публикация заявок заказчиками, отклики юристов, выбор исполнителя, real-time чат и уведомления, админ-панель.

## Демо

| | |
|---|---|
| **Продакшен** | [http://exlegal.synapsepro.ru/](http://exlegal.synapsepro.ru/) |
| **Резервный URL** | [http://a8fad83d1337.vps.myjino.ru/](http://a8fad83d1337.vps.myjino.ru/) |
| **API** | `/api` |
| **OpenAPI (Swagger)** | `/api/documentation` |
| **Отчёт покрытия тестами** | `/reports/coverage/index.html` |

После `migrate --seed` доступны демо-аккаунты:

| Роль | Email | Пароль |
|------|-------|--------|
| Заказчик | `client@exlegal.test` | `password` |
| Юрист | `lawyer@exlegal.test` | `password` |
| Администратор | `admin@exlegal.test` | `password` |

Админ-панель: `/admin/requests` (только роль `admin`).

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

SPA на Vue 3 обращается к REST API Laravel. Аутентификация — Bearer-токены Sanctum. Broadcasting — приватные каналы через Reverb.

```
┌─────────────┐     HTTP/REST      ┌──────────────┐     SQL      ┌────────────┐
│  Vue 3 SPA  │ ─────────────────► │ Laravel API  │ ───────────► │ PostgreSQL │
└──────┬──────┘                    └──────┬───────┘              └────────────┘
       │ WebSocket (Echo)                 │
       │  ws://домен/app/...              ├──► Redis (cache, queue, sessions)
       └────────────────────────────────►│ Reverb :8080 (Supervisor)
                                          └──► nginx proxy /app → Reverb
```

**Ключевые модули backend:** `LegalRequestController`, `BidController`, `ChatController`, `NotificationController`, `Admin/*`, события в `app/Events/`, политики доступа `LegalRequestAccess`, middleware `EnsureUserRole`, `LogApiRequests`.

**Frontend:** страницы в `resources/js/pages/` (client, lawyer, admin), composables `useChatChannel`, `useHeaderBadges`, `echo.js`.

Подробнее: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DATABASE.md](docs/DATABASE.md).

---

## Наблюдаемость (мониторинг и алерты)

### Реализовано в приложении

| Компонент | Назначение |
|-----------|------------|
| **Health-check** `GET /up` | Проверка доступности приложения (uptime-мониторинг) |
| **Middleware `LogApiRequests`** | Лог каждого API-запроса: метод, путь, `user_id`, HTTP-статус, `duration_ms` → `storage/logs/api.log` |
| **Supervisor** | Автозапуск и перезапуск `reverb:start` и `queue:work` |
| **Production tuning** | OPcache, `config/route/view` cache, Redis для cache/queue |

### Рекомендуемые метрики и алерты (готовность к масштабированию)

Описаны в [docs/SCALING.md](docs/SCALING.md). Краткая сводка:

| Метрика | Порог алерта |
|---------|----------------|
| API latency p95 | > 500 ms |
| HTTP 5xx rate | > 1% RPS |
| PostgreSQL connections | > 80% max |
| Redis memory | > 85% |
| Reverb connections | аномальный рост |
| `queue_jobs_failed` | > 0 за 5 мин |
| Supervisor: reverb / queue | статус ≠ RUNNING |
| Uptime `/up` | 2 проверки подряд ≠ 200 |

Для продакшена: Prometheus + Grafana, структурированные JSON-логи (Loki/ELK), OpenTelemetry trace_id. SLO: availability 99.9%.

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
- **Feature-тесты** — основной объём: HTTP API, роли, сценарии бизнес-логики
- **Unit-тесты** — вспомогательная логика (`UserRole`)

### Feature-тесты (по областям)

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

## Документация

- [Архитектура](docs/ARCHITECTURE.md)
- [Схема БД](docs/DATABASE.md)
- [Масштабирование и observability](docs/SCALING.md)

---

## Лицензия

MIT (Laravel framework). Проект выполнен в рамках тестового задания ExLegal.
