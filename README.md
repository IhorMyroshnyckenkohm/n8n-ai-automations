# n8n + AI автоматизації — портфоліо

Ігор Мирошниченко · PHP/Laravel-розробник · [LinkedIn](https://www.linkedin.com/in/ihor-myr/) · [Telegram](https://t.me/IhorMyr)

## ▶ Спробувати без реєстрації

**[ihormyroshnyckenkohm.github.io/n8n-ai-automations](https://ihormyroshnyckenkohm.github.io/n8n-ai-automations/)** — усі сценарії можна потестувати прямо на сторінці:

| Що спробувати | Що побачите |
|---|---|
| **1. Заявки з сайту:** натисніть «Корпоративне замовлення» → «Надіслати» | Категорію, пріоритет, короткий зміст і чернетку відповіді; маршрут заявки по кроках |
| **2. Опис товару:** оберіть приклад → «Згенерувати» | SEO-назву, вигляд у Google, HTML-опис і JSON-LD |
| **3. AI-агент:** «1250 євро в гривнях», потім «А в доларах?» | Відповідь з офіційним курсом НБУ і список інструментів, які викликав агент |
| **4. Моніторинг:** приклад сповіщення | Формат алерту, який приходить у Telegram при збої |

Набір production-ready сценаріїв n8n, у яких LLM (Google Gemini API) вбудований у реальні бізнес-процеси: обробка заявок, генерація контенту для e-commerce, AI-агент з інструментами та моніторинг помилок.
Кожен сценарій має валідацію вхідних даних, обробку збоїв моделі (fallback замість падіння), повтори HTTP-запитів і окремий вузол `Config`, тож переноситься в інше середовище без правок логіки.

| # | Сценарій | Що демонструє |
|---|----------|---------------|
| 1 | [AI Lead Triage](workflows/01_ai_lead_triage.json) | Webhook, валідація, LLM-класифікація зі структурованою JSON-відповіддю, розгалуження, Google Sheets, Telegram, HTTP-відповіді 200/400 |
| 2 | [AI Product Content](workflows/02_ai_product_content.json) | Пакетна обробка з rate limit, SEO-контент і Schema.org JSON-LD, запис назад у таблицю, звіт про помилки |
| 3 | [Telegram AI Agent](workflows/03_telegram_ai_agent.json) | AI-агент (tool use): пам'ять розмови на чат, виклик зовнішнього API (НБУ), калькулятор, Wikipedia |
| 4 | [Error Monitor](workflows/04_error_monitor.json) | Централізований Error Workflow: алерт у Telegram з вузлом, текстом помилки та посиланням на виконання |
| 5 | [Public Demo API](workflows/05_public_demo_api.json) | Публічні вебхуки для демо-сторінки: генерація опису товару і чат з агентом, CORS, обмеження вводу |

---

## 1. AI Lead Triage — заявки з сайту

![01_lead_triage](screenshots/01_lead_triage.png)

```
Webhook → Config → Validate → [невалідно → 400]
                            → Gemini: класифікація → Parse JSON → [спам → ignored]
                                                               → Google Sheets → 200 OK
                                                                               → [high] → Telegram менеджеру
```

Gemini повертає JSON (`responseMimeType: application/json`) `{category, priority, language, summary, reply_draft}`. Якщо модель відповіла не JSON, заявка не губиться: вона позначається `priority: high` для ручної перевірки.

**Перевірка:**
```bash
curl -X POST https://<instance>.app.n8n.cloud/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"Олена","email":"olena@example.com","source":"landing","message":"Хочемо замовити 300 подарункових наборів для корпоративу до 20 грудня, потрібен рахунок для ТОВ"}'
# → {"ok":true,"category":"sales","priority":"high"}
```

## 2. AI Product Content — контент для інтернет-магазину

![02_product_content](screenshots/02_product_content.png)

Щодня о 09:00 (або вручну) бере з Google Sheets товари зі статусом `new`, генерує SEO-назву, HTML-опис, meta description і Schema.org `Product` JSON-LD, записує результат у ту саму таблицю та надсилає звіт у Telegram. Обмеження `max_products` захищає від випадкових витрат на API, а пауза між запитами — від rate limit. Шаблон таблиці: [`samples/products.csv`](samples/products.csv).

## 3. Telegram AI Agent

![03_telegram_agent](screenshots/03_telegram_agent.png)

AI-агент на Gemini з пам'яттю (окремо для кожного `chat.id`). Сам вирішує, який інструмент викликати:
- **NBU exchange rate** — офіційний курс валют через публічний API Нацбанку (параметр формує модель через `$fromAI`);
- **Calculator** — точні обчислення замість «вгадування» цифр;
- **Wikipedia** — довідкові факти.

Приклад: *«Скільки буде 1250 євро в гривнях за курсом НБУ?»* → агент бере курс EUR, множить у калькуляторі та відповідає.

## 4. Error Monitor

![04_error_monitor](screenshots/04_error_monitor.png)

Підключається до будь-якого сценарію через *Settings → Error workflow*. Будь-яке падіння одразу приходить у Telegram, тож сценарій не зупиниться непомітно.

---

## Як запустити

1. n8n → **Workflows → Import from File** → обрати JSON із папки `workflows/`.
2. Креденшли:
   - **Google Gemini (PaLM) API:** ключ з [aistudio.google.com](https://aistudio.google.com/apikey) (є безкоштовний ліміт). Один креденшл для всіх трьох сценаріїв.
   - **Google Sheets:** OAuth2 («Sign in with Google»).
   - **Telegram:** токен бота від @BotFather.
3. Заповнити вузол **Config** (посилання на таблицю, `chat_id`, назва компанії).
4. Аркуші таблиці: `Leads` (колонки з [`samples/leads.csv`](samples/leads.csv)) та `Products` (з [`samples/products.csv`](samples/products.csv)).

**Стек:** n8n · Google Gemini API · LangChain Agent · Google Sheets API · Telegram Bot API · REST/JSON · JavaScript (Code nodes)
