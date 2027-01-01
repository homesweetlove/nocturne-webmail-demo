<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# Nocturne Mail — Prototype d'interface webmail responsive (React + TypeScript)

**Nocturne Mail** est un **prototype d'interface webmail** (웹메일 UI 프로토타입) responsive, construit avec React 19, TypeScript, Vite et Tailwind CSS. Il recrée un client de messagerie à trois volets (메일 클라이언트 UI) — barre latérale des dossiers, liste des messages et volet de lecture — avec recherche, filtres, étoiles, archivage, report et une feuille de rédaction, le tout fonctionnant sur des données fictives sans serveur de messagerie.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **Démonstration uniquement.** Les messages sont des données fictives définies dans `client/src/pages/FlowHome.tsx`. Rien ne se connecte à IMAP, SMTP ou JMAP, et aucun e-mail n'est jamais envoyé. L'interface est en coréen.

**Démo en direct :** https://open-web-mail.vercel.app

---

## Fonctionnalités

### Boîte aux lettres

- Six dossiers : Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- La boîte de réception masque les messages archivés et reportés ; le nombre de non-lus s'affiche sur l'entrée Inbox
- Filtres d'étiquettes rapides (프로젝트, 개인, 읽을거리) qui recherchent dans la boîte de réception par étiquette
- Indicateurs lu/non lu, étoile, pièce jointe et étiquette sur chaque ligne de message

### Interactions

- **Recherche** dans l'expéditeur, l'objet, l'aperçu et l'étiquette, limitée au dossier actuel
- **Filtres** : All (전체), Unread (안읽음), Starred (별표)
- Sélectionnez un message pour le lire ; l'ouverture d'un message le marque comme lu, et lu/non lu peut être basculé
- Basculer l'étoile, archiver, reporter et supprimer — tout est conservé dans l'état local de session
- Boîte de dialogue de **rédaction** (Radix UI Dialog) avec validation du destinataire, de l'objet et du corps ; "Send" ajoute le message uniquement au dossier Sent de la démo
- **Répondre** ouvre la rédaction préremplie avec l'adresse de l'expéditeur et un objet `Re:`
- Le dossier Drafts rouvre la rédaction lorsqu'un brouillon a du contenu
- Toasts (Sonner) pour les actions et pour les fonctions réservées à la démo, comme les notifications, le profil et les paramètres

### Raccourcis clavier

| Touche | Action |
|---|---|
| `/` | Focus sur la recherche (hors saisie) |
| `Ctrl` / `⌘` + `K` | Focus sur la recherche |
| `C` | Ouvrir la rédaction (hors saisie) |
| `Esc` | Fermer le tiroir de navigation et le menu "more" |

### Design et mise en page responsive

- Système de design **Nocturne Flow** : canevas clair et chaud (`#F6F7F5`), accent vert pin (`#315E51`), rayons et espacements cohérents — voir [`docs/nocturne-flow.md`](./docs/nocturne-flow.md)
- Transitions Framer Motion pour la sélection de message, les changements de liste, la feuille de rédaction et le tiroir de navigation
- Respecte `prefers-reduced-motion`
- **Bureau large :** barre latérale + liste des messages + volet de lecture
- **Jusqu'à 960px :** la barre latérale devient un tiroir que l'on peut fermer
- **Jusqu'à 700px :** écrans de liste et de lecture en une seule colonne, avec une action de retour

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

## Démarrage rapide

Nécessite Node.js (dernière LTS recommandée) et pnpm 10 (`packageManager` fixe `pnpm@10.4.1`).

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

Le serveur de développement Vite est configuré pour le port `3000` : http://localhost:3000. Si le port est déjà pris, utilisez l'adresse affichée dans le terminal.

### Scripts

| Commande | Rôle |
|---|---|
| `pnpm dev` | Démarre le serveur de développement Vite (`vite --host`, port 3000) |
| `pnpm build` | Compile le frontend vers `dist/public` et empaquette le serveur Express vers `dist` |
| `pnpm start` | Exécute le serveur Express de production (`NODE_ENV=production`, port `3000`, remplaçable avec `PORT`) |
| `pnpm preview` | Prévisualise la compilation de production Vite |
| `pnpm check` | Vérifie les types avec `tsc --noEmit` |
| `pnpm format` | Formate avec Prettier |
| `pnpm build:vercel` | Compilation frontend uniquement utilisée par Vercel |

`pnpm start` définit `NODE_ENV` avec la syntaxe de shell POSIX. Sous Windows, exécutez-le depuis Git Bash/WSL ou définissez d'abord `NODE_ENV=production`.

### Déploiement

`vercel.json` compile avec `pnpm run build:vercel`, sert `dist/public` et réécrit toutes les routes vers `index.html`.

---

## Stack technique

| Domaine | Outils |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| Styles | Tailwind CSS 4, custom `flow.css` design tokens |
| Mouvement et retours | Framer Motion, Sonner |
| Compilation | Vite 7, esbuild (server bundle) |
| Serveur | Node.js, Express 4 (static files only) |
| Outillage | pnpm 10, Prettier |

---

## Structure du dépôt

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

- Aucune connexion IMAP, SMTP ou JMAP, et aucune connexion ni authentification
- "Send" de la rédaction enregistre le message dans le dossier Sent de la démo pour la session en cours ; aucun e-mail n'est transmis
- Les états lu, étoile, archivé, reporté, supprimé et envoyé vivent en mémoire et sont réinitialisés au rechargement
- Les pièces jointes sont affichées uniquement comme indicateurs ; il n'y a ni envoi ni téléchargement
- Le dossier Drafts est toujours vide ; un brouillon en cours est conservé dans l'état du composant et rouvert depuis Drafts

Les notes de concept antérieures se trouvent dans [`ideas.md`](./ideas.md), et les notes de vérification dans [`verification.md`](./verification.md).

---

## Licence

MIT, comme déclaré dans [`package.json`](./package.json).
