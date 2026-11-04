---
title: "Swagger UI и OpenAPI 3.1 спецификация NewDB API"
description: "Интерактивный Swagger UI (https://newdb.net/swagger/) и полная спецификация OpenAPI 3.1.0 для всех методов проверки физлиц, юрлиц, иностранных граждан, судов и имущества."
canonical_url: https://newdb.net/docs/swagger/
meta:
  - name: keywords
    content: "NEWDB API, Swagger, OpenAPI 3.1, openapi.yaml, openapi.json, генерация клиентов, Postman"
  - property: og:title
    content: "Swagger UI и OpenAPI 3.1 — NewDB API"
  - property: og:description
    content: "Интерактивная документация Swagger UI и машиночитаемая схема OpenAPI 3.1 для всех эндпоинтов и методов NewDB."
---

# Swagger UI и OpenAPI 3.1

Для интерактивного тестирования запросов, просмотра схем данных и автогенерации клиентского кода в NewDB API поддерживается полная спецификация **OpenAPI 3.1.0**.

---

## Адреса и файлы спецификации

| Ресурс | URL / Файл | Описание |
| :--- | :--- | :--- |
| **Swagger UI (интерактивный)** | [https://newdb.net/swagger/](https://newdb.net/swagger/) | Веб-интерфейс с выбором методов, примерами запросов и кнопкой **Try it out** |
| **OpenAPI JSON** | [https://newdb.net/swagger/openapi.json](https://newdb.net/swagger/openapi.json) | Машиночитаемая спецификация в формате JSON (используется Swagger UI) |
| **OpenAPI YAML (в репозитории)** | [`openapi.yaml`](https://github.com/avpm05/newdb_docs/blob/master/openapi.yaml) | Исходная спецификация OpenAPI 3.1.0 в корне репозитория документации |

---

## Серверы в OpenAPI (`servers`)

В спецификации преднастроены два окружения, между которыми можно переключаться прямо в выпадающем списке **Servers** в Swagger UI:

1. **Production API**: `https://api.newdb.net` — боевой контур.
2. **Sandbox / Test API**: `https://api.newdb.net/test` — тестовый контур на синтетических данных (без списания баланса, подробнее в разделе [Тестовый контур](test-api.md)).

---

## Основные эндпоинты в спецификации

| HTTP-метод и путь | `operationId` | Назначение |
| :--- | :--- | :--- |
| `POST /v2` | `createAsyncRequest` | Универсальная точка входа для всех бизнес-методов (`params.method`). Поддерживает постановку задач, повторный опрос по `requestId` и доставку результата на `webhook` |
| `GET /v2/run` | `runSyncRequest` | Синхронный запуск любого метода через query-параметры (`?method=...`) с удержанием соединения до готовности ответа |
| `GET /v2/data` | `getResultByRequestId` | Получение текущего статуса и результата задачи по `?requestId=...` |
| `GET /v2/balance` | `getBalance` | Проверка остатка баланса по заголовку `X-API-KEY` |

---

## Как выполнить тестовый запрос через Swagger UI

1. Откройте [https://newdb.net/swagger/](https://newdb.net/swagger/).
2. Нажмите кнопку **Authorize** в правом верхнем углу и введите ваш токен для заголовка `X-API-KEY` (либо выберите сервер `https://api.newdb.net/test` для бесплатных тестовых запросов).
3. Раскройте метод `POST /v2` и нажмите **Try it out**.
4. В выпадающем списке **Examples** выберите нужный бизнес-метод (например, `fssp_person`, `passport_fns`, `nalog_debt`, `egrul`, `complex_by_passport`).
5. Нажмите **Execute** — Swagger UI отправит запрос и отобразит HTTP-код, заголовки и JSON-ответ.

---

## Использование `openapi.yaml` для кодогенерации и ИИ

* **Импорт в Postman / Insomnia / Bruno**: импортируйте URL `https://newdb.net/swagger/openapi.json` или файл `openapi.yaml` — все запросы и примеры создадутся автоматически.
* **Генерация типизированных клиентов**: используйте `openapi-generator-cli` или `datamodel-code-generator` для генерации DTO/моделей под ваш язык, либо установите готовые [Официальные SDK (Python, Node.js, PHP)](sdk.md).
* **Интеграция с MCP**: [MCP-сервер NewDB](mcp.md) напрямую читает `openapi.yaml` для формирования каталога инструментов `list_newdb_methods`.
