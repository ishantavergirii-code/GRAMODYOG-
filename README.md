# Business Ideas Chat (demo)

Next.js demo for the group project wireframes. Sign in with **any** email and password; user, idea, chat, and preference data stays in the browser via localStorage. Chat replies are sent to a live n8n webhook through the Next.js API route.

## Isolated environment

This app is meant to run **only from this folder**, with its own dependencies and env file:

```bash

npm install
cp .env.example .env.local
npm run build
npm run start
```

Open [http://localhost:3000](http://localhost:3000).

- **Dependencies**: local `node_modules` (not shared with other projects).
- **Config**: copy `.env.example` to `.env.local` to configure the app:
  - `NEXT_PUBLIC_APP_NAME` changes the displayed app name.
  - `NEXT_PUBLIC_STORAGE_KEY` keeps localStorage separate from other demos.
  - `NEXT_PUBLIC_N8N_WEBHOOK_URL` sets the default live chat webhook.
- **Do not** reuse this `.env.local` in other apps.

The default webhook URL is `http://localhost:5678/webhook/gramodyog-chat-trigger`. Start n8n on port `5678` and activate a `POST` webhook workflow at that path before using live chat. The webhook URL can also be changed and tested from **Settings** in the app.

## Features

- Sign-in, home (idea cards), new chat form, chat with mock bot replies
- Menu: Account, Archive, Privacy policy, Settings
- Responsive layout: mobile drawer menu, desktop sidebar; chat idea list on large screens

## Scripts

| Command        | Description              |
|----------------|--------------------------|
| `npm run dev`  | Development server       |
| `npm run build`| Production build         |
| `npm run start`| Serve production build   |
| `npm run lint` | Run ESLint               |
