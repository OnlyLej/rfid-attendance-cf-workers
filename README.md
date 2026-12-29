<div align="center">

<img src="https://raw.githubusercontent.com/OnlyLej/rfid-attendance-portal/main/app/icon.svg" alt="RFID Attendance icon" width="120" />

# 💬 RFID Attendance: Messenger Bot

### Your child tapped in. You know it.

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![D1](https://img.shields.io/badge/Cloudflare-D1-f38020?style=for-the-badge&logo=sqlite&logoColor=white)
![Messenger](https://img.shields.io/badge/Messenger-Bot-0866FF?style=for-the-badge&logo=messenger&logoColor=white)
![Workers AI](https://img.shields.io/badge/Workers-AI-8b5cf6?style=for-the-badge)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20TL-22c55e?style=for-the-badge)
![Last commit](https://img.shields.io/github/last-commit/OnlyLej/rfid-attendance-cf-workers?style=for-the-badge)

</div>

> [!IMPORTANT]
> **Archived.** This is now combined into [ridap-api](https://github.com/OnlyLej/ridap-api) and is kept for reference.

> [!CAUTION]
> Never commit `PAGE_TOKEN`, `APP_SECRET` or `BOT_SECRET`. Store them with `wrangler secret put`.

> [!WARNING]
> `/setup` and `/check` take `BOT_SECRET` in the URL, so it can end up in browser history and logs. Don't share those links.

## ✨ Features

- IN / OUT alerts to parents using Meta utility templates, with a plain-message fallback
- Consent step (Terms and Privacy) before anything else
- Register a child by LRN, approved by the school with a verification code
- One-time Yes/No confirmations that expire after 5 minutes
- AI helper limited to the attendance service, 10 questions per hour
- English and Tagalog

Student records live in Apps Script. D1 only holds AI question times and pending confirmations.

## 🔗 Endpoints

| Path | Method | Purpose |
|---|---|---|
| `/webhook` | GET / POST | Meta verification and signed events |
| `/notify` | POST | Alerts from Apps Script (`X-Bot-Secret` header) |
| `/setup?key=` | GET | Set menu, subscribe Page, create templates |
| `/check?key=` | GET | Diagnose the setup |
| `/status` | GET | Uptime check |

## ⚙️ Configuration

**Secrets**

| Name | Purpose |
|---|---|
| `PAGE_TOKEN` | Page access token |
| `APP_SECRET` | Verifies webhook signatures |
| `VERIFY_TOKEN` | Webhook verification |
| `BOT_SECRET` | Shared with Apps Script |
| `GAS_URL` | Apps Script deployment URL |

**Variables:** `PAGE_ID`, `TEMPLATE_NAME`, and optionally `IMAGE_BASE`, `AI_MODEL`

**Bindings:** D1 as `DB`, Workers AI as `AI`

```toml
name = "rfid-attendance-cf-workers"
main = "worker.js"
compatibility_date = "2026-12-01"

[vars]
PAGE_ID = "YOUR_PAGE_ID"
TEMPLATE_NAME = "attendance_alert"

[[d1_databases]]
binding = "DB"
database_name = "attendance-bot"
database_id = "YOUR_DATABASE_ID"

[ai]
binding = "AI"
```

## 🚀 Deploy

```bash
npx wrangler d1 create attendance-bot   # copy the ID into wrangler.toml
npx wrangler secret put PAGE_TOKEN      # repeat for each secret
npx wrangler deploy
```

Then:

1. In the Meta app, set the webhook to `https://YOUR_WORKER/webhook` with your `VERIFY_TOKEN`.
2. Open `/setup?key=YOUR_BOT_SECRET` once.
3. Open `/check?key=YOUR_BOT_SECRET` to confirm everything works.

> [!IMPORTANT]
> Card images load from `https://ridap.qzz.io/bot` (the portal's `public/bot` folder). If bot protection blocks them, allow `/bot/*` or set `IMAGE_BASE`.

## 🧩 The Ecosystem

[![Portal](https://img.shields.io/badge/repo-Web_Portal-000000?style=for-the-badge&logo=nextdotjs)](https://github.com/OnlyLej/rfid-attendance-portal)
[![API](https://img.shields.io/badge/repo-API-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/OnlyLej/ridap-api)
[![PCB](https://img.shields.io/badge/repo-PCB-16a34a?style=for-the-badge&logo=kicad&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-pcb)
[![ESP32](https://img.shields.io/badge/repo-ESP32-e7352c?style=for-the-badge&logo=espressif&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-esp)
[![Bot](https://img.shields.io/badge/archived-Messenger_Bot-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-cf-workers)
[![Script](https://img.shields.io/badge/archived-Apps_Script-4285F4?style=for-the-badge&logo=googleappsscript&logoColor=white)](https://github.com/OnlyLej/rfid-attendance-gs)
