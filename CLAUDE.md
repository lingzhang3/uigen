# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator that uses Claude AI to generate React components via chat, with live preview and a Monaco code editor. Built with Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, and shadcn/ui.

## Commands

```bash
npm run dev          # Dev server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (all tests)
npx vitest run src/path/to/file.test.tsx  # Single test file
npm run setup        # Install deps + Prisma generate + migrate
npm run db:reset     # Reset database
```

Note: Dev/build/start commands require `node-compat.cjs` via NODE_OPTIONS (already configured in scripts).

## Architecture

**AI Chat → Tool Calls → Virtual File System → Live Preview**

The core flow: user sends a chat message → Claude generates/modifies React components via tool calls (str_replace_editor, file_manager) → virtual file system updates → iframe preview re-renders with Babel transformation and esm.sh imports.

**Key architectural decisions:**
- **Virtual file system** (`src/lib/file-system.ts`): In-memory Map-based tree. No files are written to disk. Serialized to JSON for database persistence.
- **Dual-mode auth**: Authenticated users persist projects to SQLite via Prisma. Anonymous users work via session storage (`anon-work-tracker.ts`), converted to projects on sign-in.
- **LLM provider** (`src/lib/provider.ts`): Uses Anthropic API (claude-haiku-4-5) when `ANTHROPIC_API_KEY` is set, otherwise falls back to a mock provider that returns example components.
- **Preview rendering**: iframe sandbox with Babel standalone for JSX transformation (`src/lib/transform/jsx-transformer.ts`). External deps resolved via esm.sh CDN, local modules via import maps.

**State management** uses React Context API:
- `ChatContext` (`src/lib/contexts/chat-context.tsx`): Chat state, message history, AI streaming via Vercel AI SDK
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`): Virtual FS state, file CRUD operations

**Server actions** (`src/actions/`): Auth (signUp, signIn, signOut) and project CRUD. JWT auth with httpOnly cookies, middleware protects API routes.

## Path Alias

`@/*` maps to `./src/*` (configured in tsconfig.json).

## Environment Variables

- `ANTHROPIC_API_KEY` — enables real Claude API calls (optional; mock provider used without it)
- `JWT_SECRET` — session signing key (defaults to dev key)

## Database

SQLite via Prisma. Schema in `prisma/schema.prisma`. Models: User (email, password) and Project (name, messages JSON, data JSON).

The database schema is defined in `prisma/schema.prisma`. Reference it anytime you need to understand the structure of data stored in the database.

## Testing

Vitest with jsdom environment and React Testing Library. Test files live in `__tests__` directories adjacent to source files.

## Code Style

Use comments sparingly. Only comment complex, non-obvious code.
