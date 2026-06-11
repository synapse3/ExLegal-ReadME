# Схема базы данных ExLegal

СУБД: **PostgreSQL**. Миграции в `database/migrations/`.

## users

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| name | varchar(255) | отображаемое имя |
| email | varchar, unique | логин |
| role | varchar(20), index | `client`, `lawyer`, `admin` |
| password | varchar | bcrypt hash |
| phone | varchar(30), nullable | телефон профиля |
| city | varchar(100), nullable | город |
| company | varchar(255), nullable | компания |
| about | text, nullable | о себе |
| email_verified_at | timestamp, nullable | |
| remember_token | varchar, nullable | |
| timestamps | | |

## legal_categories

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| name | varchar | название категории |
| slug | varchar, unique | URL-slug |
| icon | varchar, nullable | emoji fallback |
| icon_path | varchar(255), nullable | путь к загруженной иконке |
| sort_order | int | порядок в списке |
| timestamps | | |

## legal_requests

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| client_id | FK → users | автор заявки |
| category_id | FK → legal_categories | категория услуги |
| selected_lawyer_id | FK → users, nullable | выбранный юрист |
| title | varchar(255) | заголовок |
| description | text | описание задачи |
| status | varchar(20) | `active`, `in_progress`, `closed` |
| city | varchar(100), nullable | город |
| contact_phone | varchar(30), nullable | контактный телефон |
| budget | unsigned int, nullable | бюджет |
| deadline_at | date, nullable | срок |
| work_format | varchar(20), nullable | `remote`, `office`, `hybrid` |
| timestamps | | |

**Индексы:** `(status, created_at)` — лента активных/архивных заявок.

## bids

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| legal_request_id | FK → legal_requests | заявка |
| lawyer_id | FK → users | юрист |
| message | text | текст отклика |
| price | unsigned int, nullable | предложенная цена |
| status | varchar(20) | `pending`, `accepted`, … |
| timestamps | | |

**Ограничение:** `unique (legal_request_id, lawyer_id)` — один отклик от юриста на заявку.

## chat_messages

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| legal_request_id | FK → legal_requests | контекст чата |
| sender_id | FK → users | автор сообщения |
| body | text | текст (до 2000 символов в API) |
| timestamps | | |

**Индекс:** `(legal_request_id, created_at)` — история чата.

## user_notifications

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| user_id | FK → users | получатель |
| legal_request_id | FK, nullable | связанная заявка |
| type | varchar(40) | тип события |
| title | varchar | заголовок |
| message | text | текст |
| read_at | timestamp, nullable | прочитано |
| timestamps | | |

**Индекс:** `(user_id, read_at)` — непрочитанные.

## chat_read_states

| Поле | Тип | Описание |
|------|-----|----------|
| id | bigint PK | |
| user_id | FK → users | |
| legal_request_id | FK → legal_requests | |
| last_read_at | timestamp | последнее прочтение |
| timestamps | | |

**Ограничение:** `unique (user_id, legal_request_id)`.

## Служебные таблицы

- **personal_access_tokens** — Sanctum API-токены.
- **sessions** — сессии (driver `database` или `redis`).
- **cache**, **jobs** — Laravel cache и очереди.

## ER-диаграмма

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
    users ||--o{ chat_read_states : tracks
```

## Жизненный цикл заявки

```
active  →  (выбор юриста)  →  in_progress  →  (юрист завершил)  →  (заказчик подтвердил)  →  closed
```

Архив в UI: заявки со статусом `closed` (scope `archive` в API feed).
