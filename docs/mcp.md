---
title: "MCP-сервер NewDB (Model Context Protocol)"
description: "Подключение AI-агентов (Claude Desktop, Cursor, Windsurf, ChatGPT, кастомных LLM-агентов) к NewDB API через протокол MCP (https://api.newdb.net/mcp)."
canonical_url: https://newdb.net/docs/mcp/
meta:
  - name: keywords
    content: "NEWDB API, MCP, Model Context Protocol, AI агенты, Claude, Cursor, Windsurf, JSON-RPC, проверка контрагентов ИИ"
  - property: og:title
    content: "MCP-сервер NewDB для AI-агентов"
  - property: og:description
    content: "Официальный MCP-сервер NewDB (https://api.newdb.net/mcp): инструменты, встроенные промпты и подключение к IDE и LLM."
---

# MCP-сервер NewDB (Model Context Protocol)

Публичный эндпоинт: `POST https://api.newdb.net/mcp`  
Проверка состояния: `GET https://api.newdb.net/mcp/health`

Официальный **MCP-сервер NewDB** (`newdb-api-mcp` v2.1.0) позволяет подключать LLM и AI-агентов (**Claude Desktop**, **Cursor**, **Windsurf**, **VS Code Copilot**, кастомные агенты на LangChain / OpenAI Agents SDK / Google ADK) напрямую к проверкам NewDB без написания обвязки вручную.

Каталог всех бизнес-методов и схем параметров автоматически загружается из актуальной [OpenAPI-спецификации (`openapi.yaml`)](swagger.md).

---

## Поддерживаемые версии протокола

MCP-адаптер поддерживает оба поколения спецификации Model Context Protocol по JSON-RPC 2.0:

| Режим | Версия протокола | Handshake-метод | Особенности |
| :--- | :--- | :--- | :--- |
| **Modern MCP** | `2026-07-28` | `server/discover` | Заголовки `MCP-Protocol-Version: 2026-07-28` и `Mcp-Method: <method>` |
| **Legacy MCP** | `2025-06-18` | `initialize` | Классический JSON-RPC 2.0 handshake для стандартных MCP-клиентов |

---

## Аутентификация

Передайте ваш API-токен NewDB в заголовке `Authorization`:

```http
Authorization: Bearer <YOUR_NEWDB_API_KEY>
Content-Type: application/json
```

