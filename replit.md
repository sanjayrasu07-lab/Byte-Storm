# Workspace

## Overview

pnpm workspace monorepo using TypeScript. GovScheme Assistant — an AI-powered chatbot helping Indian citizens discover government schemes they're eligible for.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite (artifacts/govscheme) at `/`
- **API framework**: Express 5 (artifacts/api-server) at `/api`
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Features

- Conversational chatbot collecting user profile step-by-step
- 23+ real Indian government schemes database (PM-KISAN, Ayushman Bharat, Skill India, etc.)
- Rule-based eligibility matching engine
- Scheme browsing with category/state/search filters
- Multilingual support: English, Hindi, Tamil
- Voice input (browser SpeechRecognition API)
- Profile completeness tracker
- Document checklist for each scheme
- Official application links to government portals

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

## Architecture

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth)
- `lib/db/src/schema/` — Drizzle schema (schemes, user_profiles tables)
- `artifacts/api-server/src/routes/` — Express route handlers (schemes, chat, profile)
- `artifacts/api-server/src/lib/eligibility.ts` — Rule-based eligibility engine
- `artifacts/api-server/src/lib/chatEngine.ts` — Conversational flow processor
- `artifacts/api-server/src/lib/seed.ts` — Government schemes seed data (23 schemes)
- `artifacts/govscheme/src/pages/` — React pages (Home, Chat, Schemes, SchemeDetail, Results)

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
