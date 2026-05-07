# 📊 Weekly Market Pulse — N8N Automation

A free, fully automated weekly digest that delivers **crypto market sentiment** and **live FX rates** straight to your Telegram every Monday at 8:00 AM — no manual effort, no cost.



## 🔧 N8N Workflow Structure

```
Schedule Trigger (Every Monday 8AM)
        │
        ├──→ [HTTP] Get Fear & Greed  ──→ Merge (Append)
        │        alternative.me API          │
        │                                    ↓
        └──→ [HTTP] Get FX Rates      → Code (JS) → Telegram
                 frankfurter.app API
```

> 📸 **N8N Workflow Canvas**
>
> ![N8N Workflow](./workflow.png)

---

## 📩 Telegram Output Example

> 📸 Example of the weekly message sent by the bot

![Telegram Output](./message.png)
---

## 🛠️ Tech Stack

| Tool | Role | Cost |
|---|---|---|
| [N8N](https://n8n.io) | Automation engine — connects all the pieces | Free (self-hosted) |
| [alternative.me](https://alternative.me/crypto/fear-and-greed-index/) | Fear & Greed Index API | Free, no key needed |
| [Frankfurter API](https://frankfurter.app) | Live FX exchange rates | Free, no key needed |
| [Telegram Bot API](https://core.telegram.org/bots) | Message delivery to your phone | Free |
| [Railway](https://railway.app) | Cloud hosting — keeps N8N running 24/7 | Free (~$0.50/mo, within $5 credit) |

---

## 🚀 How to use this yourself

### Prerequisites
- A free [N8N account](https://n8n.io) (cloud trial) or self-hosted instance
- A [Telegram](https://telegram.org) account
- (Optional) A free [Railway](https://railway.app) account for cloud hosting

### Step 1 — Create a Telegram Bot

1. Open Telegram and search for **@BotFather** (verified, blue tick)
2. Send `/newbot` and follow the prompts
3. Copy the **bot token** BotFather gives you
4. Send any message to your new bot, then open:
   ```
   https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
   ```
5. Find your **Chat ID** in the `"chat": { "id": ... }` field

### Step 2 — Import the workflow

1. Download `Weekly_Market_Pulse.json` from this repo
2. Open N8N → click **Add Workflow → Import from file**
3. Upload the JSON — all 6 nodes will appear

### Step 3 — Configure the Telegram node

1. Click the Telegram node
2. Click **Create new credential** → paste your bot token
3. Set the **Chat ID** field to your numeric Chat ID
4. Make sure the **Text** field is set to expression mode: `{{ $json.message }}`

### Step 4 — Activate

Click the **Active** toggle at the top of the workflow. Done — you'll receive your first message next Monday at 8:00 AM.

---

## ☁️ Hosting on Railway (optional but recommended)

Railway keeps N8N running 24/7 so your automation works even when your computer is off.

1. Sign up at [railway.app](https://railway.app) with GitHub
2. New Project → Deploy from Docker Image → `n8nio/n8n`
3. Add these environment variables:

   | Variable | Value |
   |---|---|
   | `N8N_ENCRYPTION_KEY` | any random 32-character string |
   | `N8N_USER_FOLDER` | `/tmp/n8n` |
   | `GENERIC_TIMEZONE` | `Europe/Berlin` (or your timezone) |

4. Settings → Networking → Generate Domain
5. Open the URL, create your account, re-import the workflow and re-add Telegram credentials
6. Flip the Active toggle — Railway takes over from here

---

## 🧠 How Railway fits in

Railway is purely infrastructure. Here's each component's role:

```
[ APIs ] ──data──→ [ N8N ] ──logic──→ [ Telegram ]
                      ↑
                  [ Railway ]
                (keeps N8N alive
                  24/7 for free)
```

- **N8N** = the brain (runs your workflow logic)
- **APIs** = the data sources (Fear & Greed + FX rates)
- **Telegram** = the delivery channel
- **Railway** = the electricity (just keeps the engine on)

---

## 📁 Files in this repo

```
/
├── Weekly_Market_Pulse.json   ← Import this into N8N
└── README.md                  ← This file
```

---

## 💡 Ideas to extend this

- Add **BTC/ETH price** via CoinGecko free API
- Add a **weekly high/low** for each currency
- Send to **email** instead of (or alongside) Telegram
- Add a **second workflow** that alerts you instantly if Fear & Greed drops below 20


Built with N8N + free APIs. Zero cost. Full automation.*
