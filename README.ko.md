<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — 반응형 웹메일 UI 프로토타입 (React + TypeScript)

**Nocturne Mail**은 React 19, TypeScript, Vite, Tailwind CSS로 만든 반응형 **웹메일 UI 프로토타입**입니다. 폴더 사이드바, 메일 목록, 읽기 창으로 구성된 3단 메일 클라이언트 UI를 재현하며, 검색, 필터, 별표, 보관, 다시 알림, 작성 시트를 제공합니다. 모든 동작은 목업 데이터로 실행되며 메일 서버는 없습니다.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **데모 전용입니다.** 메일은 `client/src/pages/FlowHome.tsx`에 정의된 목업 데이터입니다. IMAP, SMTP, JMAP에는 연결되지 않으며, 이메일은 전송되지 않습니다. UI는 한국어입니다.

**라이브 데모:** https://open-web-mail.vercel.app

---

## 기능

### 메일함

- 여섯 개 폴더: Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- 받은편지함은 보관되거나 다시 알림이 설정된 메일을 숨기며, 받은편지함 항목에 읽지 않은 메일 수가 표시됩니다
- 라벨로 받은편지함을 검색하는 빠른 라벨 필터 (프로젝트, 개인, 읽을거리)
- 각 메일 행에 읽음/안읽음, 별표, 첨부파일, 라벨 표시

### 인터랙션

- 보낸 사람, 제목, 미리보기, 라벨을 대상으로 하며 현재 폴더로 범위가 제한되는 **검색**
- **필터**: All (전체), Unread (안읽음), Starred (별표)
- 메일을 선택하면 내용을 읽을 수 있습니다. 메일을 열면 읽음으로 표시되며, 읽음/안읽음을 전환할 수 있습니다
- 별표 전환, 보관, 다시 알림, 삭제 — 모두 로컬 세션 상태에 유지됩니다
- 받는 사람, 제목, 본문 검증이 있는 **작성** 대화상자(Radix UI Dialog). "Send"는 데모의 보낸편지함에만 메일을 추가합니다
- **답장**은 보낸 사람의 주소와 `Re:` 제목이 채워진 작성 창을 엽니다
- 초안에 내용이 있으면 임시보관함에서 작성 창을 다시 엽니다
- 동작과 알림, 프로필, 설정 같은 데모 전용 기능에 대한 토스트(Sonner)

### 키보드 단축키

| 키 | 동작 |
|---|---|
| `/` | 검색에 포커스 (입력 중이 아닐 때) |
| `Ctrl` / `⌘` + `K` | 검색에 포커스 |
| `C` | 작성 창 열기 (입력 중이 아닐 때) |
| `Esc` | 탐색 드로어와 "more" 메뉴 닫기 |

### 디자인과 반응형 레이아웃

- **Nocturne Flow** 디자인 시스템: 따뜻한 밝은 캔버스 (`#F6F7F5`), 소나무 녹색 강조색 (`#315E51`), 일관된 모서리와 간격 — [`docs/nocturne-flow.md`](./docs/nocturne-flow.md) 참고
- 메일 선택, 목록 변경, 작성 시트, 탐색 드로어를 위한 Framer Motion 전환
- `prefers-reduced-motion`을 따릅니다
- **넓은 데스크톱:** 사이드바 + 메일 목록 + 읽기 창
- **최대 960px:** 사이드바가 닫을 수 있는 드로어로 바뀝니다
- **최대 700px:** 뒤로 가기 동작이 있는 단일 열 목록 화면과 읽기 화면

---

## 아키텍처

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

## 빠른 시작

Node.js(최신 LTS 권장)와 pnpm 10이 필요합니다 (`packageManager`가 `pnpm@10.4.1`을 고정합니다).

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

Vite 개발 서버는 포트 `3000`으로 구성되어 있습니다: http://localhost:3000. 포트가 이미 사용 중이면 터미널에 출력된 주소를 사용하세요.

### 스크립트

| 명령 | 설명 |
|---|---|
| `pnpm dev` | Vite 개발 서버 시작 (`vite --host`, 포트 3000) |
| `pnpm build` | 프론트엔드를 `dist/public`에 빌드하고 Express 서버를 `dist`에 번들링 |
| `pnpm start` | 프로덕션 Express 서버 실행 (`NODE_ENV=production`, 포트 `3000`, `PORT`로 재정의 가능) |
| `pnpm preview` | Vite 프로덕션 빌드 미리보기 |
| `pnpm check` | `tsc --noEmit`으로 타입 검사 |
| `pnpm format` | Prettier로 포맷 |
| `pnpm build:vercel` | Vercel이 사용하는 프론트엔드 전용 빌드 |

`pnpm start`는 POSIX 셸 문법으로 `NODE_ENV`를 설정합니다. Windows에서는 Git Bash/WSL에서 실행하거나 먼저 `NODE_ENV=production`을 설정하세요.

### 배포

`vercel.json`은 `pnpm run build:vercel`로 빌드하고, `dist/public`을 제공하며, 모든 경로를 `index.html`로 다시 씁니다.

---

## 기술 스택

| 영역 | 도구 |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| 스타일링 | Tailwind CSS 4, custom `flow.css` design tokens |
| 모션 및 피드백 | Framer Motion, Sonner |
| 빌드 | Vite 7, esbuild (server bundle) |
| 서버 | Node.js, Express 4 (static files only) |
| 도구 | pnpm 10, Prettier |

---

## 저장소 구조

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

## 제한 사항

- IMAP, SMTP, JMAP 연결이 없으며, 로그인이나 인증도 없습니다
- 작성 창의 "Send"는 현재 세션의 데모 보낸편지함에 메일을 저장하며, 이메일은 전송되지 않습니다
- 읽음, 별표, 보관, 다시 알림, 삭제, 보낸 메일 상태는 메모리에 있으며 새로고침하면 초기화됩니다
- 첨부파일은 표시만 되며, 업로드나 다운로드는 없습니다
- 임시보관함은 항상 비어 있습니다. 작성 중인 초안은 컴포넌트 상태에 유지되며 임시보관함에서 다시 열립니다

이전 콘셉트 노트는 [`ideas.md`](./ideas.md)에, 검증 노트는 [`verification.md`](./verification.md)에 있습니다.

---

## 라이선스

[`package.json`](./package.json)에 명시된 대로 MIT입니다.
