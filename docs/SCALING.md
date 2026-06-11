# Масштабирование и наблюдаемость ExLegal

Документ описывает метрики, алерты и план роста для юридического маркетплейса (от MVP до 4M+ визитов/мес.).

---

## Наблюдаемость в текущем MVP

### Реализовано

| Компонент | Описание |
|-----------|----------|
| `GET /up` | Health-check для uptime-мониторинга |
| `LogApiRequests` | Лог каждого API-запроса: method, path, user_id, status, duration_ms |
| Канал `api` | `storage/logs/api.log` (daily rotation) |
| Supervisor | Автозапуск `reverb:start` и `queue:work redis` |
| Production | OPcache, Redis (cache + queue), config/route/view cache |

### Рекомендуемый минимум на VPS (без Prometheus)

1. Uptime-проверка `/up` каждые 1–5 мин (Uptime Kuma, Better Stack).
2. Скрипт + алерт, если Supervisor: `exlegal-reverb` или `exlegal-queue` ≠ RUNNING.
3. Мониторинг диска (> 90%) и RAM (> 85%).
4. Ручная проверка latency: `curl -w "%{time_total}"` на `/api/categories` и `/api/requests/feed`.

---

## Метрики (Prometheus / Grafana)

| Метрика | Алерт | Назначение |
|---------|-------|------------|
| `http_request_duration_seconds` p95 API | > 500 ms | деградация ленты, чата, админки |
| `api_errors_total` 5xx | > 1% RPS | ошибки backend |
| `api_errors_total` 401 на `/api/login` | всплеск | brute-force |
| `pgsql_connections_active` | > 80% max | исчерпание пула PostgreSQL |
| `redis_memory_used_bytes` | > 85% | cache, queue, Reverb scaling |
| `reverb_connections` | аномальный рост | утечки WS или DDoS |
| `queue_jobs_failed` | > 0 за 5 мин | сбой фоновых задач |
| `supervisor_process_up{name="exlegal-reverb"}` | 0 | падение WebSocket |
| `uptime_probe_success` для `/up` | 0 дважды подряд | сайт недоступен |

### Бизнес-метрики (продукт)

| Метрика | Зачем |
|---------|-------|
| Активные заявки (`status=active`) | здоровье маркетплейса |
| Откликов на заявку (avg) | вовлечённость юристов |
| Время до первого отклика | качество UX |
| Сообщений в чат / день | использование real-time |
| % заявок с `selected_lawyer_id` | конверсия |
| Регистрации client / lawyer | рост аудитории |

---

## Логи и трейсинг

- Структурированные JSON-логи канала `api` → ELK / Loki / Grafana Loki.
- Поля: `trace_id`, `user_id`, `path`, `method`, `status`, `duration_ms`, `ip`.
- OpenTelemetry: trace_id в middleware, сквозная трассировка HTTP → broadcast → SQL.
- **SLO:** availability 99.9%; error budget расходуется на деплой и инциденты.

### Алерты по логам

- `SQLSTATE`, `Connection refused` (PostgreSQL / Redis).
- Повторяющиеся 500 на одном route.
- `password authentication failed` для БД.

---

## Горизонтальное масштабирование

1. **API** — stateless инстансы Laravel за load balancer (nginx / ALB), autoscaling по CPU и latency p95.
2. **PostgreSQL** — read replicas для `GET /api/requests/feed`; primary для записи; PgBouncer.
3. **Redis** — кластер для Reverb pub/sub, cache, очередей.
4. **Reverb** — несколько нод + sticky sessions или Redis backend (`REVERB_SCALING_ENABLED`).
5. **Очереди** — Laravel Horizon, вынос email/push из синхронного пути.

## Кэширование

- Список активных заявок: `Cache::remember`, TTL 30–60 с; инвалидация при `LegalRequest::created`.
- Карточка заявки + `bids_count` — отдельные ключи Redis.
- Категории: кэш на 5–15 мин, инвалидация при изменении в админке.

## Безопасность на масштабе

- Rate limiting (`throttle`) на `/api/login`, `/api/register`, `POST /api/requests`.
- WAF перед load balancer.
- Короткий TTL Sanctum-токенов для публичных клиентов; ротация при компрометации.
- Ограничение размера загрузки иконок категорий в админке.

## Дашборд Grafana (рекомендуемая компоновка)

**Панель «ExLegal Production»:**

- Uptime `/up`
- API p95: feed, login, messages, admin
- 5xx rate, RPS
- Reverb connections, process restarts
- PostgreSQL connections, slow queries
- Redis memory, evictions
- Queue depth, failed jobs
- Бизнес: активные заявки, отклики/24h, сообщения/24h
