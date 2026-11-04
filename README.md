# NEWDB API — Документация, OpenAPI 3.1 (Swagger), MCP и SDK

[![Docs](https://img.shields.io/badge/Docs-newdb.net%2Fdocs-blue)](https://newdb.net/docs/)
[![Swagger UI](https://img.shields.io/badge/Swagger_UI-OpenAPI_3.1-85EA2D?logo=swagger&logoColor=black)](https://newdb.net/swagger/)
[![MCP Server](https://img.shields.io/badge/MCP-api.newdb.net%2Fmcp-7C3AED)](docs/mcp.md)
[![Telegram Bot](https://img.shields.io/badge/Telegram-%40NewDBBot-26A5E4?logo=telegram&logoColor=white)](https://t.me/NewDBBot)
[![PyPI](https://img.shields.io/badge/PyPI-newdb-3776AB?logo=python&logoColor=white)](https://github.com/newdb-api/newdb-python)
[![npm](https://img.shields.io/badge/npm-%40newdb%2Fsdk-CB3837?logo=npm&logoColor=white)](https://github.com/newdb-api/newdb-node)
[![Packagist](https://img.shields.io/badge/Composer-newdb%2Fsdk-F28D1A?logo=php&logoColor=white)](https://github.com/newdb-api/newdb-php)

Официальная документация платформы **NEWDB API** для комплексной проверки физических и юридических лиц, индивидуальных предпринимателей, иностранных граждан, судебных дел (КАД Арбитр и ГАС Правосудие), недвижимости и автотранспорта.

---

## Быстрая навигация

* **Общие разделы и инструменты:**
  * [Быстрый старт и примеры вызова API (`POST /v2`, `GET /v2/run`, Webhook)](docs/api-example.md)
  * [Swagger UI и спецификация OpenAPI 3.1 (`openapi.yaml`)](#swagger-ui-и-openapi-31) · [подробнее](docs/swagger.md)
  * [MCP-сервер для AI-агентов (Claude, Cursor, Windsurf, LLM)](#mcp-сервер-для-ai-агентов) · [подробнее](docs/mcp.md)
  * [Официальные SDK (Python, Node.js / TypeScript, PHP)](#официальные-sdk) · [подробнее](docs/sdk.md)
  * [Тестовый контур (Sandbox без списания баланса)](docs/test-api.md)
  * [AI-интерпретация результатов (`ai_check`) и промпты](docs/ai_prompts.md)
  * [HTML/PDF-отчеты по комплексным проверкам](docs/reports.md)
  * [История запросов (Журнал)](docs/requests.md)
  * [Совместимость с «ЗаЧестныйБизнес» (`format=zb`)](docs/compatibility-zachestnyibiznes.md)
  * [Совместимость с «Контур.Фокус» (`format=kontur`)](docs/compatibility-kontur.md)
* **Методы API по разделам:**
  1. [Физические лица (30 методов)](#1-физические-лица)
  2. [Юридические лица (15 методов)](#2-юридические-лица)
  3. [Иностранные граждане (9 методов)](#3-иностранные-граждане)
  4. [ГАС Правосудие и СОЮ (4 метода)](#4-гас-правосудие)
  5. [Имущество и транспорт (8 методов)](#5-имущество-и-транспорт)

---

## Базовые URL и аутентификация

| Окружение / Сервис | URL | Заголовок авторизации |
| :--- | :--- | :--- |
| **Production REST API** | `https://api.newdb.net/v2` | `X-API-KEY: <YOUR_TOKEN>` |
| **Sandbox (Тестовый контур)** | `https://api.newdb.net/test/v2` | `X-API-KEY: test` *(без списания баланса)* |
| **Синхронный запуск** | `GET https://api.newdb.net/v2/run?method=...` | `X-API-KEY: <YOUR_TOKEN>` |
| **Проверка баланса** | `GET https://api.newdb.net/v2/balance` | `X-API-KEY: <YOUR_TOKEN>` |
| **Swagger UI** | [https://newdb.net/swagger/](https://newdb.net/swagger/) | Кнопка **Authorize** (`X-API-KEY`) |
| **MCP Server (JSON-RPC 2.0)** | `POST https://api.newdb.net/mcp` | `Authorization: Bearer <YOUR_TOKEN>` |
| **Личный кабинет и поддержка (Telegram)** | [@NewDBBot](https://t.me/NewDBBot) | Получение API-токена, управление балансом, личный кабинет и техподдержка |

---

## Личный кабинет и поддержка — `@NewDBBot`

Официальный Telegram-бот **[@NewDBBot](https://t.me/NewDBBot)** — единая точка для подключения и управления аккаунтом NEWDB:

* **Личный кабинет:** выпуск и управление API-токенами (`X-API-KEY`), проверка и пополнение баланса, контроль расхода по проверкам.
* **Быстрые проверки и отчёты:** запуск проверок физлиц, компаний и имущества прямо из Telegram с получением готовых HTML/PDF-отчётов и уведомлений.
* **Техническая поддержка:** оперативная связь с командой поддержки по вопросам интеграции API, SDK, MCP и тарифов (также по почте `access@newdb.net`).

---

## Swagger UI и OpenAPI 3.1

Полная машиночитаемая спецификация API (67 схем запросов `oneOf` для `/v2`, синхронный `/v2/run`, `/v2/data`, `/v2/balance` и описания ответов) доступна в двух форматах:

* **Интерактивный Swagger UI:** [https://newdb.net/swagger/](https://newdb.net/swagger/) — позволяет выбрать любой метод из выпадающего списка **Examples**, подставить параметры и выполнить запрос к Production (`https://api.newdb.net`) или Sandbox (`https://api.newdb.net/test`).
* **OpenAPI 3.1 YAML в репозитории:** [`openapi.yaml`](openapi.yaml)
* **OpenAPI JSON:** [https://newdb.net/swagger/openapi.json](https://newdb.net/swagger/openapi.json)
* **Подробная инструкция:** [docs/swagger.md](docs/swagger.md)

---

## MCP-сервер для AI-агентов

NEWDB предоставляет готовый удалённый **MCP-сервер** (`POST https://api.newdb.net/mcp`, протоколы `2026-07-28` и `2025-06-18`), который динамически экспортирует все методы из [`openapi.yaml`](openapi.yaml) в виде инструментов для ИИ-агентов.

### Подключение в Cursor / Windsurf / Claude Desktop (`mcp.json`)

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

### Инструменты (Tools) и промпты (Prompts) MCP

* **Tools:**
  * `list_newdb_methods` — список всех бизнес-методов и получение полной JSON-схемы параметров конкретного метода (`{"method": "fssp_person"}`).
  * `newdb_run_sync` — синхронный вызов проверки через `GET /v2/run`.
  * `newdb_submit_request` — асинхронный запуск задачи через `POST /v2` (в т.ч. `complex_by_passport`, `complex_by_inn`, `complex_by_innfiz`).
  * `newdb_get_result` — получение статуса и результата задачи по `requestId`.
  * `newdb_balance` — проверка остатка баланса.
  * `get_api_overview` — сводка по серверу и разделам документации.
* **Встроенные экспертные промпты (`prompts/list`):**
  * `person_due_diligence` — комплексная проверка физлица / кандидата / заёмщика.
  * `company_counterparty_verification` — B2B-комплаенс и оценка рисков контрагента по ИНН.
  * `passport_and_identity_audit` — аудит действительности паспорта РФ (МВД + ФНС).
  * `vehicle_pre_purchase_check` — проверка автомобиля по VIN на залоги и обременения.
  * `foreign_worker_compliance` — миграционный аудит иностранного сотрудника (РКЛ МВД + патент).
  * `court_litigation_analysis` — анализ судебной нагрузки в КАД Арбитр и СОЮ (ГАС Правосудие).

Подробнее с примерами JSON-RPC вызовов: **[docs/mcp.md](docs/mcp.md)**.

---

## Официальные SDK

| Язык / Платформа | Пакет | Установка | Документация и репозиторий |
| :--- | :--- | :--- | :--- |
| **Python 3.9+** | `newdb` | `pip install newdb` | [docs/sdk.md](docs/sdk.md#1-python-sdk-newdb) · [GitHub](https://github.com/newdb-api/newdb-python) |
| **Node.js / TypeScript** | `@newdb/sdk` | `npm install @newdb/sdk` | [docs/sdk.md](docs/sdk.md#2-nodejs--typescript-sdk-newdbsdk) · [GitHub](https://github.com/newdb-api/newdb-node) |
| **PHP 8.1+** | `newdb/sdk` | `composer require newdb/sdk` | [docs/sdk.md](docs/sdk.md#3-php-sdk-newdbsdk) · [GitHub](https://github.com/newdb-api/newdb-php) |

---

## Каталог методов по разделам

### 1. Физические лица

Обзор раздела: **[docs/fiz/index.md](docs/fiz/index.md)**

| Метод (`params.method`) | Назначение и источник | Ключевые параметры | Документация |
| :--- | :--- | :--- | :--- |
| `fssp_person` | Исполнительные производства ФССП по физлицу | `lastname`, `firstname`, `dob`, `regioncode` (или `fio`) | [01-fssp_person.md](docs/fiz/01-fssp_person.md) |
| `passport_fns` | Проверка паспорта и получение ИНН физлица через ФНС | `lastname`, `firstname`, `dob`, `seria`, `number` | [02-passport_fns.md](docs/fiz/02-passport_fns.md) |
| `passport_mvd` | Проверка действительности паспорта РФ по базам МВД | `seria`, `number`, `lastname`, `firstname` | [03-passport_mvd.md](docs/fiz/03-passport_mvd.md) |
| `complex_by_passport` | Комплексная проверка физлица по паспорту (агрегатор) | `seria`, `number`, `lastname`, `firstname`, `dob` | [04-complex_by_passport.md](docs/fiz/04-complex_by_passport.md) |
| `bankrot_person` | Банкротство физлица / ИП (ЕФРСБ Федресурс) | `innfiz` | [05-fedresurs_bankrot.md](docs/fiz/05-fedresurs_bankrot.md) |
| `pledge_person` | Залоги движимого имущества физлица (ФНП / Федресурс) | `lastname`, `firstname`, `secondname`, `dob` | [06-pledge_person.md](docs/fiz/06-pledge_person.md) |
| `arbitr_person` | Арбитражные дела физлица в КАД Арбитр | `innfiz`, `ai_check` | [07-arbitr_person.md](docs/fiz/07-arbitr_person.md) |
| `nalog_debt` | Налоговая задолженность физлица по ИНН | `innfiz` | [08-nalog_debt.md](docs/fiz/08-nalog_debt.md) |
| `elmk_registry` | Статус электронной личной медкнижки (ЭЛМК Роспотребнадзора) | `elmk_number`, `snils` | [09-elmk_registry.md](docs/fiz/09-elmk_registry.md) |
| `fns_block_person` | Блокировки банковских счетов физлица / ИП (ФНС) | `innfiz` | [10-fns_block_person.md](docs/fiz/10-fns_block_person.md) |
| `egrul_ip` | Сведения ЕГРИП, статус ИП и связанные компании по ИНН ФЛ | `innfiz` | [11-egrul_ip.md](docs/fiz/11-egrul_ip.md) |
| `terrorist` | Перечень террористов и экстремистов Росфинмониторинга | `lastname`, `firstname`, `secondname`, `dob` (или `fio`) | [12-terrorist.md](docs/fiz/12-terrorist.md) |
| `mvd_wanted` | Федеральный розыск МВД России («Внимание, розыск!») | `lastname`, `firstname`, `dob`, `email` | [13-mvd_wanted.md](docs/fiz/13-mvd_wanted.md) |
| `inoagent` | Реестр иностранных агентов Минюста РФ | `fio` (или `lastname`, `firstname`, `secondname`) | [14-inoagent.md](docs/fiz/14-inoagent.md) |
| `self_employed` | Статус самозанятого (плательщика НПД) в ФНС | `inn` / `innfiz`, `request_date` | [15-self_employed.md](docs/fiz/15-self_employed.md) |
| `fns_mass_founders` | Реестр массовых учредителей ФНС России | `inn` / `innfiz` или `fio` | [16-fns_mass_founders.md](docs/fiz/16-fns_mass_founders.md) |
| `fns_mass_leaders` | Реестр массовых руководителей ФНС России | `inn` / `innfiz` или `fio` | [17-fns_mass_leaders.md](docs/fiz/17-fns_mass_leaders.md) |
| `intellectual_property` | Патенты, товарные знаки и программы ЭВМ автора/ИП (Роспатент) | `query`, `search_type` | [18-intellectual_property.md](docs/fiz/18-intellectual_property.md) |
| `disqualified_person` | Реестр дисквалифицированных лиц ФНС | `query` (или `fio`), `dob` *(обяз.)* | [19-disqual.md](docs/fiz/19-disqual.md) |
| `region_inn` | Мгновенное определение региона и субъекта РФ по ИНН | `inn` (10 или 12 цифр) | [20-region_inn.md](docs/fiz/20-region_inn.md) |
| `court_arbitration` | Арбитражные дела связанных компаний физлица (ЕГРЮЛ + КАД) | `innfiz`, `company_limit` | [21-court_arbitration.md](docs/fiz/21-court_arbitration.md) |
| `arbitr_debt_sum` | Суммарная арбитражная задолженность физлица по делам КАД | `innfiz`, `max_cases` | [22-arbitr_debt_sum.md](docs/fiz/22-arbitr_debt_sum.md) |
| `corporate_restrictions_person` | Корпоративные запреты (ст. 23 129-ФЗ) и недостоверность ЕГРЮЛ | `fio` (или `lastname` + `firstname`), опц. `innfiz` | [23-egrul_untrusted.md](docs/fiz/23-egrul_untrusted.md) |
| `fssp_company` | Долги ФССП по связанным компаниям руководителя / учредителя | `innfiz` / `inn`, `max_companies` | [24-fssp_company.md](docs/fiz/24-fssp_company.md) |
| `driver_license` | Проверка водительского удостоверения (Госуслуги / ГИБДД) | `num`, `lastname`, `firstname`, `birthdate` | [25-driver_license.md](docs/fiz/25-driver_license.md) |
| `fsin_wanted` | База розыска ФСИН России | `fio` (или `lastname` + `firstname`), `dob` *(обяз.)* | [26-fsin.md](docs/fiz/26-fsin.md) |
| `opensanctions` | Международные санкционные списки и PEP (OpenSanctions) | `query` / `fio`, опц. `inn`, `birth_date` | [27-opensanctions.md](docs/fiz/27-opensanctions.md) |
| `contracts_person` | Госконтракты физлица и ИП в ЕИС Закупки (44-ФЗ / 223-ФЗ) | `innfiz` / `inn` (12 цифр) | [28-contracts_person.md](docs/fiz/28-contracts_person.md) |
| `fssp_case` | Поиск исполнительного производства ФССП по номеру ИП | `case_number` | [29-fssp_case.md](docs/fiz/29-fssp_case.md) |
| `msp_person` (`msp_fio`) | Физлицо / ИП в реестре получателей господдержки МСП (ФНС) | `lastname`, `firstname`, опц. `innfiz` | [30-msp_person.md](docs/fiz/30-msp_person.md) |

---

### 2. Юридические лица

Обзор раздела: **[docs/legal/index.md](docs/legal/index.md)**

| Метод (`params.method`) | Назначение и источник | Ключевые параметры | Документация |
| :--- | :--- | :--- | :--- |
| `arbitr_legal` / `arbitr_case` | Арбитражные дела юрлица по ИНН и детализация дела в КАД | `inn` (или `case_number`), `ai_check` | [01-arbitr_legal.md](docs/legal/01-arbitr_legal.md) |
| `fns_block` | Решения ФНС о приостановлении операций по счетам (БИКП) | `inn`, `bik` *(опц.)* | [02-fns_block.md](docs/legal/02-fns_block.md) |
| `bankrot_legal` | Сообщения о банкротстве юридического лица (Федресурс) | `inn` | [03-bankrot_legal.md](docs/legal/03-bankrot_legal.md) |
| `egrul` | Выписка ЕГРЮЛ и карточка «Прозрачного бизнеса» ФНС | `inn` | [04-egrul.md](docs/legal/04-egrul.md) |
| `fssp_legal` | Исполнительные производства ФССП по ИНН организации | `inn`, `ai_check` | [05-fssp_legal.md](docs/legal/05-fssp_legal.md) |
| `ods_case_search` | Поиск судебных дел в базе ODS с пагинацией | `q`, `page`, `page_size` | [06-ods_case_search.md](docs/legal/06-ods_case_search.md) |
| `complex_by_inn` | Комплексная проверка компании по ИНН (включая менеджмент) | `inn` | [06-complex_by_inn.md](docs/legal/06-complex_by_inn.md) |
| `pledge_legal` | Залоги, лизинг и обременения юридического лица | `inn` | [07-pledge_legal.md](docs/legal/07-pledge_legal.md) |
| `kad_event_monitor` | Процессуальный контроль и мониторинг движения дела КАД | `case_number`, `ai_check` | [08-kad_event_monitor.md](docs/legal/08-kad_event_monitor.md) |
| `fns_bo` | Бухгалтерская (финансовая) отчетность ГИР БО ФНС | `inn` | [09-fns_bo.md](docs/legal/09-fns_bo.md) |
| `rnp` | Реестр недобросовестных поставщиков ЕИС (44-ФЗ, 223-ФЗ, ПП 615) | `inn` или `query` | [10-rnp.md](docs/legal/10-rnp.md) |
| `msp` (`fns_msp`) | Единый реестр субъектов МСП и мер господдержки (ФНС) | `inn`, `ogrn`, `fio` или `name` | [11-fns_msp.md](docs/legal/11-fns_msp.md) |
| `proverki_knm` | Проверки надзорных органов в ФГИС ЕРП / ЕРКНМ Генпрокуратуры | `inn` или `query` | [12-proverki_knm.md](docs/legal/12-proverki_knm.md) |
| `contracts` | Госконтракты организации в ЕИС Закупки (44-ФЗ / 223-ФЗ) | `inn`, `reestrNumber` или `url` | [13-contracts.md](docs/legal/13-contracts.md) |
| `taxes` | Уплаченные организацией налоги, сборы и страховые взносы (ФНС) | `inn` (10 цифр) | [14-taxes.md](docs/legal/14-taxes.md) |

---

### 3. Иностранные граждане

Обзор раздела: **[docs/foreign/index.md](docs/foreign/index.md)**

| Метод (`params.method`) | Назначение и источник | Ключевые параметры | Документация |
| :--- | :--- | :--- | :--- |
| `foreign_vng` | Проверка действительности вида на жительство (ВНЖ) | `firstname`, `lastname`, `dob`, `doc_seria`, `doc_number`, `blank_seria`, `blank_number` | [01-foreign_vng.md](docs/foreign/01-foreign_vng.md) |
| `foreign_patent` | Проверка патента иностранного гражданина (МВД) | `firstname`, `lastname`, `dob`, `blank_seria`, `blank_number`, `id_doc_number` | [02-foreign_patent.md](docs/foreign/02-foreign_patent.md) |
| `foreign_rvp_stamp` | Проверка разрешения на временное проживание (РВП — штамп) | `firstname`, `lastname`, `dob`, `doc_number`, `id_doc_number` | [03-foreign_rvp_stamp.md](docs/foreign/03-foreign_rvp_stamp.md) |
| `foreign_rvp_blank` | Проверка разрешения на временное проживание (РВП — бланк) | `firstname`, `lastname`, `dob`, `blank_seria`, `blank_number` | [04-foreign_rvp_blank.md](docs/foreign/04-foreign_rvp_blank.md) |
| `foreign_rnr` | Проверка разрешения на работу (РНР) | `firstname`, `lastname`, `dob`, `blank_seria`, `blank_number` | [05-foreign_rnr.md](docs/foreign/05-foreign_rnr.md) |
| `rkl` | Реестр контролируемых лиц МВД России (РКЛ) | `lastname`, `firstname`, `dob`, `doc_seria`, `doc_number` | [06-foreign_rkl.md](docs/foreign/06-foreign_rkl.md) |
| `patent_msk` | Проверка патента в г. Москве (ММЦ Сахарово) | `blank_seria`, `blank_number`, `passport_number` | [07-foreign_patent_msk.md](docs/foreign/07-foreign_patent_msk.md) |
| `patent_mo` | Проверка патента в Московской области | `blank_seria`, `blank_number`, `issue_date` | [08-foreign_patent_mo.md](docs/foreign/08-foreign_patent_mo.md) |
| — | Комплексный миграционный HTML/PDF-отчет | — | [09-complex-report.md](docs/foreign/09-complex-report.md) |

---

### 4. ГАС Правосудие

Обзор раздела: **[docs/gas/index.md](docs/gas/index.md)**

| Метод (`params.method`) | Назначение и источник | Ключевые параметры | Документация |
| :--- | :--- | :--- | :--- |
| `pravo_cases_details` | Полная карточка судебного дела СОЮ, участники, движение и акты | `case_id` | [01-pravo_cases_details.md](docs/gas/01-pravo_cases_details.md) |
| `pravo_search` | Поиск судебных дел в судах общей юрисдикции | `query`, `page`, `limit` | [02-pravo_search.md](docs/gas/02-pravo_search.md) |
| `act_text_search` | Полнотекстовый поиск по текстам судебных актов СОЮ | `query`, `page`, `limit` | [03-act_text_search.md](docs/gas/03-act_text_search.md) |
| `pravo_event_monitor` | Онлайн-мониторинг дела на сайте суда СОЮ / Мосгорсуда (`snapshot` + `delta`) | `case_id`, `unique_case_id`, `case_url` или `court_url` + `case_number` | [04-pravo_event_monitor.md](docs/gas/04-pravo_event_monitor.md) |

---

### 5. Имущество и транспорт

Обзор раздела: **[docs/property/index.md](docs/property/index.md)**

| Метод (`params.method`) | Назначение и источник | Ключевые параметры | Документация |
| :--- | :--- | :--- | :--- |
| `rosreestr` | Сведения об объекте недвижимости и обременениях (Росреестр) | `cad_num` или `address` | [01-rosreestr.md](docs/property/01-rosreestr.md) |
| `pledge_property` | Проверка залога движимого имущества по ID / уведомлению (ФНП) | `propertyid` | [02-pledge_property.md](docs/property/02-pledge_property.md) |
| `pledge_vin` | Проверка залога транспортного средства по VIN (ФНП) | `vin` | [03-pledge_vin.md](docs/property/03-pledge_vin.md) |
| `nspd_cadastr` | Геоданные, контур, кадастровая стоимость и ЗОУИТ на карте НСПД | `cad_num` | [04-nspd_cadastr.md](docs/property/04-nspd_cadastr.md) |
| `realty_price` | Оценка рыночной стоимости продажи и аренды недвижимости | `address` или `cad_num`, `valuation_type` (`sale` / `rent`) | [05-realty_price.md](docs/property/05-realty_price.md) |
| `intellectual_property` | Комплексный поиск патентов и товарных знаков (Роспатент / ФИПС) | `query`, `search_type`, `trademark_name`, `reg_num` | [06-intellectual_property.md](docs/property/06-intellectual_property.md) |
| `vin_check` | Комплексная проверка автомобиля по VIN через Госуслуги | `vin`, `get_screen` | [07-vin_check.md](docs/property/07-vin_check.md) |
| `leasing_fedresurs` | Договоры финансовой аренды (лизинга) на Федресурсе | `inn`, `innfiz`, `vin`, `propertyid` или `search` | [08-leasing_fedresurs.md](docs/property/08-leasing_fedresurs.md) |

---

## Локальная сборка документации (MkDocs Material)

```bash
pip install -r requirements.txt
mkdocs serve    # локальный сервер с live-reload на http://127.0.0.1:8000
mkdocs build    # сборка статического сайта в директорию site/
```
