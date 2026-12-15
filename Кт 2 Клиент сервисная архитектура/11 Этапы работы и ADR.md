# Этапы работы и ADR

## Практические работы и результаты

| Работа | Артефакт | Проверка |
|---|---|---|
| Инвентаризация | Таблица поведения и ADR границ | Сверка с кодом |
| Characterization | TCP integration tests с двумя клиентами | Точные ответы и конкуренция |
| Модуляризация | Parser, formatter, application/repository seams | Нулевой diff поведения |
| Gateway | TCP proxy/adapter, telemetry, limits | Старый клиент без изменений |
| Note Service | gRPC, база, migrations, idempotency | Integration и transaction tests |
| Cutover | Feature flag, runbook, решение reset/snapshot | Rehearsal и rollback |
| REST | OpenAPI и endpoints | Cross-protocol visibility |
| Hardening | SLO dashboard, alerts, backup/restore, TLS | Load, failure и security tests |
| Удаление legacy | Нет legacy route и backend | Метрики подтверждают отсутствие обращений |

## Рекомендуемые ADR

1. **Один Note Service вместо Add/List services.** Операции работают с одним агрегатом и порядком.
2. **Глобальный порядок через sequence.** Часы клиента и gateway для порядка не используются.
3. **Стратегия RAM-state при cutover.** Явно выбрать reset либо snapshot/import.
4. **Backward compatibility в gateway.** Note Service не знает текстовый TCP-протокол.
5. **REST снаружи, gRPC внутри.** Контракты версионируются и порождают DTO.

## Итог

Текущий сервер уже показывает два независимых соединения и общий список под `lock`. Цель декомпозиции — сохранить `ADD` / `LIST`, единую видимость и порядок и перенести:

- TCP-совместимость в stateless gateway;
- бизнес-операции и ownership в единственный Note Service;
- состояние из process-local RAM в приватную базу Note Service.

REST становится новым внешним контрактом, gRPC — внутренним синхронным взаимодействием. Другие микросервисы нужны только после появления новых подтверждённых ограниченных контекстов.

## Повторить маршрут

- Факты: [[01 Область анализа и факты]] → [[02 Текущая архитектура и протокол]] → [[04 Два клиента и конкурентность]].
- Цель: [[05 Границы ответственности]] → [[06 Целевая архитектура]] → [[07 Владение состоянием и данными]] → [[08 REST и gRPC]].
- Внедрение: [[09 Strangler-план]] → [[10 Риски и повторное использование]].

---

[[10 Риски и повторное использование|← Риски]] · [[00 Оглавление|Оглавление]]
