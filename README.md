# 🎀 Arya Bot v4.0

Ek multifunctional Telegram bot — Kill System, RPG, Games, Economy, AI Chat aur bahut kuch!

---

## ✨ Features

- 🗡️ **Kill System** — Kill karo, revive karo, protect karo
- 🔰 **Protect** — 1d / 2d protection (2d sirf premium ke liye)
- 🦹 **Rob System** — Kisi ke coins churo!
- 🛡️ **Snepai Shield** — Owner de sakta hai permanent immunity
- 💰 **Economy** — Coins, daily, hourly, work
- 🎮 **Games** — RPS, Dice, Slots, Trivia, Tic Tac Toe
- ⚔️ **RPG** — Classes, Hunt, Shop, Inventory
- 💬 **AI Chat** — Gemini/OpenAI/Anthropic support
- 👑 **Owner Panel** — Admin panel DM mein
- 👮 **Admin Tools** — Warn, Kick, Mute, Ban

---

## 🚀 Free Deploy Karo

### Option 1 — Render.com (Recommended ⭐)

1. [github.com](https://github.com) pe account banao
2. New repository banao aur ye files upload karo
3. [render.com](https://render.com) pe free account banao
4. **New → Web Service → Connect GitHub repo** karo
5. Environment Variables mein add karo:
   - `BOT_TOKEN` = apna bot token
   - `GEMINI_API_KEY` = apni Gemini API key
6. **Deploy** karo — ho gaya! 🎉

### Option 2 — Railway.app

1. [railway.app](https://railway.app) pe GitHub se login karo
2. **New Project → Deploy from GitHub Repo** karo
3. Variables mein `BOT_TOKEN` aur `GEMINI_API_KEY` daalo
4. Deploy! ✅

### Option 3 — Koyeb.com (Free Forever)

1. [koyeb.com](https://koyeb.com) pe account banao
2. **Create App → GitHub** se connect karo
3. Environment variables set karo
4. Deploy karo!

### Option 4 — Docker (Kisi bhi server pe)

```bash
docker build -t arya-bot .
docker run -d \
  -e BOT_TOKEN="your_bot_token" \
  -e GEMINI_API_KEY="your_gemini_key" \
  arya-bot
```

---

## ⚙️ Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BOT_TOKEN` | ✅ Yes | @BotFather se milega |
| `GEMINI_API_KEY` | ✅ Yes | Google AI Studio se milega |
| `OWNER_ID` | Optional | Tumhara Telegram User ID |
| `AI_PROVIDER` | Optional | `gemini` / `openai` / `anthropic` (default: gemini) |

---

## 📖 Commands List

### 🗡️ Kill System
| Command | Description |
|---------|-------------|
| `/kill` | Reply karke kisi ko kill karo |
| `/revive` | Khud ko revive karo (500 coins) |
| `/kills` | Kill/death stats dekho |
| `/protect 1d` | 24h protection (300 coins) |
| `/protect 2d` | 48h protection (Premium only 👑) |

### 🦹 Rob System
| Command | Description |
|---------|-------------|
| `/rob <amount>` | Reply karke kisi ke coins churo |

### 💰 Economy
| Command | Description |
|---------|-------------|
| `/coins` | Balance dekho |
| `/daily` | Daily reward (100+ coins) |
| `/hourly` | Hourly reward (30+ coins) |
| `/work` | Work karo (25-80 coins) |
| `/give <amount>` | Reply karke coins gift karo |

### 🎮 Games
| Command | Description |
|---------|-------------|
| `/dice` | Dice roll |
| `/rps bot` | Rock Paper Scissors vs Bot |
| `/rps` (reply) | RPS vs User |
| `/trivia` | Quiz (+20 coins) |
| `/slots` | Slot machine |
| `/ttt` | Tic Tac Toe vs Bot |

### ⚔️ RPG
| Command | Description |
|---------|-------------|
| `/rpg` | RPG menu |
| `/hunt` | Monster se ladai |
| `/shop` | Items kharido |
| `/inventory` | Bag dekho |
| `/heal` | Potion use karo |
| `/setname` | Hero ka naam badlo |

### 💬 AI Chat
| Command | Description |
|---------|-------------|
| `/chat <msg>` | Arya se baat karo |
| `/clear` | Chat history clear |

### 👑 Owner Commands
| Command | Description |
|---------|-------------|
| `/premium <user_id>` | User ko premium do |
| `/addcoin <amount>` | Reply + coins add karo |
| `/give snepai shield` | Reply + Shield do |
| `/back snepai shield` | Reply + Shield wapas lo |
| `/adminpanel` | Owner panel (DM mein) |

### 👮 Admin Commands
| Command | Description |
|---------|-------------|
| `/warn` | User ko warn karo |
| `/kick` | User ko kick karo |
| `/mute [mins]` | User ko mute karo |
| `/unmute` | User ko unmute karo |
| `/ban` | User ko ban karo |
| `/unban <id>` | User ko unban karo |
| `/broadcast <msg>` | Sab users ko message |
| `/botstats` | Bot statistics |

---

## 🤖 AI Setup

**Google Gemini (Free):**
1. [aistudio.google.com](https://aistudio.google.com) pe jao
2. "Get API Key" karo — bilkul free!
3. `GEMINI_API_KEY` mein daalo

---

## 📞 Owner

Bot owner: **Kaanuu** 👑💕

---

*Made with ❤️ — Arya Bot v4.0*
