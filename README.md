# Мої автоматизації на n8n + AI

Привіт, я Ігор, PHP/Laravel-розробник ([LinkedIn](https://www.linkedin.com/in/ihor-myr/) · [Telegram](https://t.me/IhorMyr)).

Тут лежать сценарії n8n, які я зробив з Google Gemini: обробка заявок, генерація описів товарів, AI-агент з інструментами і сповіщення про помилки. До цього в Redoo Group я писав Workflow Designer для CRM (тригери, умови, дії), тож логіка n8n мені знайома, а тут я додав до неї AI.

## Спробувати наживо

Найпростіше відкрити сторінку: **[ihormyroshnyckenkohm.github.io/n8n-ai-automations](https://ihormyroshnyckenkohm.github.io/n8n-ai-automations/)**. Там усе підключено до мого n8n, реєструватися нічого не треба.

| Що натиснути | Що побачите |
|---|---|
| **Заявки:** «Корпоративне замовлення» → «Надіслати заявку» | Тип заявки, пріоритет, короткий зміст, чернетку відповіді і через які кроки вона пройшла |
| **Описи товарів:** будь-який приклад → «Згенерувати» | Як картка виглядатиме в Google, опис і JSON-LD |
| **AI-агент:** «1250 євро в гривнях», потім «А в доларах?» | Відповідь з курсом НБУ і які інструменти агент використав |
| **Помилки:** просто подивитись | Як виглядає сповіщення, яке приходить мені в Telegram |

## Що тут є

| # | Сценарій | Що в ньому |
|---|----------|------------|
| 1 | [AI Lead Triage](workflows/01_ai_lead_triage.json) | Вебхук, перевірка полів, класифікація через Gemini зі строгим JSON, умови, Google Sheets, Telegram, відповіді 200/400 |
| 2 | [AI Product Content](workflows/02_ai_product_content.json) | Пакетна обробка товарів з таблиці з паузами між запитами, SEO-тексти і Schema.org, запис назад у таблицю, звіт |
| 3 | [Telegram AI Agent](workflows/03_telegram_ai_agent.json) | Агент з пам'яттю для кожного чату і трьома інструментами: API НБУ, калькулятор, Wikipedia |
| 4 | [Error Monitor](workflows/04_error_monitor.json) | Error Workflow: повідомлення в Telegram з назвою сценарію, кроком і текстом помилки |
| 5 | [Public Demo API](workflows/05_public_demo_api.json) | Окремі вебхуки для демо-сторінки, щоб не чіпати робочі сценарії; CORS і обмеження довжини вводу |

У кожному сценарії я намагався закласти те, без чого автоматизація в реальному бізнесі довго не проживе: перевірку вхідних даних, повтори запитів, обробку випадку, коли модель відповіла не JSON (заявка тоді не губиться, а йде на ручну перевірку), і окремий вузол `Config`, щоб переносити сценарій без правок логіки.

---

## 1. Обробка заявок з сайту

![01_lead_triage](screenshots/01_lead_triage.png)

```
Webhook → Config → Validate → [невалідно → 400]
                            → Gemini: класифікація → Parse JSON → [спам → ignored]
                                                               → Google Sheets → 200 OK
                                                                               → [high] → Telegram
```

Gemini повертає `{category, priority, language, summary, reply_draft}` (через `responseMimeType: application/json`).

Перевірити з терміналу:
```bash
curl -X POST https://ihormyr.app.n8n.cloud/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"Олена","email":"olena@example.com","message":"Хочемо замовити 300 подарункових наборів до 20 грудня, потрібен рахунок для ТОВ"}'
```

## 2. Описи товарів

![02_product_content](screenshots/02_product_content.png)

Щодня о 09:00 (або вручну) сценарій бере з Google Sheets товари зі статусом `new`, пише SEO-назву, HTML-опис, meta description і JSON-LD `Product`, записує все назад і надсилає звіт у Telegram. `max_products` обмежує, скільки товарів обробляється за раз, щоб випадково не спалити ліміт API. Шаблон таблиці: [`samples/products.csv`](samples/products.csv).

З цікавого: у промпті був JSON-приклад, що закінчувався на `}}`, і n8n сприймав це як кінець виразу. Довелося розбити дужки пробілом.

## 3. AI-агент

![03_telegram_agent](screenshots/03_telegram_agent.png)

Агент на Gemini, пам'ять окремо для кожного чату. Інструменти:
- **NBU exchange rate** — курс з публічного API Нацбанку, код валюти агент підставляє сам через `$fromAI`;
- **Calculator** — щоб не рахував «на око»;
- **Wikipedia** — для фактів.

## 4. Сповіщення про помилки

![04_error_monitor](screenshots/04_error_monitor.png)

Підключається до будь-якого сценарію через *Settings → Error workflow*. Так я, наприклад, зловив перевантаження моделі (503) і перевів сценарії на `gemini-flash-lite-latest`.

---

## Як запустити у себе

1. n8n → **Workflows → Import from File** → JSON з папки `workflows/`.
2. Доступи:
   - **Google Gemini (PaLM) API** — ключ з [aistudio.google.com](https://aistudio.google.com/apikey), є безкоштовний ліміт;
   - **Google Sheets** — OAuth2 («Sign in with Google»);
   - **Telegram** — токен бота від @BotFather.
3. Заповнити вузол **Config**: посилання на таблицю, `chat_id`, назву компанії.
4. Аркуші `Leads` і `Products` з колонками з [`samples/`](samples/).

**Стек:** n8n · Google Gemini API · LangChain Agent · Google Sheets API · Telegram Bot API · REST/JSON · JavaScript
