# AGENTS.md

## Cursor Cloud specific instructions

### Repository layout

This repo is a thin **npm orchestrator** for the **Wordin** vocabulary app. All application code, dependencies, Prisma schema, and scripts live under `web/`, which is registered as a **git submodule** (`616db2c…`).

**Current checkout blocker:** `web/` is empty. There is no `.gitmodules` file, and commit `616db2c6e9d36d392c42f3cfdaa132b588e3d083` is not available on `origin` or public GitHub. `git submodule update --init` fails with `No url found for submodule path 'web'`.

Until `web/` contains a real `package.json`, **none** of the root scripts (`dev`, `build`, `lint`, `db:*`) will work.

### After `web/` is restored

1. Ensure `.gitmodules` points at the correct remote and run:
   ```bash
   git submodule update --init --recursive
   ```
2. Install app dependencies:
   ```bash
   npm install --prefix web
   ```
3. Configure env (see `web/.env.example` if present), then apply schema and optional seed:
   ```bash
   npm run db:generate
   npm run db:push
   npm run db:seed   # if needed for E2E
   ```
4. Start the dev server from repo root:
   ```bash
   npm run dev
   ```

### Expected services (E2E)

| Service | Required | Notes |
|---------|----------|--------|
| `web` dev server | Yes | `npm run dev` (delegates to `web`) |
| SQL database (Prisma) | Yes | Inferred from `db:push`, `db:seed`, migrations |
| Prisma Studio | No | `npm run db:studio` |
| Batch `db:*` scripts | No | Imports/backfills only |

### Lint / test / build

Run from repository root (they forward to `web/`):

```bash
npm run lint
npm run build
```

Test command (if defined) will be in `web/package.json` after submodule restore.

### Node

Use Node.js 20+ (LTS). The Cloud VM ships Node 22 via `nvm` / exec-daemon.

### README

Root `README.md` has unresolved merge conflict markers; do not rely on it for setup steps.
