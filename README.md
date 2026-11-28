&lt;div align=&quot;center&quot;&gt;

&lt;img src=&quot;public/canvix.svg&quot; width=&quot;72&quot; alt=&quot;Canvix logo&quot; /&gt;

# Canvix

**Design anything. Free for everyone.**

Free, open-source, self-hostable graphic design tool — a community-built [Canva](https://canva.com) alternative.

[License: MIT](https://www.google.com/search?q=LICENSE)
[](https://github.com/mir-ashiq/canvix/actions/workflows/ci.yml)
[](https://nextjs.org)
[](https://react.dev)
[](https://typescriptlang.org)
[](CONTRIBUTING.md)

&lt;/div&gt;

## What is Canvix?

Canvix is a browser-based design tool for social posts, presentations, posters, logos, and thumbnails. It runs on your own infrastructure, stores designs in your own PostgreSQL database, and exports files locally in the browser with no watermarks or paywalls.

**Free forever:**

- **366 templates** (including the entire premium collection) — all free
- **Unwatermarked exports:** PNG, JPG, WebP, SVG, vector-text PDF, PPTX, GIF, and MP4/WebM video
- **Free accounts:** Self-contained username + password auth (no email/OAuth required), plus anonymous link-editing
- **BYOK AI & MIT licensed:** AI features run on your own server or per-user API keys

## Key Features

- **Canvas Editor:** Drag-and-drop Konva.js stage with O(1) undo/redo, structural sharing, smart snapping, rulers & guides, marquee select, groups, layers, folders, brand kits, and responsive desktop/tablet/mobile support.
- **Rich Elements:** Rich text runs, curved text, 63 Google Fonts, linear/radial gradients, 10 text effects, freehand draw, tables, image frames, image crop & filters, data-bound charts (bar/line/donut/scatter), embed cards, and sandboxed plugins ([docs/PLUGINS.md](https://www.google.com/search?q=docs/PLUGINS.md)).
- **Media & Audio:** Persistent chunked uploads library, bundled + Pexels/Pixabay stock photos & videos, 16-sound offline SFX library, Freesound search, mic voiceover, and BPM/beat-synced animations.
- **Real-Time Collaboration:** Live cursors, presence, threaded canvas comments, and offline-safe HLC/IndexedDB merge over Postgres + SSE (no WebSocket server needed).
- **AI Suite & MCP:** Magic Layers, AI Assistant, Magic Write, Magic Resize, Magic Eraser, image generation/enhance, 24-language translate, local ONNX background removal, local upscaler, and a 20-tool MCP server (`/api/mcp`).
- **Security & Admin:** Private per-account design ownership, CSRF/SSRF/rate-limit protections, hardened media uploads ([`SECURITY.md`](SECURITY.md)), structured logging, `/api/health?v=2`, and an `/admin` console ([docs/ADMIN.md](https://www.google.com/search?q=docs/ADMIN.md)).

## Quick Start

**Prerequisites:** [Node.js 20+](https://nodejs.org) (or [Bun](https://bun.sh)) and a PostgreSQL database (e.g. [Supabase](https://supabase.com), Neon, RDS, or Docker).

```bash
git clone https://github.com/mir-ashiq/canvix.git
cd canvix
npm install         # or: bun install

cp .env.example .env  # set DATABASE_URL
npm run db:setup      # runs migrations + seeds templates

npm run dev           # → http://localhost:3000
```

> **Supabase tip:** Use the transaction pooler URI (`…pooler.supabase.com:6543/postgres`) for IPv4 compatibility; Canvix auto-appends `pgbouncer=true&connection_limit=1`. Check `/api/health` anytime to diagnose env, connectivity, migrations, and seed status.

Production build:

```bash
npm run build
npm run start
```

## Deploy

- **Docker:** `cp .env.docker.example .env`, set `POSTGRES_PASSWORD`, and run `docker compose up -d` ([docs/DOCKER.md](https://www.google.com/search?q=docs/DOCKER.md)).
- **Vercel / Node:** Set `DATABASE_URL` (transaction pooler), run `npm run db:setup` once, and deploy.
- **Netlify:** Connect the repo (`netlify.toml` is included), set `DATABASE_URL`, and deploy.
- **Cloudflare Workers:** Uses `@opennextjs/cloudflare` + WASM Prisma. Copy `.dev.vars.example` to `.dev.vars`, set `DATABASE_URL` via `npx wrangler secret put DATABASE_URL`, and run `npm run deploy` ([research/CLOUDFLARE-WORKERS-PORTABILITY.md](https://www.google.com/search?q=research/CLOUDFLARE-WORKERS-PORTABILITY.md)).

Operations guides: [docs/BACKUP-AND-RESTORE.md](https://www.google.com/search?q=docs/BACKUP-AND-RESTORE.md) · [docs/UPGRADING.md](https://www.google.com/search?q=docs/UPGRADING.md)

## AI & MCP Setup

Canvix works without an AI provider (local editor, exports, collab, ONNX background removal, and upscaling always work). To enable server-side AI features, set environment variables (or configure `.z-ai-config` / the Admin Console / per-user Profile & AI keys):

```bash
ZAI_BASE_URL=https://your-provider.example/v1
ZAI_API_KEY=your-key
```

Optional free stock media keys: `PEXELS_API_KEY`, `PIXABAY_API_KEY`, `FREESOUND_API_KEY`.

**MCP Server (`/api/mcp`):** Enable globally with `CANVIX_MCP_TOKEN=<secret>` or let signed-in users mint personal `cvx_…` tokens in **Settings → Profile & AI keys**. Exposes 20 tools (`list_templates`, `create_design`, `generate_design`, `add_*`, `update_element`, `export_design`, etc.) over Streamable HTTP:

```json
{
  "mcpServers": {
    "canvix": {
      "url": "https://your-canvix.example.com/api/mcp",
      "headers": { "Authorization": "Bearer cvx_…your-token" }
    }
  }
}
```

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| UI & Canvas | Tailwind CSS 4, shadcn/ui, [Konva.js](https://konvajs.org) (`react-konva`), Zustand |
| Database & Realtime | Prisma ORM + PostgreSQL (`jsonb`), Postgres event log + SSE |
| Testing | Vitest (unit), Playwright (E2E), `scripts/mcp-e2e.sh` |

## Testing

```bash
npm test            # unit tests (no DB needed)
npm run typecheck   # tsc --noEmit
npm run lint        # eslint
npm run test:ui     # Playwright browser smoke (needs DATABASE_URL)
CANVIX_MCP_TOKEN=<token> npm run test:mcp
```

## Project Structure

```text
src/
├── app/            # Next.js App Router (page.tsx + /api/* routes)
├── components/     # landing/, dashboard/, editor/ (canvas & panels)
├── lib/            # ai/, collab/, magic-layers/, exporters, design-actions
├── store/          # Zustand stores (app, editor, comments)
└── hooks/
prisma/             # schema, migrations & seed
docs/               # operational, plugin, export & admin guides
research/           # architecture decision records & audits
```

## Roadmap, Disclosure & Contributing

- **Roadmap:** See [`ROADMAP.md`](ROADMAP.md) for the path to v1.0 and [`CHANGELOG.md`](CHANGELOG.md) for release history.
- **AI & Funding Disclosure:** Early versions (v0.1–v0.31.0) were rapid-prototyped by a solo maintainer with AI coding assistants under full human review and CI gates. Any NLnet grant-funded work (WP1–WP5) is strictly human-authored (`Grant: NLnet WP#`). Canvix has also applied for FOSS United support ([`CANVIX-FOSS-UNITED-PROPOSAL.md`](CANVIX-FOSS-UNITED-PROPOSAL.md) · [funding.json](https://www.google.com/search?q=funding.json) · [`FUNDING-SCOPE-MATRIX.md`](FUNDING-SCOPE-MATRIX.md)); these are pending applications, not awards.
- **Contributing:** Fork the repo, create a branch, ensure `bun run lint` passes, and open a PR ([`CONTRIBUTING.md`](CONTRIBUTING.md)).

## License

[MIT](https://www.google.com/search?q=LICENSE) © 2026 Ashiq Hussain Mir. Canvix is an independent open-source project and is not affiliated with Canva.
