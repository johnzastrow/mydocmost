# Docmost Agent Instructions

Open-source collaborative wiki and documentation software built with Turborepo,Nx, pnpm workspaces.

## Tech Stack

- **Monorepo**: Turborepo/Nx with pnpm workspaces
- **Frontend**: React + TypeScript + Vite
- **Editor**: TipTap (ProseMirror-based)
- **Backend**: Node.js + NestJS (TypeScript)
- **Database**: PostgreSQL
- **Cache/Collab**: Redis
- **Real-time**: Yjs + Hocuspocus (Y.ProseMirror)
- **Search**: Algolia (external)
- **Storage**: Local or S3

## Project Structure

```
docmost/
├── apps/
│   ├── client/          # React frontend (Vite)
│   └── server/          # NestJS backend
├── packages/
│   ├── editor-ext/      # TipTap extensions
│   └── ee/              # Enterprise features (proprietary)
├── patches/             # Patched dependencies
└── docker-compose.yml   # Production deployment
```

## Commands

| Command | Description |
|---------|-------------|
| `pnpm install` | Install dependencies |
| `pnpm dev` | Run both frontend + backend in dev mode |
| `pnpm client:dev` | Frontend only (port 3000) |
| `pnpm server:dev` | Backend only |
| `pnpm build` | Build all packages/apps |
| `pnpm clean` | Remove dist folders |
| `pnpm start` | Production server |
| `pnpm collab:dev` | Development collaboration server |

## Code Conventions

### TypeScript
- Strict mode enabled
- Use `interface` for object shapes, `type` for unions
- Prefer `const` over `let`
- Use optional chaining (`?.`) and nullish coalescing (`??`)

### React Components
- Functional components with hooks
- Co-locate tests: `Component.tsx` + `Component.test.tsx`
- Use named exports for components
- Keep components under 200 lines

### Backend (NestJS)
- Services for business logic
- DTOs for validation
- Use dependency injection
- Follow REST conventions for endpoints

### Database
- Use TypeORM or similar ORM patterns
- Always use transactions for multi-table operations
- Add indexes for frequently queried columns

## Security

- Never commit `.env` files or secrets
- Use `.env.example` as template
- Sanitize user input before database queries
- Validate all API inputs with DTOs
- EE directory contains proprietary code - do not modify without enterprise license

## Testing

- Write unit tests for utilities and services
- Write integration tests for API endpoints
- Aim for 70%+ coverage on business logic
- Use Jest as test runner

## Git Workflow

- Feature branches: `feat/`, `fix/`, `chore/`
- Commits: conventional format (`feat:`, `fix:`, `docs:`)
- PRs required for main branch changes
- Run `pnpm build` before submitting PR

## Key Files

- `.env.example` - Environment variables template
- `docker-compose.yml` - Production setup
- `nx.json` - Nx build configuration
- `patches/` - Dependency patches (managed by pnpm)
