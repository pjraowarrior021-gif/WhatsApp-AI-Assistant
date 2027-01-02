<p align="center">
  <img src="docs/images/hero-banner.jpg" alt="WhatsApp AI Assistant and Group Manager" width="100%" />
</p>

<h1 align="center">WhatsApp AI Assistant</h1>

<p align="center">
  A privacy-first WhatsApp bot and optional group manager built on Node.js, Express, and Google Gemini — designed to run on free-tier hosting without permanently storing messages.
</p>

<p align="center">
  <img alt="Node.js 20+" src="https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img alt="Google Gemini" src="https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=flat-square&logo=googlegemini&logoColor=white" />
  <img alt="Express 5" src="https://img.shields.io/badge/Express-5.x-111827?style=flat-square&logo=express&logoColor=white" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-EAB308?style=flat-square" /></a>
</p>

<p align="center">
  <a href="#quick-setup">Quick setup</a> ·
  <a href="#chat-commands">Commands</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="docs/GROUP-ADMIN.md">Group Admin Docs</a> ·
  <a href="#hosting">Hosting</a>
</p>

---

## Dashboard

<a href="docs/images/dashboard.png">
  <img src="docs/images/dashboard.png" alt="Mission Control dashboard showing uptime, model routing, privacy guards, and group admin controls" width="100%" />
</a>

Once the server is running, visit `http://localhost:3000/dashboard` to check uptime, model routing, privacy guard status, knowledge base controls, and group moderation settings.

## What it can do

- **Handles more than text:** Replies to messages, voice notes, images, PDFs/docs, YouTube links, Instagram reels, webpage summaries, and shared locations — with automatic model fallbacks if one hits a limit.
- **Everyday helpers:** Reminders (`/remind`), quick to-do lists (`/todo`), switchable personas (`coder`, `tutor`, `executive`), voice replies, image generation, and live web search grounding.
- **Opt-in group admin:** Six modular agents with per-group toggles, isolated group memory, an approval queue for high-impact actions, and an Emergency Stop switch. Details live in [docs/GROUP-ADMIN.md](docs/GROUP-ADMIN.md).
- **Monitoring built in:** Prometheus metrics at `GET /metrics`, structured JSON logs, request correlation IDs, and daily quota tracking (`/usage`).

> **Heads up on personal groups:** Group management relies on Baileys (an unofficial WhatsApp Web session), which carries a risk of account restrictions. Meta's official Cloud API does not support personal group chats.

## Chat commands

| Command                      | What it does                                                |
| :--------------------------- | :---------------------------------------------------------- |
| `/remind 10m <text>`         | Set a reminder (`10m`, `18:30`, or a specific date)         |
| `/todo` · `/todos` · `/done` | Add, view, or finish quick tasks                            |
| `/persona <mode>`            | Switch between `default`, `coder`, `tutor`, and `executive` |
| `/search on\|off`            | Turn live Google Search grounding on or off                 |
| `/voice on\|off`             | Toggle voice-note replies                                   |
| `/image <prompt>`            | Generate an image right in chat                             |
| `/usage`                     | Check how much of your daily quota is used                  |

## Privacy & safety

- **No permanent message storage:** Session history stays in RAM with TTL eviction and zero-content logs by default.
- **Automatic PII redaction:** Strips card numbers (with Luhn checks), Aadhaar IDs, CVVs, PINs, passwords, and OTPs before sending prompts to the model.
- **Strict webhook protection:** Timing-safe HMAC-SHA256 verification, phone number whitelist, dual rate limiting, and streaming media size caps.

## Quick setup

### What you'll need

- **Node.js 20+**
- A **Google Gemini API key**
- Either Meta WhatsApp Cloud API credentials or a Baileys session (see `.env.example`)

### Run it locally

1. **Clone and install**

   ```bash
   git clone https://github.com/pjraowarrior021-gif/WhatsApp-AI-Assistant.git
   cd WhatsApp-AI-Assistant
   npm install
   ```

2. **Configure your environment**

   ```bash
   cp .env.example .env
   ```

   Open `.env` and fill in `GEMINI_API_KEY` and your WhatsApp settings.

3. **Run the quick check and tests**

   ```bash
   npm run preflight
   npm test
   ```

4. **Start the app**

   ```bash
   npm run dev     # local dev with reload
   # or: npm start # production mode
   ```

To test Meta webhooks from your laptop, expose port `3000` with Cloudflare Tunnel (`cloudflared tunnel --url http://localhost:3000`) or `ngrok`.

## Hosting

Configs are already included for free-tier friendly deployments:

- **Render** — standard Node.js web service
- **Railway** — [`railway.json`](railway.json)
- **Koyeb** — [`koyeb.yaml`](koyeb.yaml)
- **Docker** — [`Dockerfile`](Dockerfile) and [`docker-compose.yml`](docker-compose.yml)

## License

[MIT](LICENSE)
