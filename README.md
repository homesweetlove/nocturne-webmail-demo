<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — Responsive Webmail UI Prototype (React + TypeScript)

**Nocturne Mail** is a responsive **webmail UI prototype** (웹메일 UI 프로토타입) built with React 19, TypeScript, Vite, and Tailwind CSS. It recreates a three-pane email client (메일 클라이언트 UI) — folder sidebar, message list, and reading pane — with search, filters, stars, archive, snooze, and a compose sheet, all running on mock data without a mail server.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **Demo only.** Messages are mock data defined in `client/src/pages/FlowHome.tsx`. Nothing connects to IMAP, SMTP, or JMAP, and no email is ever sent. The UI is in Korean.

**Live demo:** https://open-web-mail.vercel.app

---

## Features

### Mailbox

- Six folders: Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- Inbox hides archived and snoozed messages; unread count is shown on the Inbox entry
- Quick label filters (프로젝트, 개인, 읽을거리) that search the Inbox by label
- Read/unread, starred, attachment, and label indicators on each message row

### Interactions

- **Search** across sender, subject, preview, and label, scoped to the current folder
- **Filters**: All (전체), Unread (안읽음), Starred (별표)
- Select a message to read it; opening a message marks it as read, and read/unread can be toggled
- Star toggle, archive, snooze, and delete — all kept in local session state
- **Compose** dialog (Radix UI Dialog) with recipient, subject, and body validation; "Send" adds the message to the demo Sent folder only
- **Reply** opens compose prefilled with the sender's address and a `Re:` subject
- Drafts folder reopens compose when a draft has content
- Toasts (Sonner) for actions and for demo-only features such as notifications, profile, and settings

### Keyboard Shortcuts

| Key | Action |
|---|---|
| `/` | Focus search (when not typing) |
| `Ctrl` / `⌘` + `K` | Focus search |
| `C` | Open compose (when not typing) |
| `Esc` | Close the navigation drawer and the "more" menu |

### Design and Responsive Layout

- **Nocturne Flow** design system: warm-light canvas (`#F6F7F5`), pine-green accent (`#315E51`), consistent radii and spacing — see [`docs/nocturne-flow.md`](./docs/nocturne-flow.md)
- Framer Motion transitions for message selection, list changes, compose sheet, and navigation drawer
- Honors `prefers-reduced-motion`
- **Wide desktop:** sidebar + message list + reading pane
- **Up to 960px:** sidebar becomes a dismissible drawer
- **Up to 700px:** single-column list and reading screens with a back action

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["client/ — React 19 + TypeScript + Vite"]
    App["App.tsx<br/>Theme, Toaster, ErrorBoundary"] --> Flow["pages/FlowHome.tsx<br/>folders · list · reader · compose"]
    Flow --> CSS["pages/flow.css<br/>Nocturne Flow tokens, responsive, motion"]
    Seed["Mock messages (seed)"] --> Flow
    Flow --> State["Local React state<br/>read · starred · archived · snoozed · trashed · sent"]
  end

  subgraph Hosting["Production hosting"]
    Express["server/index.ts<br/>Express static server + SPA fallback"] --> Dist["dist/public"]
    Vercel["Vercel<br/>build:vercel, SPA rewrite"] --> Dist
  end

  Client -- "vite build" --> Dist
  Future["Future: JMAP / IMAP / SMTP + auth<br/>(not connected)"] -.-> Flow
```

<p align="center">
  <img src="./docs/architecture-3d.svg" alt="Nocturne Mail 3D project architecture" width="100%" />
</p>

---

## Quickstart

Requires Node.js (latest LTS recommended) and pnpm 10 (`packageManager` pins `pnpm@10.4.1`).

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

The Vite dev server is configured for port `3000`: http://localhost:3000. If the port is taken, use the address printed in the terminal.

### Scripts

| Command | What it does |
|---|---|
| `pnpm dev` | Start the Vite dev server (`vite --host`, port 3000) |
| `pnpm build` | Build the frontend to `dist/public` and bundle the Express server to `dist` |
| `pnpm start` | Run the production Express server (`NODE_ENV=production`, port `3000`, override with `PORT`) |
| `pnpm preview` | Preview the Vite production build |
| `pnpm check` | Type-check with `tsc --noEmit` |
| `pnpm format` | Format with Prettier |
| `pnpm build:vercel` | Frontend-only build used by Vercel |

`pnpm start` sets `NODE_ENV` with POSIX shell syntax. On Windows, run it from Git Bash/WSL or set `NODE_ENV=production` first.

### Deploy

`vercel.json` builds with `pnpm run build:vercel`, serves `dist/public`, and rewrites all routes to `index.html`.

---

## Tech Stack

| Area | Tools |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| Styling | Tailwind CSS 4, custom `flow.css` design tokens |
| Motion & feedback | Framer Motion, Sonner |
| Build | Vite 7, esbuild (server bundle) |
| Server | Node.js, Express 4 (static files only) |
| Tooling | pnpm 10, Prettier |

---

## Repository Structure

```text
nocturne-webmail-demo/
├─ client/
│  ├─ index.html
│  ├─ public/
│  │  └─ nocturne-mark.svg
│  └─ src/
│     ├─ components/        # ErrorBoundary and shadcn/ui components
│     ├─ contexts/          # ThemeContext
│     ├─ hooks/
│     ├─ lib/
│     ├─ pages/
│     │  ├─ FlowHome.tsx    # Main mail screen, mock data, and interactions
│     │  ├─ flow.css        # Nocturne Flow styles, responsive rules, motion
│     │  └─ NotFound.tsx
│     ├─ App.tsx
│     └─ main.tsx
├─ server/
│  └─ index.ts              # Express static server for production
├─ shared/
├─ patches/                 # pnpm patch for wouter
├─ docs/
│  ├─ architecture-3d.svg
│  ├─ demo.gif              # Browser walkthrough of the inbox UI
│  └─ nocturne-flow.md      # Design system notes
├─ ideas.md                 # Earlier design exploration
├─ verification.md          # UI verification notes
├─ vercel.json
├─ package.json
├─ README.md
├─ README.ko.md
├─ README.ja.md
├─ README.zh-CN.md
├─ README.es.md
├─ README.de.md
└─ README.fr.md
```

---

## Limitations

- No IMAP, SMTP, or JMAP connection, and no login or authentication
- Compose "Send" stores the message in the demo Sent folder for the current session; no email is transmitted
- Read, star, archive, snooze, delete, and sent state live in memory and reset on refresh
- Attachments are shown as indicators only; there is no upload or download
- The Drafts folder is always empty; an in-progress draft is kept in component state and reopened from Drafts

Earlier concept notes are in [`ideas.md`](./ideas.md), and verification notes are in [`verification.md`](./verification.md).

---

## License

MIT, as declared in [`package.json`](./package.json).
