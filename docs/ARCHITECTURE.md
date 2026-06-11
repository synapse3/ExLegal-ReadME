# Архитектура ExLegal

## Обзор

ExLegal — SPA на Vue 3 + REST API Laravel 13. Аутентификация через Sanctum (Bearer-токены). Real-time: Laravel Reverb + Laravel Echo.

```
┌─────────────┐     HTTP/REST      ┌──────────────┐     SQL      ┌────────────┐
│  Vue 3 SPA  │ ─────────────────► │ Laravel API  │ ───────────► │ PostgreSQL │
└──────┬──────┘                    └──────┬───────┘              └────────────┘
       │ WebSocket (Echo)                 │
       │  ws://домен/app/...              ├──► Redis (cache, queue, sessions)
       └────────────────────────────────►│ Reverb :8080 (Supervisor)
                                          └──► nginx proxy /app → Reverb
```

## Роли пользователей

| Роль | Возможности |
|------|-------------|
| `client` | Создание и редактирование заявок, просмотр откликов, выбор юриста, чат |
| `lawyer` | Просмотр ленты, отклики, чат после выбора заказчиком |
| `admin` | Полный доступ к админ-панели: заявки, отклики, пользователи, категории |

## Потоки данных

### Создание заявки

1. Заказчик заполняет форму → `POST /api/requests`.
2. Laravel валидирует (`StoreLegalRequestRequest`), сохраняет в PostgreSQL.
3. Заявка появляется в `GET /api/requests/feed` (scope `active`).

### Отклик и уведомление

1. Юрист → `POST /api/requests/{id}/bids`.
2. Создаётся запись `bids`, диспатчится `BidCreated` (`ShouldBroadcastNow`).
3. Reverb отправляет событие в `private-users.{clientId}`.
4. SPA заказчика обновляет счётчики и показывает уведомление.

### Чат (WebSocket)

1. Участник отправляет сообщение → `POST /api/requests/{id}/messages`.
2. `ChatMessageSent` → канал `private-chat.{requestId}`.
3. Второй участник получает сообщение мгновенно через Echo.
4. Если WS недоступен — fallback polling каждые 4 с (`useChatChannel`).

### Админ-панель

- Префикс API: `/api/admin/*`.
- Middleware `role:admin`.
- CRUD заявок, откликов, пользователей, категорий (с загрузкой иконок в `storage/app/public`).

## Структура каталогов

```
app/
  Enums/UserRole.php
  Events/
    BidCreated.php
    ChatMessageSent.php
    UserNotificationCreated.php
  Http/
    Controllers/Api/
      AuthController.php
      LegalRequestController.php
      BidController.php
      ChatController.php
      ChatConversationController.php
      NotificationController.php
      CategoryController.php
      Admin/
    Middleware/
      LogApiRequests.php
      EnsureUserRole.php
      OptionalSanctumAuth.php
    Requests/
  Models/
  Services/NotificationService.php
  Support/LegalRequestAccess.php
resources/js/
  pages/client/
  pages/lawyer/
  pages/admin/
  composables/useChatChannel.js
  composables/useHeaderBadges.js
  echo.js
routes/
  api.php
  channels.php
  web.php
```

## Приватные каналы broadcasting

Определены в `routes/channels.php`:

| Канал | Условие доступа |
|-------|-----------------|
| `users.{userId}` | `user.id === userId` |
| `chat.{requestId}` | заказчик-владелец или выбранный юрист; `selected_lawyer_id` обязателен |

Авторизация: `POST /broadcasting/auth` с Bearer-токеном Sanctum.

## Безопасность

- Пароли: cast `hashed` (bcrypt).
- API: `auth:sanctum` для защищённых маршрутов.
- Гостевой доступ: категории, лента, карточка активной заявки (`OptionalSanctumAuth`).
- Доступ к заявкам и чату централизован в `LegalRequestAccess`.
- Для API-гостей: 401 JSON вместо редиректа (`bootstrap/app.php`).

## Логирование

Middleware `LogApiRequests` на всех маршрутах `api.php`:

- входящий запрос: method, path, user_id, ip;
- ответ: status, duration_ms;
- канал: `api` → `storage/logs/api.log`.

## Health-check

`GET /up` — встроенный health endpoint Laravel для uptime-мониторинга.

## Продакшен (VPS)

- Nginx → PHP 8.4-FPM → Laravel.
- Reverb на `:8080`, прокси `location /app` в nginx.
- Supervisor: `exlegal-reverb`, `exlegal-queue`.
- OPcache, config/route/view cache.