Токен автоматически пробрасывается во все вызовы инструментов (`newdb_run_sync`, `newdb_submit_request`, `newdb_get_result`, `newdb_balance`), если в аргументах вызова не указан отдельный параметр `token`. Получить токен, проверить баланс и обратиться в техподдержку можно в личном кабинете через Telegram-бот **[@NewDBBot](https://t.me/NewDBBot)**.

---

## Подключение в популярных AI-клиентах

### Cursor / Windsurf / Claude Desktop (Streamable HTTP)

Добавьте сервер в конфигурацию MCP (`mcp.json` или `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "newdb": {
      "url": "https://api.newdb.net/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_NEWDB_API_KEY"
      }
    }
  }
}
```

---

## Доступные инструменты (MCP Tools)

По умолчанию клиентам доступны 6 основных инструментов:

| Инструмент | Назначение | Основные параметры |
| :--- | :--- | :--- |
| `get_api_overview` | Обзор сервера NewDB API, путь к OpenAPI-спецификации и список разделов документации | — |
| `list_newdb_methods` | Список всех бизнес-методов NewDB из OpenAPI. При передаче `method` возвращает полную JSON-схему параметров и пример запроса | `method` *(опционально)* |
| `newdb_run_sync` | Синхронный запуск проверки через `GET /v2/run` с ожиданием готового ответа в одном соединении | `method` *(обяз.)*, `params`, `country` (`"ru"`), `requestId`, `token` |
| `newdb_submit_request` | Асинхронная постановка задачи через `POST /v2` (рекомендуется для тяжёлых комплексных методов `complex_by_*`) | `method` *(обяз.)*, `params`, `requestId`, `webhook`, `token` |
| `newdb_get_result` | Получение статуса и результата ранее поставленной задачи (`GET /v2/data?requestId=...`) | `requestId` *(обяз.)*, `token` |
| `newdb_balance` | Проверка текущего баланса токена (`GET /v2/balance`) | `token` *(опционально)* |

---

## Встроенные экспертные промпты (MCP Prompts)

Сервер предоставляет готовые шаблоны расследований (`prompts/list` и `prompts/get`), которые пошагово инструктируют ИИ-агента, какие методы вызвать и как составить заключение:

| Имя промпта | Сценарий проверки | Аргументы |
| :--- | :--- | :--- |
| `person_due_diligence` | Комплексная проверка физлица / кандидата / заёмщика (`passport_mvd`, `complex_by_passport`, `fssp_person`, `bankrot_person`, `fns_block`) | `lastname`, `firstname`, `dob` *(обяз.)*, `secondname`, `passport_series`, `passport_number`, `inn` |
| `company_counterparty_verification` | B2B-комплаенс и скоринг юридического лица (`egrul`, `fns_block`, `fssp_legal`, `bankrot_legal`, `arbitr_legal`) | `inn` *(обяз.)*, `company_name` |
| `passport_and_identity_audit` | Экспресс-аудит подлинности паспорта РФ и соответствия ФИО/ИНН (`passport_mvd` + `passport_fns`) | `passport_series`, `passport_number`, `lastname`, `firstname` *(обяз.)*, `secondname`, `dob` |
| `vehicle_pre_purchase_check` | Проверка автомобиля перед покупкой на залоги ФНП и обременения (`pledge_vin`) | `vin` *(обяз.)* |
| `foreign_worker_compliance` | Миграционный комплаенс иностранного гражданина: РКЛ МВД и действительность патента (`rkl`, `foreign_patent`, `patent_msk`) | `lastname`, `firstname`, `dob`, `id_doc_number` *(обяз.)*, `patent_number` |
| `court_litigation_analysis` | Анализ судебной нагрузки в арбитражных судах (КАД) и судах общей юрисдикции (ГАС Правосудие / ODS) | `name_or_query` *(обяз.)*, `inn`, `region` |

---

## Примеры JSON-RPC запросов

### 1. Получение схемы конкретного метода (`list_newdb_methods`)

```bash
curl -X POST "https://api.newdb.net/mcp" \
  -H "Authorization: Bearer YOUR_NEWDB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-1",
    "method": "tools/call",
    "params": {
      "name": "list_newdb_methods",
      "arguments": {
        "method": "fssp_person"
      }
    }
  }'
```

### 2. Синхронный запуск проверки (`newdb_run_sync`)

```bash
curl -X POST "https://api.newdb.net/mcp" \
  -H "Authorization: Bearer YOUR_NEWDB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-2",
    "method": "tools/call",
    "params": {
      "name": "newdb_run_sync",
      "arguments": {
        "method": "nalog_debt",
        "country": "ru",
        "params": {
          "innfiz": "500100732259"
        }
      }
    }
  }'
```

### 3. Асинхронная постановка комплексной проверки (`newdb_submit_request`)

```bash
curl -X POST "https://api.newdb.net/mcp" \
  -H "Authorization: Bearer YOUR_NEWDB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": "call-3",
    "method": "tools/call",
    "params": {
      "name": "newdb_submit_request",
      "arguments": {
        "method": "complex_by_inn",
        "params": {
          "inn": "7707083893",
          "country": "ru"
        }
      }
    }
  }'
```

---

## Связанные разделы

* [Swagger UI и OpenAPI 3.1](swagger.md)
* [AI-промпты и ИИ-интерпретация (`ai_check`)](ai_prompts.md)
* [Официальные SDK (Python, Node.js, PHP)](sdk.md)
* [Тестовый контур (Sandbox)](test-api.md)
