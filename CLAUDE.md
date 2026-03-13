# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Tests (Vitest + jsdom)
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the database
npm run db:reset

# Re-generate Prisma client after schema changes
npx prisma generate

# Create a new migration
npx prisma migrate dev
```

## Architecture

UIGen is a Next.js 15 app (App Router) that lets users describe React components in a chat and see them rendered live. The key insight: **all generated code lives in a virtual in-memory file system — nothing is written to disk**.

### Request flow

1. User types a prompt → `ChatProvider` (Vercel AI SDK `useChat`) sends the current VFS state serialized as JSON to `POST /api/chat`
2. The API route reconstructs a `VirtualFileSystem` from the payload, calls Claude (`claude-haiku-4-5`) with two tools: `str_replace_editor` and `file_manager`
3. Claude streams tool calls back; `onToolCall` in `ChatProvider` dispatches them to `FileSystemContext.handleToolCall`, which mutates the in-memory VFS and triggers a `refreshTrigger` state increment
4. `PreviewFrame` reacts to `refreshTrigger`, transpiles all VFS files with Babel Standalone, creates blob URLs, injects an import map into an `<iframe srcdoc>`, and renders the component live

### Virtual File System (`src/lib/file-system.ts`)

`VirtualFileSystem` is a `Map<string, FileNode>` tree. It's instantiated once per browser session in `FileSystemContext`. On each chat submission the whole VFS is `serialize()`d and sent to the server, which `deserializeFromNodes()`s it to reconstruct the tree server-side for tool calls.

### Tools

- `str_replace_editor` — create, str_replace, insert, view operations on the VFS (mirrors Anthropic's text editor tool)
- `file_manager` — rename and delete

Both tools are built in `src/lib/tools/` and receive the VFS instance from the API route.

### Preview pipeline (`src/lib/transform/jsx-transformer.ts`)

`createImportMap(files)` transforms every `.js/.jsx/.ts/.tsx` file via Babel Standalone, creates a blob URL per file, and builds an ES import map. Third-party packages are mapped to `esm.sh`. `createPreviewHTML` injects the import map and a `<script type="module">` that mounts the React app at `#root`. Tailwind CDN is included in the iframe head.

Entry point resolution order: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → `/src/App.jsx` → first `.jsx/.tsx` found.

### AI provider (`src/lib/provider.ts`)

`getLanguageModel()` returns Claude (`claude-haiku-4-5`) when `ANTHROPIC_API_KEY` is set, or `MockLanguageModel` otherwise. The mock produces a static multi-step tool-call sequence so the app works without an API key.

### Auth (`src/lib/auth.ts`, `src/middleware.ts`)

JWT-based sessions stored in an httpOnly cookie (`auth-token`). Only `/api/projects` and `/api/filesystem` are protected. Anonymous users can generate components; projects are only saved to SQLite (Prisma, `prisma/dev.db`) for authenticated users.

### Contexts

- `FileSystemProvider` — owns the `VirtualFileSystem` singleton for the session; exposes file CRUD and `handleToolCall`
- `ChatProvider` — wraps Vercel AI SDK `useChat`; consumes `FileSystemContext` to serialize VFS on submit and apply tool calls on receive

### Generated component conventions (enforced via system prompt)

- Root file must be `/App.jsx` with a default export
- Local imports use `@/` alias (e.g. `@/components/Button`)
- Style with Tailwind, not inline styles
- No HTML files — `App.jsx` is the only entry point
