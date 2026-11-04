---
title: "NEWDB API — документация и подключение"
description: "Официальное руководство по REST API NEWDB: базовый URL, Swagger UI, MCP-сервер для AI-агентов, SDK и обзор всех методов по разделам."
canonical_url: https://newdb.net/docs/
meta:
  - name: keywords
    content: "NEWDB API, REST, документация, Swagger, OpenAPI, MCP, SDK, интеграция, AI агенты"
  - property: og:title
    content: "NEWDB API — документация и подключение"
  - property: og:description
    content: "Инструкция по подключению к REST API NEWDB, Swagger UI, MCP-серверу и официальным SDK."
---

# NEWDB — REST API

Добро пожаловать в документацию NEWDB. Здесь представлено полное описание всех методов REST API по разделам, интерактивный **Swagger UI (OpenAPI 3.1)**, **MCP-сервер для AI-агентов**, а также **официальные SDK** для Python, Node.js/TypeScript и PHP.

## Быстрые ссылки и окружения

| Контур / Инструмент | Адрес / Документация | Описание |
| :--- | :--- | :--- |
| **Production REST API** | `https://api.newdb.net/v2` | Основная точка входа для асинхронных (`POST /v2`) и синхронных (`GET /v2/run`) запросов |
| **Sandbox (Тестовый контур)** | `https://api.newdb.net/test/v2` | [Тестовый контур](test-api.md) с синтетическими данными без списания баланса |
| **Swagger UI и OpenAPI 3.1** | [https://newdb.net/swagger/](https://newdb.net/swagger/) | [Документация по Swagger и OpenAPI](swagger.md) + схема [`openapi.yaml`](https://github.com/avpm05/newdb_docs/blob/master/openapi.yaml) |
| **MCP-сервер для AI-агентов** | `https://api.newdb.net/mcp` | [Подключение Claude, Cursor, Windsurf и LLM по MCP](mcp.md) (протоколы `2026-07-28` и `2025-06-18`) |
| **Официальные SDK** | `pip install newdb` / `npm i @newdb/sdk` / `composer require newdb/sdk` | [Клиентские библиотеки для Python, Node.js/TypeScript и PHP](sdk.md) |
| **AI-интерпретация (`ai_check`)** | Параметр `"ai_check": true/false` | [Управление ИИ-интерпретацией и системные промпты](ai_prompts.md) |
| **Личный кабинет и поддержка** | [@NewDBBot в Telegram](https://t.me/NewDBBot) | Получение токена `X-API-KEY`, баланс, управление аккаунтом и поддержка |

## Аутентификация и личный кабинет (`@NewDBBot`)

Передавайте токен в заголовке `X-API-KEY` (для REST API) или `Authorization: Bearer <token>` (для MCP-сервера):

```http
X-API-KEY: <your_token>
```

> [!TIP]
> **Личный кабинет и техподдержка в Telegram:** подключите официального бота **[@NewDBBot](https://t.me/NewDBBot)** для получения и управления API-токеном, контроля баланса, запуска проверок и связи с поддержкой (или напишите на `access@newdb.net`).

## Проверка баланса

```http
GET https://api.newdb.net/v2/balance
X-API-KEY: <your_token>
```

Пример ответа:

```json
{
  "token": "2f5c2f2d-7d46-4f5c-9c6f-1f4e8e7b9a31",
  "balance": 9696
}
```

---

## Реестр методов по разделам

Готовые документы по результатам проверок: [HTML/PDF-отчеты по комплексным методам](reports.md).

### 1. [Физические лица](fiz/index.md) (30 методов)

- [fssp_person](fiz/01-fssp_person.md) — проверка исполнительных производств ФССП по ФИО, дате рождения и региону
- [passport_fns](fiz/02-passport_fns.md) — проверка паспорта и получение ИНН через ФНС
- [passport_mvd](fiz/03-passport_mvd.md) — проверка паспорта РФ на действительность (МВД)
- [complex_by_passport](fiz/04-complex_by_passport.md) — комплексная проверка человека по паспорту (`complex_by_passport`, `complex_by_innfiz`)
- [bankrot_person](fiz/05-fedresurs_bankrot.md) — проверка банкротства физлица или ИП через Федресурс
- [pledge_person](fiz/06-pledge_person.md) — проверка залогов и обременений по физлицу (ФНП / Федресурс)
- [arbitr_person](fiz/07-arbitr_person.md) — арбитражные дела физлица в КАД
- [nalog_debt](fiz/08-nalog_debt.md) — налоговая задолженность физлица по `innfiz`
- [elmk_registry](fiz/09-elmk_registry.md) — статус электронной медицинской книжки (Роспотребнадзор)
- [fns_block_person](fiz/10-fns_block_person.md) — блокировки счетов физлица по данным ФНС
- [egrul_ip](fiz/11-egrul_ip.md) — сведения ЕГРИП и статус ИП по `innfiz`
- [terrorist](fiz/12-terrorist.md) — проверка на причастность к терроризму, экстремизму и распространению ОМУ
- [mvd_wanted](fiz/13-mvd_wanted.md) — проверка нахождения в розыске МВД России
- [inoagent](fiz/14-inoagent.md) — проверка физлица в реестре иностранных агентов Минюста
- [self_employed](fiz/15-self_employed.md) — проверка статуса самозанятого (плательщика НПД) в ФНС
- [fns_mass_founders](fiz/16-fns_mass_founders.md) — реестр массовых учредителей ФНС
- [fns_mass_leaders](fiz/17-fns_mass_leaders.md) — реестр массовых руководителей ФНС
- [intellectual_property](fiz/18-intellectual_property.md) — интеллектуальная собственность, патенты и товарные знаки (Роспатент / ФИПС)
- [disqualified_person](fiz/19-disqual.md) — реестр дисквалифицированных лиц ФНС
- [region_inn](fiz/20-region_inn.md) — определение региона и субъекта РФ выдачи ИНН
- [court_arbitration](fiz/21-court_arbitration.md) — арбитраж по компаниям физлица (ЕГРЮЛ + КАД)
- [arbitr_debt_sum](fiz/22-arbitr_debt_sum.md) — агрегированная сумма арбитражных задолженностей физлица
- [corporate_restrictions_person / egrul_untrusted](fiz/23-egrul_untrusted.md) — корпоративные запреты, 3-летний бан (ст. 23 129-ФЗ) и недостоверность ЕГРЮЛ
- [fssp_company](fiz/24-fssp_company.md) — исполнительные производства ФССП по связанным компаниям физлица
- [driver_license](fiz/25-driver_license.md) — проверка водительского удостоверения (Госуслуги / ГИБДД)
- [fsin_wanted](fiz/26-fsin.md) — розыск ФСИН России
- [opensanctions](fiz/27-opensanctions.md) — санкционный и PEP-скрининг физлиц и организаций (OpenSanctions)
- [contracts_person](fiz/28-contracts_person.md) — государственные контракты физлица и ИП в ЕИС Закупки (44-ФЗ / 223-ФЗ)
- [fssp_case](fiz/29-fssp_case.md) — поиск исполнительного производства ФССП по номеру ИП
- [msp_person / msp_fio](fiz/30-msp_person.md) — проверка физлица в реестре получателей поддержки МСП (ФНС)

### 2. [Юридические лица](legal/index.md) (15 методов)

- [arbitr_legal / arbitr_case](legal/01-arbitr_legal.md) — арбитражные дела юрлица и карточка дела в КАД
- [fns_block](legal/02-fns_block.md) — блокировки счетов юрлица по данным ФНС (БИКП)
- [bankrot_legal](legal/03-bankrot_legal.md) — проверка банкротства юрлица через Федресурс
- [egrul](legal/04-egrul.md) — сведения ЕГРЮЛ и карточка компании из Прозрачного бизнеса
- [fssp_legal](legal/05-fssp_legal.md) — исполнительные производства ФССП по ИНН юридического лица
- [ods_case_search](legal/06-ods_case_search.md) — полнотекстовый поиск судебных дел по базе ODS с пагинацией
- [complex_by_inn](legal/06-complex_by_inn.md) — комплексная проверка компании по ИНН (включая руководителей и учредителей)
- [pledge_legal](legal/07-pledge_legal.md) — залоги, лизинг и обременения юрлица по ИНН
- [kad_event_monitor](legal/08-kad_event_monitor.md) — процессуальный контроль и мониторинг изменений по арбитражному делу КАД
- [fns_bo](legal/09-fns_bo.md) — бухгалтерская (финансовая) отчетность организации (ГИР БО / ФНС)
- [rnp](legal/10-rnp.md) — Реестр недобросовестных поставщиков ЕИС Закупки (44-ФЗ, 223-ФЗ, ПП РФ 615)
- [msp / fns_msp](legal/11-fns_msp.md) — Единый реестр субъектов МСП и получателей господдержки (ФНС)
- [proverki_knm](legal/12-proverki_knm.md) — Единый реестр проверок надзорных органов (ФГИС ЕРП / ЕРКНМ)
- [contracts](legal/13-contracts.md) — государственные и муниципальные контракты юрлица в ЕИС Закупки (44-ФЗ / 223-ФЗ)
- [taxes](legal/14-taxes.md) — уплаченные организацией налоги, сборы и страховые взносы по данным ФНС

### 3. [Иностранные граждане](foreign/index.md) (9 методов)

- [foreign_vng](foreign/01-foreign_vng.md) — проверка вида на жительство (ВНЖ)
- [foreign_patent](foreign/02-foreign_patent.md) — проверка патента иностранного гражданина
- [foreign_rvp_stamp](foreign/03-foreign_rvp_stamp.md) — проверка РВП по штампу в паспорте
- [foreign_rvp_blank](foreign/04-foreign_rvp_blank.md) — проверка РВП по бланку
- [foreign_rnr](foreign/05-foreign_rnr.md) — проверка разрешения на работу (РНР)
- [rkl](foreign/06-foreign_rkl.md) — проверка по реестру контролируемых лиц МВД РФ (РКЛ)
- [patent_msk](foreign/07-foreign_patent_msk.md) — проверка патента для г. Москвы (ММЦ Сахарово)
- [patent_mo](foreign/08-foreign_patent_mo.md) — проверка патента для Московской области
- [Комплексный отчет](foreign/09-complex-report.md) — объединение миграционных проверок в HTML/PDF

### 4. [ГАС Правосудие](gas/index.md) (4 метода)

- [pravo_cases_details](gas/01-pravo_cases_details.md) — получение деталей судебного дела по `case_id`
- [pravo_search](gas/02-pravo_search.md) — поиск судебных дел по участникам, номеру, судье и категории
- [act_text_search](gas/03-act_text_search.md) — полнотекстовый поиск по текстам судебных актов СОЮ
- [pravo_event_monitor](gas/04-pravo_event_monitor.md) — онлайн-мониторинг судебного дела СОЮ / Мосгорсуда (`snapshot` + `delta`)

### 5. [Имущество и транспорт](property/index.md) (8 методов)

- [rosreestr](property/01-rosreestr.md) — проверка объекта недвижимости по кадастровому номеру или адресу
- [pledge_property](property/02-pledge_property.md) — проверка залога и обременений по идентификатору предмета
- [pledge_vin](property/03-pledge_vin.md) — проверка залога и обременений авто по VIN (ФНП)
- [nspd_cadastr](property/04-nspd_cadastr.md) — геоданные, контур, ЗОУИТ и кадастровая стоимость объекта на карте НСПД
- [realty_price](property/05-realty_price.md) — рыночная оценка стоимости покупки и аренды недвижимости
- [intellectual_property](property/06-intellectual_property.md) — патенты, программы ЭВМ и товарные знаки (Роспатент / ФИПС)
- [vin_check](property/07-vin_check.md) — комплексная проверка автомобиля по VIN через Госуслуги
- [leasing_fedresurs](property/08-leasing_fedresurs.md) — договоры лизинга (финансовой аренды) на Федресурсе по ИНН, VIN или тексту

---

## Общий формат запроса

Отправьте `POST` на `https://api.newdb.net/v2`:

```json
{
  "params": {
    "method": "<method_name>",
    "country": "ru"
  },
  "requestId": "3f1f9c4d-6b62-4d72-9c68-2f7b9d1e5a10",
  "webhook": "https://your.host/webhook"
}
```

| Параметр | Обязательный | Описание |
| :--- | :--- | :--- |
| **params** | Да | Параметры конкретного бизнес-метода |
| **params.country** | Да | Код страны (2 буквы ISO 3166-1 alpha-2, например `"ru"`) |
| **params.method** | Да | Имя метода API |
| **requestId** | Нет | UUIDv4 идентификатор запроса (для идемпотентности и получения результата) |
| **webhook** | Нет | HTTPS URL для POST-уведомления с готовым результатом |

Подробная логика синхронного вызова (`GET /v2/run`), polling по `requestId` и работы с `webhook` описана в разделе [Пример вызова API](api-example.md).
