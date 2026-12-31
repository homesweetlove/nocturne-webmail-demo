<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Nocturne Mail — Prototipo de UI de webmail adaptable (React + TypeScript)

**Nocturne Mail** es un **prototipo de UI de webmail** (웹메일 UI 프로토타입) adaptable, construido con React 19, TypeScript, Vite y Tailwind CSS. Recrea un cliente de correo de tres paneles (메일 클라이언트 UI) — barra lateral de carpetas, lista de mensajes y panel de lectura — con búsqueda, filtros, estrellas, archivo, posponer y una hoja de redacción, todo funcionando con datos de prueba y sin un servidor de correo.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://open-web-mail.vercel.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat-square&logo=pnpm&logoColor=white)](https://pnpm.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](./package.json)

![nocturne-webmail-demo](docs/demo.gif)

> **Solo demostración.** Los mensajes son datos de prueba definidos en `client/src/pages/FlowHome.tsx`. Nada se conecta a IMAP, SMTP o JMAP, y nunca se envía ningún correo. La interfaz está en coreano.

**Demo en vivo:** https://open-web-mail.vercel.app

---

## Funciones

### Buzón

- Seis carpetas: Inbox (받은편지함), Starred (별표 표시), Snoozed (다시 알림), Sent (보낸편지함), Drafts (임시보관함), Archive (보관함)
- La bandeja de entrada oculta los mensajes archivados y pospuestos; el recuento de no leídos se muestra en la entrada Inbox
- Filtros rápidos de etiquetas (프로젝트, 개인, 읽을거리) que buscan en la bandeja de entrada por etiqueta
- Indicadores de leído/no leído, estrella, adjunto y etiqueta en cada fila de mensaje

### Interacciones

- **Búsqueda** en remitente, asunto, vista previa y etiqueta, limitada a la carpeta actual
- **Filtros**: All (전체), Unread (안읽음), Starred (별표)
- Seleccione un mensaje para leerlo; al abrir un mensaje se marca como leído, y se puede alternar leído/no leído
- Alternar estrella, archivar, posponer y eliminar — todo se conserva en el estado local de la sesión
- Diálogo de **redacción** (Radix UI Dialog) con validación de destinatario, asunto y cuerpo; "Send" añade el mensaje solo a la carpeta Sent de la demostración
- **Responder** abre la redacción rellenada con la dirección del remitente y un asunto `Re:`
- La carpeta Drafts vuelve a abrir la redacción cuando un borrador tiene contenido
- Avisos (Sonner) para las acciones y para funciones solo de demostración como notificaciones, perfil y ajustes

### Atajos de teclado

| Tecla | Acción |
|---|---|
| `/` | Enfocar la búsqueda (cuando no se está escribiendo) |
| `Ctrl` / `⌘` + `K` | Enfocar la búsqueda |
| `C` | Abrir la redacción (cuando no se está escribiendo) |
| `Esc` | Cerrar el cajón de navegación y el menú "more" |

### Diseño y disposición adaptable

- Sistema de diseño **Nocturne Flow**: lienzo claro y cálido (`#F6F7F5`), acento verde pino (`#315E51`), radios y espaciado coherentes — véase [`docs/nocturne-flow.md`](./docs/nocturne-flow.md)
- Transiciones de Framer Motion para la selección de mensajes, los cambios de lista, la hoja de redacción y el cajón de navegación
- Respeta `prefers-reduced-motion`
- **Escritorio amplio:** barra lateral + lista de mensajes + panel de lectura
- **Hasta 960px:** la barra lateral se convierte en un cajón que se puede cerrar
- **Hasta 700px:** pantallas de lista y lectura en una sola columna, con una acción de volver

---

## Arquitectura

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

## Inicio rápido

Requiere Node.js (se recomienda la LTS más reciente) y pnpm 10 (`packageManager` fija `pnpm@10.4.1`).

```bash
git clone https://github.com/homesweetlove/nocturne-webmail-demo.git
cd nocturne-webmail-demo
pnpm install
pnpm dev
```

El servidor de desarrollo de Vite está configurado para el puerto `3000`: http://localhost:3000. Si el puerto está ocupado, use la dirección que aparece en la terminal.

### Scripts

| Comando | Qué hace |
|---|---|
| `pnpm dev` | Inicia el servidor de desarrollo de Vite (`vite --host`, puerto 3000) |
| `pnpm build` | Compila el frontend en `dist/public` y empaqueta el servidor Express en `dist` |
| `pnpm start` | Ejecuta el servidor Express de producción (`NODE_ENV=production`, puerto `3000`, se puede anular con `PORT`) |
| `pnpm preview` | Previsualiza la compilación de producción de Vite |
| `pnpm check` | Comprueba los tipos con `tsc --noEmit` |
| `pnpm format` | Formatea con Prettier |
| `pnpm build:vercel` | Compilación solo del frontend usada por Vercel |

`pnpm start` establece `NODE_ENV` con sintaxis de shell POSIX. En Windows, ejecútelo desde Git Bash/WSL o establezca primero `NODE_ENV=production`.

### Despliegue

`vercel.json` compila con `pnpm run build:vercel`, sirve `dist/public` y reescribe todas las rutas a `index.html`.

---

## Stack tecnológico

| Área | Herramientas |
|---|---|
| UI | React 19, TypeScript 5.6, Radix UI Dialog, Lucide React icons |
| Estilos | Tailwind CSS 4, custom `flow.css` design tokens |
| Movimiento y feedback | Framer Motion, Sonner |
| Compilación | Vite 7, esbuild (server bundle) |
| Servidor | Node.js, Express 4 (static files only) |
| Herramientas | pnpm 10, Prettier |

---

## Estructura del repositorio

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

## Limitaciones

- No hay conexión IMAP, SMTP ni JMAP, y no hay inicio de sesión ni autenticación
- "Send" de la redacción guarda el mensaje en la carpeta Sent de la demostración para la sesión actual; no se transmite ningún correo
- El estado de leído, estrella, archivo, posponer, eliminar y enviados vive en memoria y se restablece al recargar
- Los adjuntos se muestran solo como indicadores; no hay carga ni descarga
- La carpeta Drafts siempre está vacía; un borrador en curso se conserva en el estado del componente y se vuelve a abrir desde Drafts

Las notas de concepto anteriores están en [`ideas.md`](./ideas.md), y las notas de verificación están en [`verification.md`](./verification.md).

---

## Licencia

MIT, según se declara en [`package.json`](./package.json).
