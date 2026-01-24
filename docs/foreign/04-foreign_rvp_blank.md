---
title: "foreign_rvp_blank — проверка РВП (бланк)"
description: "Метод NEWDB foreign_rvp_blank для проверки разрешения на временное проживание (бланк) иностранного гражданина."
canonical_url: https://newdb.net/docs/foreign/04-foreign_rvp_blank/
meta:
  - name: keywords
    content: "NEWDB API, foreign_rvp_blank, РВП, бланк, иностранные граждане"
  - property: og:title
    content: "Проверка РВП (бланк) — метод foreign_rvp_blank"
  - property: og:description
    content: "Описание запроса, схемы и ответа метода foreign_rvp_blank для проверки РВП."
---

# foreign_rvp_blank — РВП (бланк)

POST `https://api.newdb.net/v2`

Метод выполняет проверку разрешения на временное проживание (бланк) иностранного гражданина по данным документа и ФИО.

## Заголовки
```
Content-Type: application/json
X-API-KEY: <your_token>
```

## Входная схема (request)
```json
{
  "params": {
    "method": "foreign_rvp_blank",
    "doctype": "rvp_blank",
    "firstname": "string",
    "lastname": "string",
    "secondname": "string",
    "doc_seria": "string",
    "doc_number": "string",
    "id_doc_seria": "string",
    "id_doc_number": "string",
    "dob": "YYYY-MM-DD",
    "country": "ru"
  },
  "requestId": "optional-string"
}
```


## Пояснения к полям
- `doc_seria` и `doc_number` — реквизиты документа, который проверяем.
- `blank_seria` и `blank_number` — серия и номер бланка.
- `id_doc_seria` и `id_doc_number` — серия и номер документа, удостоверяющего личность.

## Пример запроса
```http
POST /v2 HTTP/1.1
Host: api.newdb.net
Content-Type: application/json
X-API-KEY: YOUR_TOKEN

{
  "params": {
    "method": "foreign_rvp_blank",
    "doctype": "rvp_blank",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "secondname": "Алишер Угли",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "dob": "1985-12-01",
    "country": "ru"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

## Пример ответа
```json
{
  "params": {
    "method": "foreign_rvp_blank",
    "doctype": "rvp_blank",
    "firstname": "Рустам",
    "lastname": "Каримов",
    "secondname": "Алишер Угли",
    "doc_seria": "82",
    "doc_number": "0000000001",
    "id_doc_seria": "FA",
    "id_doc_number": "0000001",
    "dob": "1985-12-01",
    "country": "ru",
    "newdb_qid": "EJkZIMOh1Iy9MygC"
  },
  "requestId": "00000000-0000-4000-9000-000000000001",
  "datecreated": "2026-01-18 17:49:25",
  "state": "complete",
  "balance": 9868,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "foreign_rvp_blank": {
      "taskId": "00000000-0000-4000-9000-000000000002",
      "dateupdated": "2026-01-18 17:49:57",
      "result": {
        "status": 200,
        "data": [
          {
            "doc_status": "Данные не найдены"
          }
        ]
      }
    }
  }
}
```

## x-ai (метаданные для AI)
```json
{
  "tools": [
    {
      "name": "foreign_rvp_blank",
      "description": "Проверка разрешения на временное проживание (РВП, бланк) иностранного гражданина по данным документа и ФИО.",
      "input_schema": {
        "method": "string (foreign_rvp_blank)",
        "doctype": "string (rvp_blank)",
        "firstname": "string",
        "lastname": "string",
        "secondname": "string",
        "doc_seria": "string",
        "doc_number": "string",
        "id_doc_seria": "string",
        "id_doc_number": "string",
        "dob": "string (YYYY-MM-DD)",
        "country": "string (ru)",
        "requestId": "string (optional)"
      },
      "output_schema": {
        "requestId": "string",
        "datecreated": "string (YYYY-MM-DD HH:MM:SS)",
        "state": "string (complete|processing|error)",
        "results": {
          "foreign_rvp_blank": {
            "taskId": "string",
            "dateupdated": "string (YYYY-MM-DD HH:MM:SS)",
            "result": {
              "status": "number (HTTP status)",
              "data": [
                {
                  "doc_status": "string"
                }
              ]
            }
          }
        }
      },
      "example": {
        "request": {
          "params": {
            "method": "foreign_rvp_blank",
            "doctype": "rvp_blank",
            "firstname": "Рустам",
            "lastname": "Каримов",
            "secondname": "Алишер Угли",
            "doc_seria": "82",
            "doc_number": "0000000001",
            "id_doc_seria": "FA",
            "id_doc_number": "0000001",
            "dob": "1985-12-01",
            "country": "ru"
          },
          "requestId": "00000000-0000-4000-9000-000000000001"
        },
        "response": {
          "requestId": "00000000-0000-4000-9000-000000000001",
          "state": "complete",
          "results": {
            "foreign_rvp_blank": {
              "result": {
                "status": 200,
                "data": [
                  {
                    "doc_status": "Данные не найдены"
                  }
                ]
              }
            }
          }
        }
      },
      "headers_required": ["X-API-KEY"]
    }
  ],
  "policy": "Если пользователь просит проверить РВП (бланк) — используйте метод foreign_rvp_blank и верните статус по документу."
}
```
