# OpenClaw Docker Setup

OpenClaw (formerly Moltbot/Clawdbot) - Your personal AI assistant that runs locally and connects to WhatsApp, Telegram, and other messaging platforms.

## Quick Start

### 1. Prerequisites
- Docker Desktop installed and running
- Google Gemini API key ([get one here](https://makersuite.google.com/app/apikey))

### 2. Setup

```bash
# Clone this repo
git clone https://github.com/hackersparta/clawdbot.git
cd clawdbot

# Run onboarding wizard
docker-compose run --rm openclaw onboard
```

### 3. During Onboarding

You'll be prompted for:
- **Google Gemini API Key** - paste your API key
- **WhatsApp** - scan QR code with your phone
- **Telegram** - skip (has TLS issues on Windows Docker)

### 4. Start Gateway

After onboarding completes, start the gateway:

```bash
docker-compose up -d
```

### 5. Access Dashboard

Open the URL shown during onboarding (example):
```
http://localhost:4762/?token=YOUR_TOKEN_HERE
```

## What Works ✅

- ✅ **Dashboard** - Web UI to chat with AI and manage settings
- ✅ **WhatsApp** - Send/receive messages via your WhatsApp account
- ✅ **WebChat** - Built-in web chat interface
- ✅ **AI Models** - OpenAI Codex (GPT-5.2) via Google Gemini

## Known Issues ⚠️

- ❌ **Telegram doesn't work on Windows Docker** due to TLS handshake failures
  - Workaround: Use WhatsApp instead, or deploy on Linux/WSL2

## Commands

```bash
# Start gateway
docker-compose up -d

# Stop gateway
docker-compose down

# View logs
docker logs openclaw_agent --tail 50

# Restart (after config changes)
docker-compose restart openclaw

# Re-run onboarding
docker-compose run --rm openclaw onboard
```

## Configuration

Your personal config is stored in `./config/` (excluded from Git).

To modify settings:
1. Edit `./config/openclaw.json`
2. Restart: `docker-compose restart openclaw`

Or use the dashboard: **Settings** → **Config** → **Edit Raw JSON**

## Adding More Channels

Run onboarding again to add channels:

```bash
docker-compose run --rm openclaw onboard
```

Available channels: WhatsApp, Discord, Slack, LINE

## Troubleshooting

**Dashboard won't load:**
- Check container is running: `docker ps`
- View logs: `docker logs openclaw_agent`
- Verify URL has correct token

**WhatsApp not working:**
- Re-run onboarding: `docker-compose run --rm openclaw onboard`
- Select WhatsApp and scan QR code again

**Permission errors:**
- This setup uses `user: root` in docker-compose.yml to avoid permission issues
- Don't change this unless you know what you're doing

## Credits

This is a pre-configured Docker setup for [OpenClaw](https://openclaw.ai) - an open-source personal AI assistant.

## License

Same license as OpenClaw project.
