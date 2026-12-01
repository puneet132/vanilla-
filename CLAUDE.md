# Vanilla (job application assistant)

Read `README.md` for what this project is and how it works, and `docs/PROJECT.md` for links, deploy and secrets.

## Commands
- Run: `npm install`, then `vercel dev` for sign-in and API
- Check before committing: `npm test`

## Rules
- Not open source: all rights reserved (see `LICENSE`). Don't add an open-source licence.
- Provider keys never go to the browser; they're encrypted with `ENCRYPTION_KEY` in `serverOnly_providerKeys`.
- Every API function must verify the Firebase ID token and look up keys by the verified `uid`.
- Nothing is ever sent automatically. Gmail use is drafts only.
- Keep the model list in `api/_llm.js` and `app.js` in sync.
- `npm test` must pass. Promote to production by moving `main` up to `uat` only when the user says so.

## Scope
This repository is only for Vanilla (job application assistant). Work on other projects belongs in their own repos and chats.
