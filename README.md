<div align="center">
  
  # GRAMODYOG
  
</div>

<div align="center">

  
**A business idea exploration and coaching experience**

Next.js demo for the GRAMODYOG group project wireframes

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[Quick Start](#-quick-start) · [Features](#-features) · [Configuration](#-configuration) · [Scripts](#-scripts)

</div>

---

## Overview

GRAMODYOG is a responsive demo for discovering, creating, and refining business ideas through guided chats.

Sign in with **any email and password**. The demo keeps users, ideas, conversations, and preferences in the browser through `localStorage`; no database setup is required for local use.

The app can use built-in mock replies or forward chat prompts to a live n8n webhook through its Next.js API route.

## ✨ Features

| Discover | Create | Discuss | Manage |
| :--- | :--- | :--- | :--- |
| Browse business idea cards | Start a new guided chat | Refine ideas with mock or live replies | Archive ideas and adjust settings |
| View location, investment, rating, and stage | Capture idea details from a simple form | Explore an idea inside a dedicated chat thread | Update account and app preferences |
| Move quickly between saved ideas | Continue earlier conversations | Keep idea context alongside your chat | Switch between mobile and desktop layouts |

## 🚀 Quick Start

Run this project only in its own folder. It has isolated dependencies and local environment configuration.

```bash
git clone https://github.com/ishantavergirii-code/GRAMODYOG-.git
cd GRAMODYOG-
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

For a production-style local run:

```bash
npm run build
npm run start
```

> [!NOTE]
> Keep this project's `node_modules` and `.env.local` local to this folder. Do not reuse the environment file in another application.

## 🔧 Configuration

Copy `.env.example` to `.env.local`, then customize the variables below.

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_APP_NAME` | Display name used throughout the app | `GRAMODYOG` |
| `NEXT_PUBLIC_STORAGE_KEY` | Separates demo data in `localStorage` | `groupproject1:v1` |
| `NEXT_PUBLIC_N8N_WEBHOOK_URL` | Live chat webhook endpoint | `http://localhost:5678/webhook/gramodyog-chat-trigger` |

To enable live chat:

1. Start n8n on port `5678`.
2. Activate a `POST` webhook workflow at `/webhook/gramodyog-chat-trigger`.
3. Start or restart the Next.js app.

The webhook URL can also be changed and tested from **Settings** in the app.

## 📱 Interface

- Responsive mobile drawer and desktop sidebar navigation
- Dedicated idea cards with ratings and business details
- Desktop chat sidebar for switching between ideas
- Account, Archive, Privacy Policy, and Settings menu sections
- Browser-persistent demo state through `localStorage`

## 📦 Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

---

<div align="center">
Built as a Next.js prototype for the GRAMODYOG group project.
</div>
