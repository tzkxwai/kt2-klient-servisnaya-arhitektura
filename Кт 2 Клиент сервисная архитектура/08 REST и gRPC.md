# REST и gRPC

> [!warning] Предложение
> Эти API отсутствуют в текущем коде и являются целевыми контрактами.

## REST для новых клиентов

### Добавление

```http
POST /api/v1/notes
Content-Type: application/json
Idempotency-Key: <uuid>

{"text":"первая"}
```

```http
HTTP/1.1 201 Created
Location: /api/v1/notes/<id>

{"id":"...","sequence":1,"text":"первая","totalCount":1}
```

Ошибки:

- `400` — пустой или слишком длинный текст;
- `409` — тот же ключ с другим payload;
- `429` — rate limit;
- `503` — Note Service недоступен.

### Получение

```http
GET /api/v1/notes?limit=100&afterSequence=0
```

```json
{
  "items": [
    {"id":"...","sequence":1,"text":"первая","createdAt":"..."}
  ],
  "nextAfterSequence": 1
}
```

Pagination — целевое улучшение. Старый TCP `LIST` сохраняет полную однострочную форму. Для большого списка нужен измеренный compatibility limit и документированная ошибка.

## gRPC между gateway и Note Service

```protobuf
service Notes {
  rpc AddNote(AddNoteRequest) returns (AddNoteReply);
  rpc ListNotes(ListNotesRequest) returns (ListNotesReply);
}
```

- `AddNoteRequest`: `text`, optional `idempotency_key`.
- `AddNoteReply`: `id`, `sequence`, `total_count`.
- `ListNotesRequest`: `limit`, `after_sequence`; отдельно контролируемый full-list compatibility mode.
- `ListNotesReply`: упорядоченные заметки и позиция продолжения.

## Надёжность вызовов

- Gateway ставит deadline и отменяет gRPC при закрытии клиента.
- gRPC status отображается в REST status или в стабильный старый `ERROR`.
- `AddNote` автоматически повторяется только при наличии idempotency key.
- Без ключа timeout после commit может создать дубль.
- `ListNotes` безопасно повторять.
- Message broker не нужен: клиент ждёт немедленный ответ.
- Readiness выводит неисправный экземпляр из балансировки.

См. ownership в [[07 Владение состоянием и данными]] и cutover в [[09 Strangler-план]].

---

[[07 Владение состоянием и данными|← Данные]] · [[00 Оглавление|Оглавление]] · [[09 Strangler-план|Strangler →]]
