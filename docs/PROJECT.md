# Project card: Vanilla (job application assistant)

The quick-reference facts for this project. The same card format is used in every project, and all cards are listed in the master index (puneet132/projects-hub (private, to be created)).

| | |
|---|---|
| **GitHub** | https://github.com/puneet132/vanilla- |
| **Live** | https://vanilla-brown.vercel.app |
| **Deploys** | Vercel from `main`; `uat` branch used for staging |
| **Stack** | Plain HTML/CSS/JS (no build) · Vercel functions in `api/` · Firebase Auth + Firestore |
| **Run locally** | `npm install`, then `vercel dev` for sign-in and API |
| **Checks** | `npm test` |
| **Secrets (names only)** | `FIREBASE_SERVICE_ACCOUNT_JSON`, `ENCRYPTION_KEY` (Vercel env vars) |
| **Chat tag** | `project:vanilla` |
| **Status** | Live |

## Where things live

- **GitHub (this repo):** all code and docs. This is the copy every chat, cloud or local, can reach.
- **Your PC:** clone this repo wherever you like; nothing in it depends on a PC path.
- **Cloud environment:** start Claude Code chats for this project with **only this repo selected**, so chats stay filed under this project. Secrets go in Vercel (or the cloud environment's settings), never in the repo.

## Starting a new chat for this project

1. In Claude Code, start a new session and select **only** `puneet132/vanilla-`.
2. Name the chat starting with the project name, e.g. "Vanilla – <task>".
