# MAHR

MAHR is my personal AI assistant, a cognitive ambient OS that lives on the desktop. It combines a React 19 and TypeScript interface, an Electron shell, Gemini powered intelligence, persistent memory, and local tools and automations. It is my largest personal project and it is under active development.

Current version: 2.4.2 (see `package.json`).

## What is in this repo

- **Desktop app:** Electron shell around a React 19 + TypeScript + Vite front end (Tailwind CSS 4, Zustand, three.js and pixi.js for the ambient interface)
- **AI:** Gemini integration through the `@google/genai` SDK
- **Local server:** `server.ts` (Express) powers the assistant's features, with supporting modules for memory, chat history, vault and tokens (`server_memory.ts`, `server_db.ts`, `server_vault.ts` and friends)
- **Memory:** a local brain database (`mahr_brain.db`) plus memory and knowledge graph files in the repo root
- **Go server component:** `server-golang/` contains a separate Go API with `api`, `services` and `repository` layers; see `server-golang/README.md` for its details
- **More pieces:** a local agent (`local-agent.js`) and Python components (`app.py`, `engine.py`) used by parts of the system

## Getting started

Prerequisites: Node.js 20 or newer.

```bash
npm install
cp .env.example .env   # fill in your own keys; a Gemini API key is needed for the AI features
npm run dev            # start the assistant server
npm run build          # build the web UI with Vite
```

Desktop builds:

```bash
npm run build:desktop          # web build + bundled server + Electron main
npm run electron:build:linux   # AppImage and deb packages
npm run electron:build:win     # Windows installer
```

## Status

Personal project, actively developed. MAHR is the assistant I use every day, so it changes often and some parts are experimental.
