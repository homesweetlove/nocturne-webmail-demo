<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — 响应式网页邮箱 UI 原型 (React + TypeScript)

**Nocturne Mail** 是使用 React 19、TypeScript、Vite 和 Tailwind CSS 构建的响应式 **网页邮箱 UI 原型**（웹메일 UI 프로토타입）。它还原了三栏邮件客户端（메일 클라이언트 UI）——文件夹侧边栏、邮件列表和阅读窗格——并提供搜索、筛选、星标、归档、稍后提醒和撰写面板，全部基于模拟数据运行，不连接邮件服务器。

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **仅供演示。** 邮件是在 `client/src/pages/FlowHome.tsx` 中定义的模拟数据。不会连接 IMAP、SMTP 或 JMAP，也绝不会发送任何电子邮件。界面语言为韩语。

**在线演示：** https://open-web-mail.vercel.app

---

## 功能

### 邮箱

- 六个文件夹：Inbox (받은편지함)、Starred (별표 표시)、Snoozed (다시 알림)、Sent (보낸편지함)、Drafts (임시보관함)、Archive (보관함)
- 收件箱会隐藏已归档和已设稍后提醒的邮件；收件箱条目上会显示未读数量
- 按标签搜索收件箱的快捷标签筛选（프로젝트, 개인, 읽을거리）
- 每封邮件行上显示已读/未读、星标、附件和标签指示

### 交互

- 在发件人、主题、预览和标签中进行 **搜索**，范围限定为当前文件夹
- **筛选**：All (전체)、Unread (안읽음)、Starred (별표)
- 选择邮件即可阅读；打开邮件会将其标为已读，并且可以切换已读/未读
- 星标切换、归档、稍后提醒和删除 — 全部保存在本地会话状态中
- 带有收件人、主题和正文校验的 **撰写** 对话框（Radix UI Dialog）；"Send" 只会把邮件加入演示用的已发送文件夹
- **回复** 会打开撰写窗口，并预填发件人地址和 `Re:` 主题
- 当草稿有内容时，草稿文件夹会重新打开撰写窗口
- 用于操作以及通知、个人资料、设置等仅演示功能的提示（Sonner）

### 键盘快捷键

| 按键 | 操作 |
|---|---|
| `/` | 聚焦搜索（未在输入时） |
| `Ctrl` / `⌘` + `K` | 聚焦搜索 |
| `C` | 打开撰写窗口（未在输入时） |
| `Esc` | 关闭导航抽屉和 "more" 菜单 |

### 设计与响应式布局

- **Nocturne Flow** 设计系统：暖色浅色画布（`#F6F7F5`）、松绿色强调色（`#315E51`）、一致的圆角和间距 — 见 [`docs/nocturne-flow.md`](./docs/nocturne-flow.md)
- 用于邮件选择、列表变化、撰写面板和导航抽屉的 Framer Motion 过渡
- 遵循 `prefers-reduced-motion`
- **宽屏桌面：** 侧边栏 + 邮件列表 + 阅读窗格
- **不超过 960px：** 侧边栏变为可关闭的抽屉
- **不超过 700px：** 带返回操作的单栏列表和阅读界面

---

## 架构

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

## 快速开始

需要 Node.js（建议使用最新 LTS）和 pnpm 10（`packageManager` 固定为 `pnpm@10.4.1`）。

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

Vite 开发服务器配置为端口 `3000`：<http://localhost:3000>。如果该端口已被占用，请使用终端中打印的地址。

### 脚本

| 命令 | 作用 |
|---|---|
| `pnpm dev` | 启动 Vite 开发服务器（`vite --host`，端口 3000） |
| `pnpm build` | 将前端构建到 `dist/public`，并将 Express 服务器打包到 `dist` |
| `pnpm start` | 运行生产环境 Express 服务器（`NODE_ENV=production`，端口 `3000`，可用 `PORT` 覆盖） |
| `pnpm preview` | 预览 Vite 生产构建 |
| `pnpm check` | 使用 `tsc --noEmit` 进行类型检查 |
| `pnpm format` | 使用 Prettier 格式化 |
| `pnpm build:vercel` | Vercel 使用的仅前端构建 |

`pnpm start` 使用 POSIX shell 语法设置 `NODE_ENV`。在 Windows 上，请从 Git Bash/WSL 运行，或先设置 `NODE_ENV=production`。

### 部署

`vercel.json` 使用 `pnpm run build:vercel` 构建，提供 `dist/public`，并将所有路由重写到 `index.html`。

---

## 技术栈

| 领域 | 工具 |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| 样式 | Tailwind CSS 4, custom `flow.css` design tokens |
| 动效与反馈 | Framer Motion, Sonner |
| 构建 | Vite 7, esbuild (server bundle) |
| 服务器 | Node.js, Express 4 (static files only) |
| 工具链 | pnpm 10, Prettier |

---

## 仓库结构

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

## 限制

- 没有 IMAP、SMTP 或 JMAP 连接，也没有登录或身份验证
- 撰写窗口的 "Send" 会把邮件存入当前会话的演示已发送文件夹；不会传输任何电子邮件
- 已读、星标、归档、稍后提醒、删除和已发送状态保存在内存中，刷新后会重置
- 附件仅作为指示显示；没有上传或下载
- 草稿文件夹始终为空；进行中的草稿保存在组件状态中，并可从草稿重新打开

更早的概念笔记见 [`ideas.md`](./ideas.md)，验证笔记见 [`verification.md`](./verification.md)。

---

## 许可证

MIT，如 [`package.json`](./package.json) 所声明。
