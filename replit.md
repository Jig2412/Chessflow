# ChessFlow Workspace

## Overview

ChessFlow is a web-based chess opening learning system that teaches ALL major chess openings in a structured, progressive, and effortless way. Built with a pnpm monorepo using TypeScript.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Frontend**: React + Vite, react-chessboard, chess.js
- **Routing**: wouter
- **Icons**: lucide-react
- **Animations**: framer-motion

## Design System

- Background: #121212
- Text: #E4E4E4
- Containers: #2A2A2A
- Secondary: #505050
- Primary accent: #56BFFC (blue)
- Success: #47E48D (green)
- Error: #FF6666 (red)
- Warning: #F9CC50 (yellow)
- No gradients, no shadows, rounded containers

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server
│   └── chessflow/          # React + Vite frontend (main app at /)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## ChessFlow Learning System

17 lessons organized into 5 progressive levels:

- **Level 1 - Fundamentals**: Center Control, Piece Development, King Safety (3 lessons)
- **Level 2 - Core Structures**: Open Games (e4 e5), Closed Games (d4 d5) (2 lessons)
- **Level 3 - Major Openings**: Italian, Ruy Lopez, Sicilian, French, Caro-Kann, Queen's Gambit, King's Indian, London System (8 lessons)
- **Level 4 - Variations**: Italian Traps, Sicilian Najdorf (2 lessons)
- **Level 5 - Advanced Ideas**: Strategic Planning, Opening Tactics (2 lessons)

## API Endpoints

- `GET /api/progress` — User progress (completed lessons, level, streak, mastered concepts)
- `POST /api/progress/complete-lesson` — Mark a lesson complete
- `POST /api/progress/reset` — Reset all progress
- `GET /api/lessons` — All lessons with unlock/complete status
- `GET /api/lessons/next` — Next lesson to take
- `GET /api/lessons/:id` — Full lesson with steps

## Database

- `user_progress` table: tracks completed lessons, current level, streak

## Key Files

- `artifacts/chessflow/src/App.tsx` — App routing
- `artifacts/chessflow/src/pages/dashboard.tsx` — Home page
- `artifacts/chessflow/src/pages/lesson.tsx` — Lesson experience
- `artifacts/chessflow/src/pages/explore.tsx` — Browse openings
- `artifacts/chessflow/src/components/chessboard-wrapper.tsx` — Chess board with react-chessboard
- `artifacts/api-server/src/routes/lessons-data.ts` — All 17 lesson definitions
- `artifacts/api-server/src/routes/lessons.ts` — Lessons API routes
- `artifacts/api-server/src/routes/progress.ts` — Progress API routes
- `lib/db/src/schema/progress.ts` — DB schema

## Logo

ChessFlow logo: `/logo.png` (blue knight chess piece with CF monogram)
