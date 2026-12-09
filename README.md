<div align="center">

# archy ai

### Think in systems. Design together. Document as you go.

An AI-assisted architecture studio for turning ideas into collaborative, editable system diagrams and practical technical specifications.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-7-2d3748?logo=prisma)](https://www.prisma.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<br />

**[Open the live project](https://archy-ai-seven.vercel.app)** &nbsp; | &nbsp; **[Explore the code](#project-structure)**

</div>

---

## The idea

Architecture work often starts in a conversation and ends scattered across sketches, diagrams, and docs. **Archy AI** brings those steps into one workspace: describe a system, let AI draft its architecture on a visual canvas, refine the design with your team, and generate a Markdown specification from the diagram.

> **Prompt -> architecture canvas -> shared design -> technical spec**

## What it does

- **Creates architecture from a prompt.** Archy AI turns a system description into connected components on the canvas. The generated plan is validated and applied as canvas actions.
- **Gives you a hands-on diagram editor.** Add and arrange nodes, connect components, label relationships, zoom, fit the view, and undo or redo edits.
- **Supports live collaboration.** Share a project with collaborators and work in a Liveblocks-powered room with live cursors and presence.
- **Saves project work.** Projects and canvas snapshots are persisted so you can return to a design.
- **Turns diagrams into documentation.** Generate a Markdown technical specification from the components and connections actually present on the canvas, then preview and download it.
- **Keeps AI work asynchronous.** Trigger.dev runs design and specification jobs and reports their progress in the app.

## How to use it

1. Open the [live project](https://archy-ai-seven.vercel.app) or run Archy locally (see [Setup](#run-locally)).
2. Sign in or create an account.
3. Create a project from the editor and open its canvas.
4. Describe the architecture you want in the AI panel. Review the generated components and connections, then adjust the canvas to fit your design.
5. Invite collaborators from the project sharing controls to work together in the same room.
6. Open the specifications panel and choose **Generate spec from canvas**. Review the generated Markdown and download it when it is ready.

## Built for the architecture loop

```mermaid
flowchart LR
    P[System prompt] --> AI[Archy AI design agent]
    AI --> C[Interactive architecture canvas]
    C <--> TEAM[Collaborators]
    C --> S[Specification generator]
    S --> MD[Markdown spec]
    C --> DB[(PostgreSQL project data)]
    S --> B[(Private Vercel Blob storage)]
```

The canvas is the source of truth for generated documentation. The spec worker receives the current nodes and edges and is instructed to document those elements, rather than inventing extra architecture.

## Core capabilities

| Area | What it provides |
| --- | --- |
| Project workspace | Create, open, organize, and share architecture projects |
| Visual canvas | Place, move, resize, connect, label, and edit architecture nodes |
| Collaboration | Live room presence, collaborator cursors, project sharing, and access checks |
| AI design | Prompt-based architecture generation with structured actions and provider fallback |
| AI specifications | Asynchronous Markdown generation, saved spec history, preview, and download |
| Reliability | Canvas autosave, save status, input validation, and project ownership checks |

## Technology

| Layer | Technologies |
| --- | --- |
| Application | Next.js 16, React 19, TypeScript 5 |
| UI and canvas | Tailwind CSS 4, Base UI, shadcn, Lucide, `@xyflow/react` |
| Authentication | Clerk |
| Realtime collaboration | Liveblocks and Liveblocks React Flow |
| AI | Vercel AI SDK with Google Gemini, Groq, and OpenRouter providers |
| Background jobs | Trigger.dev |
| Data and files | PostgreSQL, Prisma ORM 7, Vercel Blob |

## Run locally

### Prerequisites

- Node.js and npm
- A PostgreSQL database
- Credentials for Clerk, Liveblocks, Trigger.dev, and Vercel Blob
- AI provider credentials for the models you intend to use

### Install

Clone this repository from GitHub, open its folder in a terminal, and install dependencies:

```bash
npm install
```

Create `.env` (or `.env.local`) with the credentials for your integrations. Keep real secrets out of GitHub.

```dotenv
# Database / Prisma
DATABASE_URL=

# Clerk authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Liveblocks collaboration
LIVEBLOCKS_SECRET_KEY=

# Trigger.dev
TRIGGER_SECRET_KEY=

# Vercel Blob: private generated specification files
BLOB_READ_WRITE_TOKEN=

# AI providers (configure the providers enabled for your deployment)
GOOGLE_GENERATIVE_AI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
```

Provider credentials and optional model settings depend on the tasks enabled in your deployment. Check the integration configuration in the source before deploying; never commit credential values.

Generate the Prisma client and start the development server:

```bash
npx prisma generate
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000).

Available scripts:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Generate the Prisma client and build the app |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

### Background jobs

Archy uses Trigger.dev for design and spec generation. Configure the Trigger.dev project and environment, deploy the tasks in `trigger/`, and make sure the web app and workers use matching environment credentials. The AI features need their configured provider keys; generation may fall back to another configured provider when the primary provider fails.

## Project structure

```text
app/                 Next.js routes, editor pages, and API endpoints
components/editor/   Project workspace, collaborative canvas, AI, and specs UI
hooks/               Project, canvas, and interaction hooks
lib/                 Authentication, access control, persistence, and helpers
prisma/              Prisma schema and database migrations
trigger/              Background AI design and spec-generation tasks
types/                Canvas, design, and specification types
```

## Project link

**Live demo:** [archy-ai-seven.vercel.app](https://archy-ai-seven.vercel.app)

## License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**Architecture is a conversation. Give it a canvas.**

</div>
