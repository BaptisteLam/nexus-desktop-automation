# Nexus Desktop

**Desktop automation in natural language.**

[![Nexus Desktop home page](docs/screenshot.png)](https://nexus-desktop.netlify.app)

**[View the live site](https://nexus-desktop.netlify.app)**

Describe a task in plain language: Nexus analyzes the screen with the Claude API and works out the actions to perform.

> **Status: prototype.** Desktop actions are simulated in the web demo. The service is designed to connect to an Electron companion app. Without an API key, AI responses are simulated too.

## Features

- Split-screen dashboard: chat on one side, screen preview and action log on the other
- Screen analysis with the Claude API
- Actions API: screenshot, click, type, move, command, file operation
- WebSocket server for real-time communication, with automatic reconnection

## Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS · shadcn/ui · Socket.io · Claude API

## Run locally

```bash
git clone https://github.com/BaptisteLam/nexus-desktop-automation.git
cd nexus-desktop-automation
npm install
npm run dev        # Next.js only, http://localhost:3000
npm run dev:all    # Next.js + WebSocket server on port 3001
```

To enable real AI analysis, create a `.env.local` file containing `ANTHROPIC_API_KEY`.

## Structure

| Folder | Purpose |
| --- | --- |
| `app` | Pages and API routes (`/api/ai/analyze`, `/api/desktop/action`) |
| `components` | Dashboard, chat, screen preview, action log |
| `lib/services` | AI and desktop services |
| `hooks` | Automation and WebSocket hooks |
| `server` | WebSocket server |

See [QUICKSTART.md](QUICKSTART.md) to get started.
