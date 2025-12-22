---
title: "fedresurs_bankrot — проверка на банкротство через ЕФРСБ"
description: "Метод NEWDB fedresurs_bankrot ищет сведения о банкротстве физлица в Едином федеральном реестре сведений о банкротстве."
canonical_url: https://newdb.net/docs/fiz/05-fedresurs_bankrot/
meta:
  - name: keywords
    content: "NEWDB API, fedresurs_bankrot, ЕФРСБ, банкротство, проверка физлица"
  - property: og:title
    content: "Проверка банкротства физлица — метод fedresurs_bankrot"
  - property: og:description
    content: "Получите статусы дел и публикации ЕФРСБ по ИНН физического лица через API NEWDB."
---

# fedresurs_bankrot — Проверка на банкротство (Федресурс)

POST `https://api.newdb.net/v2`

Метод выполняет проверку физического лица на наличие сообщений о банкротстве в Едином федеральном реестре сведений о банкротстве (ЕФРСБ). Поиск осуществляется по ИНН физического лица.

**Рекомендуем также:** комплексная проверка по паспорту — [complex_by_passport](04-complex_by_passport.md).

---

## Заголовки

Content-Type: application/json
X-API-KEY: <your_token>

---

## Входная схема (request)

```json
{
  "params": {
    "innfiz": "string (ИНН физ. лица)",
    "country": "string (ru)",
    "method": "fedresurs_bankrot"
  },
  "webhook": "https://your.host/whook",
  "requestId": "optional-string"
}
```

---

## Пример запроса

```json
POST /v2 HTTP/1.1
Host: api.newdb.net
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "innfiz": "773456789012",
    "country": "ru",
    "method": "fedresurs_bankrot"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

---

## Пример ответа

```json
{
    "params": {
        "innfiz": "773456789012",
        "country": "ru",
        "method": "bankrot_person",
        "newdb_qid": "EOAIIPOM7p-vMygB"
    },
    "requestId": "00000000-0000-4000-9000-000000000001",
    "datecreated": "2025-12-06 17:05:34",
    "state": "complete",
    "balance": 9933,
    "tasks": 1,
    "is_repeat": false,
    "results": {
        "bankrot_person": {
            "result": {
                "status": 200,
                "data": [
                    {
                        "bankruptcy": [
                            {
                                "case_number": "А00-0000/2017",
                                "case_url": "/legalcases/00000000-0000-4000-9000-000000000002",
                                "status": "Производство по делу завершено",
                                "messages": [
                                    {
                                        "message_info": "1000001 от 20.02.2018",
                                        "url": "/bankruptmessages/00000000-0000-4000-9000-000000000003",
                                        "type": "Сообщение о судебном акте"
                                    },
                                    {
                                        "message_info": "1000002 от 23.01.2018",
                                        "url": "/bankruptmessages/00000000-0000-4000-9000-000000000004",
                                        "type": "Сообщение о собрании кредиторов"
                                    },
                                    {
                                        "message_info": "1000003 от 14.11.2017",
                                        "url": "/bankruptmessages/00000000-0000-4000-9000-000000000005",
                                        "type": "Уведомление о получении требований кредитора"
                                    }
                                ]
                            }
                        ],
                        "commmon": {
                            "type": "person",
                            "name_or_fio": "Иванов Иван Иванович",    "inn": "773456789012",
                            "reg_number_type": "ОГРНИП",
                            "reg_number": "300000000000001",
                            "activity": "Торговля розничная, осуществляемая непосредственно при помощи информационно-коммуникационной сети Интернет",
                            "address": null,
                            "status": null,
                            "details_url": "/persons/00000000-0000-4000-9000-000000000006"
                        },
                        "encumbrances": [],
                        "publications": [
                            {
                                "category": "О лице",
                                "number_date": "1000001 от 20.02.2018",
                                "title": "Сообщение о судебном акте. о завершении реализации имущества гражданина",
                                "url": "/bankruptmessages/00000000-0000-4000-9000-000000000003"
                            },
                            {
                                "category": "О лице",
                                "number_date": "1000002 от 23.01.2018",
                                "title": "Сообщение о собрании кредиторов",
                                "url": "/bankruptmessages/00000000-0000-4000-9000-000000000004"
                            },
                            {
                                "category": "О лице",
                                "number_date": "1000003 от 14.11.2017",
                                "title": "Уведомление о получении требований кредитора",
                                "url": "/bankruptmessages/00000000-0000-4000-9000-000000000005"
                            }
                        ]
                    }
                ]
            },
            "taskId": "00000000-0000-4000-9000-000000000007",
            "dateupdated": "2025-12-06 17:05:55"
        }
    }
}
```

---
