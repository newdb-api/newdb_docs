---
title: "pledge_person — проверка залогов и обременений по физлицу"
description: "Метод NEWDB pledge_person ищет сведения о залогах и иных обременениях физического лица по ФИО и дате рождения в реестре ФНП и Федресурсе."
canonical_url: https://newdb.net/docs/fiz/06-pledge_person/
meta:
  - name: keywords
    content: "NEWDB API, pledge_person, залог, обременение, ФНП, Федресурс, проверка физлица"
  - property: og:title
    content: "Проверка залогов и обременений физлица — метод pledge_person"
  - property: og:description
    content: "Получите данные ФНП и Федресурса по залогам, лизингу и обременениям физического лица по ФИО и дате рождения через API NEWDB."
---

# pledge_person — Проверка залогов и обременений (ФНП + Федресурс)

POST `https://api.newdb.net/v2`

Метод выполняет поиск сведений о залогах, лизинге и других обременениях в отношении физического лица.  
Используются данные:

- **ФНП** — Реестр уведомлений о залоге движимого имущества;
- **Федресурс** — сообщения о возникновении прав залога, договорах лизинга и других обременениях.

Поиск осуществляется по ФИО и дате рождения физического лица, или ИНН. 
День рождения является не обязательным параметром, используется для фильтрации релевантных записей.



## Смотри также

- [Комплексная проверка по паспорту](04-complex_by_passport.md) — объединённый отчёт по всем источникам для физлица
- [Проверка по VIN](../property/03-pledge_vin.md) — поиск залогов и обременений по номеру VIN автомобиля
- [Проверка по ID/VIN](../property/02-pledge_property.md) — поиск залогов и обременений по идентификатору или VIN предмета

---

## Заголовки

```text
Content-Type: application/json
X-API-KEY: <your_token>
```

## Пример запроса
POST /v2 HTTP/1.1
Host: api.newdb.net
Content-Type: application/json
X-API-KEY: YOUR_TOKEN
```json
{
  "params": {
    "firstname": "Сергей",
    "lastname": "Петров",
    "secondname": "Андреевич",
    "country": "ru",
    "datebirth": "1985-05-10",
    "method": "pledge_person"
  },
  "requestId": "00000000-0000-4000-9000-000000000001"
}
```

##Пример ответа 

