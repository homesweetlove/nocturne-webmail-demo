<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — Responsiver Webmail-UI-Prototyp (React + TypeScript)

**Nocturne Mail** ist ein responsiver **Webmail-UI-Prototyp** (웹메일 UI 프로토타입), gebaut mit React 19, TypeScript, Vite und Tailwind CSS. Er bildet einen dreispaltigen E-Mail-Client (메일 클라이언트 UI) nach — Ordner-Seitenleiste, Nachrichtenliste und Lesebereich — mit Suche, Filtern, Sternen, Archiv, Schlummern und einem Verfassen-Sheet, alles mit Mock-Daten und ohne Mailserver.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **Nur Demo.** Nachrichten sind Mock-Daten, die in `client/src/pages/FlowHome.tsx` definiert sind. Es besteht keine Verbindung zu IMAP, SMTP oder JMAP, und es wird niemals eine E-Mail gesendet. Die UI ist auf Koreanisch.

**Live-Demo:** https://open-web-mail.vercel.app

---

## Funktionen

### Postfach

- Sechs Ordner: Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- Der Posteingang blendet archivierte und geschlummerte Nachrichten aus; die Anzahl ungelesener Nachrichten wird am Inbox-Eintrag angezeigt
- Schnelle Label-Filter (프로젝트, 개인, 읽을거리), die den Posteingang nach Label durchsuchen
- Anzeigen für gelesen/ungelesen, Stern, Anhang und Label in jeder Nachrichtenzeile

### Interaktionen

- **Suche** über Absender, Betreff, Vorschau und Label, begrenzt auf den aktuellen Ordner
- **Filter**: All (전체), Unread (안읽음), Starred (별표)
- Eine Nachricht auswählen, um sie zu lesen; das Öffnen einer Nachricht markiert sie als gelesen, und gelesen/ungelesen kann umgeschaltet werden
- Stern umschalten, archivieren, schlummern und löschen — alles bleibt im lokalen Sitzungszustand
- **Verfassen**-Dialog (Radix UI Dialog) mit Prüfung von Empfänger, Betreff und Text; "Send" fügt die Nachricht nur dem Demo-Ordner Sent hinzu
- **Antworten** öffnet das Verfassen mit der Adresse des Absenders und einem `Re:`-Betreff vorausgefüllt
- Der Ordner Drafts öffnet das Verfassen erneut, wenn ein Entwurf Inhalt hat
- Toasts (Sonner) für Aktionen und für reine Demo-Funktionen wie Benachrichtigungen, Profil und Einstellungen

### Tastenkürzel

| Taste | Aktion |
|---|---|
| `/` | Suche fokussieren (wenn nicht getippt wird) |
| `Ctrl` / `⌘` + `K` | Suche fokussieren |
| `C` | Verfassen öffnen (wenn nicht getippt wird) |
| `Esc` | Navigationsschublade und das Menü "more" schließen |

### Design und responsives Layout

- Designsystem **Nocturne Flow**: warme, helle Fläche (`#F6F7F5`), kieferngrüner Akzent (`#315E51`), einheitliche Radien und Abstände — siehe [`docs/nocturne-flow.md`](./docs/nocturne-flow.md)
- Framer-Motion-Übergänge für Nachrichtenauswahl, Listenänderungen, Verfassen-Sheet und Navigationsschublade
- Berücksichtigt `prefers-reduced-motion`
- **Breiter Desktop:** Seitenleiste + Nachrichtenliste + Lesebereich
- **Bis 960px:** Die Seitenleiste wird zu einer schließbaren Schublade
- **Bis 700px:** Einspaltige Listen- und Leseansichten mit einer Zurück-Aktion

---

## Architektur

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

## Schnellstart

Erfordert Node.js (aktuelles LTS empfohlen) und pnpm 10 (`packageManager` pinnt `pnpm@10.4.1`).

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

Der Vite-Entwicklungsserver ist für Port `3000` konfiguriert: http://localhost:3000. Wenn der Port belegt ist, verwenden Sie die im Terminal ausgegebene Adresse.

### Skripte

| Befehl | Funktion |
|---|---|
| `pnpm dev` | Startet den Vite-Entwicklungsserver (`vite --host`, Port 3000) |
| `pnpm build` | Baut das Frontend nach `dist/public` und bündelt den Express-Server nach `dist` |
| `pnpm start` | Startet den Produktions-Express-Server (`NODE_ENV=production`, Port `3000`, überschreibbar mit `PORT`) |
| `pnpm preview` | Zeigt eine Vorschau des Vite-Produktionsbuilds |
| `pnpm check` | Typprüfung mit `tsc --noEmit` |
| `pnpm format` | Formatierung mit Prettier |
| `pnpm build:vercel` | Nur-Frontend-Build, den Vercel verwendet |

`pnpm start` setzt `NODE_ENV` mit POSIX-Shell-Syntax. Unter Windows führen Sie es in Git Bash/WSL aus oder setzen Sie zuerst `NODE_ENV=production`.

### Deployment

`vercel.json` baut mit `pnpm run build:vercel`, liefert `dist/public` aus und schreibt alle Routen auf `index.html` um.

---

## Tech-Stack

| Bereich | Werkzeuge |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| Styling | Tailwind CSS 4, custom `flow.css` design tokens |
| Bewegung und Feedback | Framer Motion, Sonner |
| Build | Vite 7, esbuild (server bundle) |
| Server | Node.js, Express 4 (static files only) |
| Tooling | pnpm 10, Prettier |

---

## Repository-Struktur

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

## Einschränkungen

- Keine IMAP-, SMTP- oder JMAP-Verbindung und keine Anmeldung oder Authentifizierung
- "Send" im Verfassen speichert die Nachricht im Demo-Ordner Sent für die aktuelle Sitzung; es wird keine E-Mail übertragen
- Gelesen-, Stern-, Archiv-, Schlummer-, Lösch- und Gesendet-Zustand liegen im Speicher und werden beim Neuladen zurückgesetzt
- Anhänge werden nur als Anzeigen dargestellt; es gibt kein Hoch- oder Herunterladen
- Der Ordner Drafts ist immer leer; ein laufender Entwurf bleibt im Komponentenstatus und wird aus Drafts erneut geöffnet

Frühere Konzeptnotizen stehen in [`ideas.md`](./ideas.md), Verifizierungsnotizen in [`verification.md`](./verification.md).

---

## Lizenz

MIT, wie in [`package.json`](./package.json) angegeben.
