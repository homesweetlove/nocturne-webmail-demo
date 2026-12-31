<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — レスポンシブ Webメール UI プロトタイプ (React + TypeScript)

**Nocturne Mail** は、React 19、TypeScript、Vite、Tailwind CSS で構築したレスポンシブな **Webメール UI プロトタイプ**（웹메일 UI 프로토타입）です。フォルダサイドバー、メッセージ一覧、閲覧ペインからなる 3 ペインのメールクライアント（메일 클라이언트 UI）を再現し、検索、フィルタ、スター、アーカイブ、スヌーズ、作成シートを備えています。すべてモックデータで動作し、メールサーバーはありません。

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **デモ専用です。** メッセージは `client/src/pages/FlowHome.tsx` に定義されたモックデータです。IMAP、SMTP、JMAP には接続せず、メールは送信されません。UI は韓国語です。

**ライブデモ:** https://open-web-mail.vercel.app

---

## 機能

### メールボックス

- 6 つのフォルダ: Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- 受信トレイはアーカイブ済みおよびスヌーズ中のメッセージを隠し、受信トレイ項目に未読数が表示されます
- ラベルで受信トレイを検索するクイックラベルフィルタ（프로젝트, 개인, 읽을거리）
- 各メッセージ行に既読/未読、スター、添付ファイル、ラベルの表示

### インタラクション

- 送信者、件名、プレビュー、ラベルを対象とし、現在のフォルダに範囲が限定される **検索**
- **フィルタ**: All (전체), Unread (안읽음), Starred (별표)
- メッセージを選択して閲覧できます。メッセージを開くと既読になり、既読/未読を切り替えられます
- スターの切り替え、アーカイブ、スヌーズ、削除 — いずれもローカルのセッション状態に保持されます
- 宛先、件名、本文の検証がある **作成** ダイアログ（Radix UI Dialog）。"Send" はデモの送信済みフォルダにのみメッセージを追加します
- **返信** は送信者のアドレスと `Re:` 件名があらかじめ入った作成画面を開きます
- 下書きに内容がある場合、下書きフォルダから作成画面を再度開きます
- 操作、および通知・プロフィール・設定などのデモ専用機能に対するトースト（Sonner）

### キーボードショートカット

| キー | 動作 |
|---|---|
| `/` | 検索にフォーカス（入力中でないとき） |
| `Ctrl` / `⌘` + `K` | 検索にフォーカス |
| `C` | 作成画面を開く（入力中でないとき） |
| `Esc` | ナビゲーションドロワーと "more" メニューを閉じる |

### デザインとレスポンシブレイアウト

- **Nocturne Flow** デザインシステム: 暖かい明るいキャンバス（`#F6F7F5`）、パイングリーンのアクセント（`#315E51`）、一貫した角丸と余白 — [`docs/nocturne-flow.md`](./docs/nocturne-flow.md) を参照
- メッセージ選択、一覧の変化、作成シート、ナビゲーションドロワー向けの Framer Motion トランジション
- `prefers-reduced-motion` に従います
- **広いデスクトップ:** サイドバー + メッセージ一覧 + 閲覧ペイン
- **最大 960px:** サイドバーが閉じられるドロワーになります
- **最大 700px:** 戻る操作がある単一カラムの一覧画面と閲覧画面

---

## アーキテクチャ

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

## クイックスタート

Node.js（最新の LTS を推奨）と pnpm 10 が必要です（`packageManager` が `pnpm@10.4.1` を固定しています）。

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

Vite 開発サーバーはポート `3000` に設定されています: <http://localhost:3000>。ポートが使用中の場合は、ターミナルに表示されたアドレスを使ってください。

### スクリプト

| コマンド | 内容 |
|---|---|
| `pnpm dev` | Vite 開発サーバーを起動（`vite --host`、ポート 3000） |
| `pnpm build` | フロントエンドを `dist/public` にビルドし、Express サーバーを `dist` にバンドル |
| `pnpm start` | 本番用 Express サーバーを実行（`NODE_ENV=production`、ポート `3000`、`PORT` で上書き可能） |
| `pnpm preview` | Vite の本番ビルドをプレビュー |
| `pnpm check` | `tsc --noEmit` で型チェック |
| `pnpm format` | Prettier でフォーマット |
| `pnpm build:vercel` | Vercel が使うフロントエンドのみのビルド |

`pnpm start` は POSIX シェル構文で `NODE_ENV` を設定します。Windows では Git Bash/WSL から実行するか、先に `NODE_ENV=production` を設定してください。

### デプロイ

`vercel.json` は `pnpm run build:vercel` でビルドし、`dist/public` を配信し、すべてのルートを `index.html` に書き換えます。

---

## 技術スタック

| 領域 | ツール |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| スタイリング | Tailwind CSS 4, custom `flow.css` design tokens |
| モーションとフィードバック | Framer Motion, Sonner |
| ビルド | Vite 7, esbuild (server bundle) |
| サーバー | Node.js, Express 4 (static files only) |
| ツーリング | pnpm 10, Prettier |

---

## リポジトリ構成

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

## 制限事項

- IMAP、SMTP、JMAP への接続はなく、ログインや認証もありません
- 作成画面の "Send" は、現在のセッションのデモ送信済みフォルダにメッセージを保存します。メールは送信されません
- 既読、スター、アーカイブ、スヌーズ、削除、送信済みの状態はメモリ上にあり、再読み込みでリセットされます
- 添付ファイルは表示のみで、アップロードやダウンロードはありません
- 下書きフォルダは常に空です。作成中の下書きはコンポーネント状態に保持され、下書きから再度開きます

以前のコンセプトメモは [`ideas.md`](./ideas.md) に、検証メモは [`verification.md`](./verification.md) にあります。

---

## ライセンス

[`package.json`](./package.json) に記載のとおり MIT です。