```json
{
  "params": {
    "firstname": "Сергей",
    "lastname": "Петров",
    "secondname": "Андреевич",
    "country": "ru",
    "datebirth": "1985-05-10",
    "method": "pledge_person",
    "newdb_qid": "EOgIIM29hqGwMygC"
  },
  "requestId": "00000000-0000-4000-9000-000000000002",
  "datecreated": "2025-12-09 20:21:09",
  "state": "complete",
  "balance": 9928,
  "tasks": 1,
  "is_repeat": false,
  "results": {
    "pledge_person": {
      "result": {
        "status": 200,
        "data": [
          {
            "fnp": [
              {
                "source": "ФНП",
                "registry": "Реестр уведомлений о залоге движимого имущества",
                "message_number_and_date": "2025-000-000000-002 от 24.11.2025",
                "reference_number": "2025-000-000000-002",
                "message_type": "Возникновение залога",
                "pledge_subject_ids_raw": "Y4K0000000B000006",
                "pledgor": "СЕРГЕЙ АНДРЕЕВИЧ ПЕТРОВ",
                "pledgee": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"АЛЬФА-БАНК\"",
                "guid": "00000000-0000-4000-8000-000000000202",
                "fnp_url": "https://www.reestr-zalogov.ru/search/notification/00000000-0000-0000-0000-000000000000",
                "json_extra": {
                  "registrationTime": "2025-11-24T11:04:56",
                  "referenceNumber": "2025-000-000000-002",
                  "guid": "00000000-0000-4000-8000-000000000202",
                  "pledgors": [
                    "СЕРГЕЙ АНДРЕЕВИЧ ПЕТРОВ"
                  ],
                  "pledgees": [
                    "АКЦИОНЕРНОЕ ОБЩЕСТВО \"АЛЬФА-БАНК\""
                  ],
                  "subjects": [
                    "Y4K0000000B000006"
                  ],
                  "fnpUrl": "https://www.reestr-zalogov.ru/search/notification/00000000-0000-0000-0000-000000000000"
                },
                "pledgor_detail_raw": "СЕРГЕЙ АНДРЕЕВИЧ ПЕТРОВ, 10.05.1985",
                "pledgor_detail_name": "СЕРГЕЙ АНДРЕЕВИЧ ПЕТРОВ",
                "pledgor_detail_birthdate": "10.05.1985"
              }
            ],
            "fedresurs": [
              {
                "source": "Федресурс",
                "message_number_and_date": "10000001 от 15.08.2023",
                "message_number": "10000001",
                "message_url": "https://fedresurs.ru/sfactmessages/00000000-0000-0000-0000-000000000000",
                "message_type": "Заключение договора финансовой аренды (лизинга)",
                "lessee": "Петров Сергей Андреевич",
                "lessor": "ООО \"ГРИНФИНАНС МА\"",
                "found_in_message": "... Сергей Андреевич Договор: 000/00/23-А от 17.03.2023 Предмет финансовой аренды: , 0106008 Автомобили, Volkswagen, Polo, VIN XW8ZZZ000Z0000005 Срок ...",
                "links": [
                  {
                    "text": "10000001 от 15.08.2023",
                    "url": "https://fedresurs.ru/sfactmessages/00000000-0000-0000-0000-000000000000"
                  }
                ],
                "encumbrance_guid": "00000000-0000-4000-8000-000000000203",
                "encumbrance_publish_date": "2023-08-15T10:10:28.393",
                "encumbrance_type": "FinancialLeaseContract",
                "encumbrance_highlights_raw": [
                  "<res>Сергей</res> <res>Андреевич</res>\nДоговор: 000/00/23-А от  17.03.2023\nПредмет финансовой аренды: , 0106008 Автомобили, Volkswagen, Polo, VIN XW8ZZZ000Z0000005\nСрок",
                  "ООО \"ГРИНФИНАНС МА\", ОГРН: 1166313123822, ИНН: 6330073199\nЛизингодатель: ООО \"ГРИНФИНАНС МА\", ОГРН: 1166313123822, ИНН: 6330073199\nЛизингополучатель: <res>Петров</res>"
                ],
                "encumbrance_highlights_text": "<res>Сергей</res> <res>Андреевич</res>\nДоговор: 000/00/23-А от  17.03.2023\nПредмет финансовой аренды: , 0106008 Автомобили, Volkswagen, Polo, VIN XW8ZZZ000Z0000005\nСрок\nООО \"ГРИНФИНАНС МА\", ОГРН: 1166313123822, ИНН: 6330073199\nЛизингодатель: ООО \"ГРИНФИНАНС МА\", ОГРН: 1166313123822, ИНН: 6330073199\nЛизингополучатель: <res>Петров</res>",
                "encumbrance_message_url": "https://fedresurs.ru/message/00000000-0000-0000-0000-000000000000",
                "json_extra": {
                  "number": "10000001",
                  "guid": "00000000-0000-4000-8000-000000000203",
                  "publishDate": "2023-08-15T10:10:28.393",
                  "type": "FinancialLeaseContract",
                  "lessee": {
                    "guid": "00000000-0000-4000-8000-000000000204",
                    "type": "Person",
                    "role": "Lessee",
                    "isHidden": false,
                    "name": "Петров Сергей Андреевич"
                  },
                  "lessor": {
                    "guid": "00000000-0000-4000-8000-000000000205",
                    "type": "Company",
                    "role": "Lessor",
                    "isHidden": false,
                    "name": "ООО \"ГРИНФИНАНС МА\"",
                    "inn": "6330073199",
                    "ogrn": "1166313123822"
                  },
                  "highlights_text": "<res>Сергей</res> <res>Андреевич</res> ... Лизингополучатель: <res>Петров</res>",
                  "message_url": "https://fedresurs.ru/message/00000000-0000-0000-0000-000000000000"
                }
              },
              {
                "source": "Федресурс",
                "message_number_and_date": "10000002 от 05.06.2023",
                "message_number": "10000002",
                "message_url": "https://fedresurs.ru/sfactmessages/00000000-0000-0000-0000-000000000000",
                "message_type": "Возникновение права залога",
                "lessee": "",
                "lessor": "",
                "found_in_message": "Реестр_предоставленных_займов_МФО на 23.05.2023.xlsx",
                "links": [
                  {
                    "text": "10000002 от 05.06.2023",
                    "url": "https://fedresurs.ru/sfactmessages/00000000-0000-0000-0000-000000000000"
                  }
                ],
                "encumbrance_guid": "00000000-0000-4000-8000-000000000206",
                "encumbrance_publish_date": "2023-06-05T10:00:21.51",
                "encumbrance_type": "CreationRightOfPledge2",
                "encumbrance_highlights_raw": [],
                "encumbrance_highlights_text": "",
                "encumbrance_message_url": "https://fedresurs.ru/message/00000000-0000-0000-0000-000000000000",
                "json_extra": {
                  "number": "10000002",
                  "guid": "00000000-0000-4000-8000-000000000206",
                  "publishDate": "2023-06-05T10:00:21.51",
                  "type": "CreationRightOfPledge2",
                  "highlights_text": "",
                  "message_url": "https://fedresurs.ru/message/00000000-0000-0000-0000-000000000000"
                }
              }
            ],
            "fnp_urls": [
              "https://www.reestr-zalogov.ru/search/notification/00000000-0000-0000-0000-000000000000",
              "https://www.reestr-zalogov.ru/search/notification/00000000-0000-0000-0000-000000000000",
              "https://www.reestr-zalogov.ru/search/notification/00000000-0000-0000-0000-000000000000"
            ]
          }
        ]
      },
      "dateupdated": "2025-12-09 20:22:25"
    }
  }
}

```

