# OYSHA AI Business Assistant - Link: https://growth-workspace-development.up.railway.app/

A mobile owner's dashboard for online shops and home bakeries in Uzbekistan. The interface is in Uzbek and Russian. The website and the Telegram bot share one PostgreSQL database: catalog, orders, receipts and finances.

## About

Built at the **[MarsIT hackathon]** hackathon (November, 2026).
The whole project, from the idea and architecture to the code, tests and documentation, was created with AI tools (Claude, ChatGPT). My role: defining the task, making decisions, reviewing and running the result.

## Features

| Section | What it does |
| --- | --- |
| **Telegram auto-replies** | Answers customers about the catalog, prices and FAQ (uz/ru). If it is not sure, or the customer asks for a "special order", it pauses the chat and hands it over to the owner. |
| **Receipts and payments** | Accepts screenshots, AI reads the amount, date and transaction number and creates a draft. The owner gets a Telegram notification. **A customer's payment is always confirmed manually** after checking the account. |
| **Finance** | Orders, advances, balances, income and expenses. The same receipt is never recorded twice. |
| **Marketing** | Frequent customer questions and posters: a branded template (no AI) or an AI photo. |
| **Team** | Invitations for staff with "finance" and "marketing" roles. Access can be revoked. |
| **Plan** | Free: 5 posts per month. Starter: 48,000 UZS for 30 days, 30 posts. Activation is manual for now (Payme later). |

The old bot and its panel (`/legacy`) run alongside the new dashboard.

## Tech stack

Python 3.12 · FastAPI · aiogram (Telegram Business) · PostgreSQL/Supabase (RLS) · Railway · AI through an OpenAI-compatible API (Gemini, OpenAI).

## Quick start

You need Python 3.12 and PostgreSQL 15+ (an empty test database).

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # set DATABASE_URL
set -a; . ./.env; set +a
for f in supabase/migrations/*.sql; do psql "$DATABASE_URL" -v ON_ERROR_STOP=1 -1 -f "$f"; done
GROWTH_DEMO=1 RUN_BOT=0 python dashboard.py
```

Open [http://localhost:8000](http://localhost:8000) and click "Open demo shop". The demo works without email or AI keys.

Migrations are applied **once**, strictly in the order of the file names.

## Environment variables

Secrets are stored only in Railway variables or in a local `.env`. Never commit the `.env` file.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection (with TLS) for a restricted application user |
| `DATABASE_CA_FILE` | For a direct Supabase connection: `growth/assets/supabase-root-2021.crt` |
| `SESSION_SECRET` | A long random string, the same between restarts |
| `COOKIE_SECURE` | `1` on the production server (HTTPS) |
| `PUBLIC_APP_URL` | Public HTTPS address of the site |
| `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` | Email login (Supabase Auth) |
| `SUPABASE_STORAGE_KEY` | Optional: store files in Supabase Storage instead of PostgreSQL |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_TEXT_MODEL` | AI for receipts, message classification and summaries. Gemini example: `https://generativelanguage.googleapis.com/v1beta/openai/` |
| `OPENAI_API_KEY` | Needed only for AI photos in posters (`OPENAI_IMAGE_MODEL`, default `gpt-image-1`). Without it, posters are made from a template. If `LLM_API_KEY` is empty, it is also used for text. |
| `BOT_TOKEN`, `RUN_BOT`, `BUSINESS_ONLY` | Telegram bot. For the pilot: `RUN_BOT=1`, `BUSINESS_ONLY=1` |
| `DASHBOARD_URL` | Address of the old panel (`…/legacy`) for the link from the bot |
| `GROWTH_DEMO` | `1` allows demo sessions, `0` requires login |
| `STARTER_PRICE_UZS`, `STARTER_VISUAL_LIMIT` | Price and post limit of the Starter plan |
| `GROWTH_ADMIN_DATABASE_URL` | Operator only: `growth.admin` commands |

> The free Gemini plan may use requests to improve Google products. Test with made-up data, and use a paid plan with real customers.

## Deployment (Railway)

1. Connect the repository (`main` branch). Railway builds the image from the `Dockerfile`.
2. One replica, health check `/health`, sleep mode off, `COOKIE_SECURE=1`.
3. Add the variables from the table above.
4. Grant rights to the worker database user (a user without owner rights and without `BYPASSRLS`):

```bash
psql "$ADMIN_URL" -v ON_ERROR_STOP=1 -v runtime_role=growth_web -f ops/runtime_grants.sql
```

Do not expose the `growth` schema through the public Data API.

## Connecting the Telegram bot

1. In BotFather, create a bot and enable **Business Mode**. The shop owner needs Telegram Premium.
2. In Telegram: Settings → Telegram for Business → Chatbots → add the bot and allow it to reply.
3. The service logs show a line `Pending Business connection …` with the connection ID and the owner ID.
4. Link the connection (the shop ID is shown in the site settings):

```bash
python -m growth.admin connect BUSINESS_UUID CONNECTION_ID OWNER_TELEGRAM_ID
```

5. The owner presses **/start** in the bot once, otherwise payment notifications will not arrive.
6. Check from a second account: a price question, a "special order" request (the chat will be paused), a payment screenshot (a draft will appear).

