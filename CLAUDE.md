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

## One project per chat (check this first)
- At the start of every chat, check that the request is about **this** project. If it is about a different project, or more than one repository is attached to the chat, stop before doing any work and tell Puneet: "This belongs in a new chat started on <repo>." The list of projects and repos is in `puneet132/projects-hub`.
- If the conversation drifts to another project partway through, stop and say the same thing. Do not carry on with the other project here.
- Name chats `<Project> – <task>`.