## Пример ответа (данные не найдены )

```json 
{
  "state": "complete",
  "results": {
    "pledge_person": {
      "result": {
        "status": 200,
        "data": []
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
      "name": "pledge_person",
      "description": "Проверка залогов, лизинга и иных обременений, связанных с физическим лицом, по ФИО и дате рождения. Используются данные ФНП (реестр залогов движимого имущества) и Федресурса.",
      "input_schema": {
        "firstname": "string — имя физлица",
        "lastname": "string — фамилия физлица",
        "secondname": "string — отчество физлица",
        "country": "string (ru)",
        "datebirth": "string (YYYY-MM-DD) — дата рождения",
        "method": "string (pledge_person)",
        "webhook": "string (URL для webhook, optional)",
        "requestId": "string (optional)"
      },
      "output_schema": {
        "state": "string (complete|processing|error)",
        "results": {
          "pledge_person": {
            "result": {
              "status": "number (HTTP status)",
              "data": [
                {
                  "fnp": [
                    {
                      "source": "string — источник (ФНП)",
                      "registry": "string — название реестра",
                      "message_number_and_date": "string — номер и дата уведомления",
                      "reference_number": "string — референс-номер уведомления",
                      "message_type": "string — тип сообщения (например, Возникновение залога)",
                      "pledge_subject_ids_raw": "string — идентификатор(ы) предмета залога",
                      "pledgor": "string — залогодатель (ФИО)",
                      "pledgee": "string — залогодержатель (банк/организация)",
                      "guid": "string — GUID уведомления",
                      "fnp_url": "string — ссылка на уведомление в реестре ФНП"
                    }
                  ],
                  "fedresurs": [
                    {
                      "source": "string — источник (Федресурс)",
                      "message_number_and_date": "string — номер и дата сообщения",
                      "message_number": "string — номер сообщения",
                      "message_url": "string — ссылка на карточку сообщения",
                      "message_type": "string — тип сообщения (лизинг, залог, прочее)",
                      "lessee": "string — лизингополучатель (ФИО), если есть",
                      "lessor": "string — лизингодатель/кредитор, если есть",
                      "found_in_message": "string — фрагмент текста, по которому найдено совпадение",
                      "links": [
                        {
                          "text": "string — текст ссылки",
                          "url": "string — URL сообщения"
                        }
                      ],
                      "encumbrance_guid": "string — GUID обременения",
                      "encumbrance_publish_date": "string — дата публикации (ISO)",
                      "encumbrance_type": "string — тип обременения",
                      "encumbrance_message_url": "string — ссылка на сообщение об обременении"
                    }
                  ],
                  "fnp_urls": [
                    "string — список ссылок на уведомления ФНП"
                  ]
                }
              ]
            }
          }
        }
      },
      "example": {
        "request": {
          "params": {
            "firstname": "Сергей",
            "lastname": "Петров",
            "secondname": "Андреевич",
            "country": "ru",
            "datebirth": "1985-05-10",
            "method": "pledge_person"
          },
          "requestId": "00000000-0000-4000-9000-000000000001"
        },
        "response_with_data": {
          "state": "complete",
          "results": {
            "pledge_person": {
              "result": {
                "status": 200,
                "data": [
                  {
                    "fnp": [
                      {
                        "source": "ФНП",
                        "registry": "Реестр уведомлений о залоге движимого имущества",
                        "message_number_and_date": "2025-000-000000-002 от 24.11.2025",
                        "pledgor": "СЕРГЕЙ АНДРЕЕВИЧ ПЕТРОВ",
                        "pledgee": "АКЦИОНЕРНОЕ ОБЩЕСТВО \"АЛЬФА-БАНК\""
                      }
                    ],
                    "fedresurs": [
                      {
                        "source": "Федресурс",
                        "message_number_and_date": "10000001 от 15.08.2023",
                        "message_type": "Заключение договора финансовой аренды (лизинга)",
                        "lessee": "Петров Сергей Андреевич",
                        "lessor": "ООО \"ГРИНФИНАНС МА\""
                      }
                    ]
                  }
                ]
              }
            }
          }
        },
        "response_empty": {
          "state": "complete",
          "results": {
            "pledge_person": {
              "result": {
                "status": 200,
                "data": []
              }
            }
          }
        }
      },
      "headers_required": ["X-API-KEY"]
    }
  ],
  "policy": "Если пользователь хочет проверить физлицо на залоги, лизинг, обременения или интересуется реестром залогов, ФНП, Федресурсом — используй метод pledge_person и верни найденные уведомления и сообщения."
}
```

