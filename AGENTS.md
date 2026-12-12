# Agent Instructions — Catalyst Summit 2027 (Google Antigravity IDE Edition · Model Home)

Follow these rules directly without asking clarifying questions:

## One-Command Startup (Mac, Windows & Linux)
- To install dependencies and start ALL three services (Express API on `8080`, Python agent on `8090`, Vite frontend on `22658`), run **one** background daemon command:
  - **On macOS / Linux:** `bash start.sh` (auto-downloads portable Node.js if missing!)
  - **On Windows:** `node start.mjs` (if Node.js is missing on Windows, install via `winget install OpenJS.NodeJS.LTS` first)
- Once started, open `http://localhost:22658` in the browser preview. Do not edit code, reconfigure ports, or configure a database.

## Local Secrets (Safe `.env` Workflow)
- **NEVER** ask the user to paste `GEMINI_API_KEY` into AI chat.
- `start.sh` creates a gitignored `.env` file in this folder. Users paste `GEMINI_API_KEY=their-key` directly into `.env` and save. `agent_server.py` reads `.env` live on every request (no server restart needed!).

## Architecture
- Complete 13-component Generative UI reference app (including `PeopleFinder`) powered by the Google Antigravity Python SDK (`gemini-3.5-flash-lite`, `ThinkingLevel.LOW`, pre-warmed zero-history `StandbyAgentWorker`, `<5ms` narrowing in `data_helpers.py`, Smart Auto-Fill layout, and grounded AI `/doc-chat`).
- All data lives locally in `data/`. No database is used.