A connection alone does not enable a shop: the operator always links it after checking the IDs.

## Subscription payment

Manual for now. After checking that the money arrived and the amount matches:

```bash
python -m growth.admin activate BUSINESS_UUID INVOICE_UUID 48000 PROVIDER_REFERENCE
```

Test invoices and confirmations are not counted in the shop's revenue.

## Tests

```bash
pip install pytest pytest-asyncio
TEST_POSTGRES_URL=postgresql://USER@localhost:5432/postgres python -m pytest -q tests
```

You only need a one-time local PostgreSQL. The tests create and delete temporary databases and roles themselves.

## Project structure

```
dashboard.py         website entry point (FastAPI)
growth/              new dashboard: api, telegram, media (AI, posters), finance, billing, auth, admin
static/growth/       dashboard interface
supabase/migrations  database schema and access policies
ops/                 rights for the worker database user
bot.py, db.py, …     old bot and its panel (/legacy)
tests/               integration tests
```

## Roadmap

Smart customer replies from the catalog and FAQ · AI analyst (marketing, production, finance) · more poster templates · automatic payment through Payme/Click.

### Developer statistics

Open Supabase → SQL Editor and run:

```sql
select * from growth.developer_statistics order by day desc;
select count(*) as registered,
       count(*) filter(where email_confirmed_at is not null) as confirmed
from auth.users;
```

The report is closed to site users. It shows home page opens, browsers per day, registrations and confirmed accounts by registration date. The time zone is Asia/Dushanbe. Visits are collected from the moment this version is installed. Registrations are counted from Supabase Auth, including accounts created earlier. Demo shops do not create Supabase Auth accounts.

The signed `growth_visitor` cookie lives for 30 days. The daily browser hash is stored separately from accounts. Clearing cookies or using another browser increases the counter, so `daily_browsers` is an estimate of the number of visitors. Repeated opens increase `page_views`. Known bots are filtered by User-Agent, but some bots may still be counted. IP addresses, emails, passwords, confirmation URLs and question texts are not written to the visits table.

Apply the migrations and give the server role only EXECUTE on the function `growth.record_site_visit(date,text)` from `ops/runtime_grants.sql`.

### Personal screenshots through Telegram

In "Finance → More → Via Telegram", a user with the owner or finance role gets a one-time link to the already configured bot. The link is valid for 15 minutes. After Start, they can send a photo or a JPG/PNG/WebP file up to 8 MiB in a private chat. A caption "income", "daromad" or "доход" creates an income draft, and other images create an expense draft. The recognized data and the original image appear in Finance. The financial record is created after a check on the website. A repeated image is not added again. The link can be disconnected in the same place. This needs `BOT_TOKEN` and `RUN_BOT=1`. `BUSINESS_ONLY=1` serves Telegram Business and personal upload at the same time. A second polling process for the same token must not be started. Apply the `telegram_uploads` migration and `runtime_grants.sql`.
