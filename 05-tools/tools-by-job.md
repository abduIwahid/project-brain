# Tools by job

The agent/AI toolbox (Ponytail, Hallmark, Impeccable, last30days, REA, Graphify, Scrapling, Humanizer, Diagram Design, /taste) lives in `agent-skills-toolbox.md` in this folder. The free-tier stack lives in `free-stack.md`. This file is the wider bench — every tool here is either proven in the owner's projects or a long-established free resource.

## Design
- **Figma** — interface design; also used for as-is replicas of live sites (the replica must be faithful: real screenshots, real layout, real details — never an approximate copy).
- **Canva** — social posts, posters, quick graphics.
- **Unsplash / Pexels** — real premium photography (house rule: photos are backgrounds with a scrim, never AI-generated, no faces in general imagery).
- **Google Fonts** — Anton, Archivo, Instrument Serif, JetBrains Mono are the house faces.
- **Context.dev web-styleguide tool** — extract a site's design tokens (colours, type, spacing) before building your own fresh version in that language. Tokens first, never a clone.

## Frontend
- **UI Layouts** (ui-layouts.com) — component/effect library; verdicts in `../01-design-system/ui-layouts-library.md`.
- **getlayers.ai** — finished sites as full build prompts (method in `../07-prompts/mega-prompt-method.md`).
- **GSAP + ScrollTrigger**, **three.js** — deliberate motion/WebGL (see the Helix Hero prompt).
- **Sileo** — React toasts done properly.
- **SaaS Boilerplate** (github.com/ixartz/SaaS-Boilerplate, 7.5K stars, MIT, pushed 1 Dec 2026) — free full-stack Next.js 16 starter: multi-tenancy + RBAC, Clerk auth, Drizzle ORM, Stripe billing, shadcn/ui, Vitest + Playwright, Sentry, GitHub Actions CI. The actively maintained free starter in a field where the official Vercel one has gone stale — reach for it when a new product needs auth + billing + tests from day one instead of a bare scaffold.

- **TanStack Query** (github.com/TanStack/query, ~51K stars, MIT, updated 18 Dec 2026) — server-state cache for React/Next.js: fetching, caching, background refetch, mutations with invalidation. The missing layer between hand-rolled `useEffect` fetching and a full state library — reach for it when a dashboard/app surface talks to an API repeatedly; client-only UI state still belongs in plain React state/Zustand-class tools, not here.

## Backend & hosting (free tiers that work)
- **Vercel** — Next.js and static sites, serverless functions, custom domains.
- **GitHub Pages** — vanilla sites, zero config.
- **Render** (free web services) + **UptimeRobot** `/health` pings — free backends that stay awake.
- **Hugging Face Spaces** — ML demos and fallback model hosting.
- **Cloudflare** — DNS, and Pages/Workers when a second host is useful.
- **FastAPI full-stack template** (github.com/fastapi/full-stack-fastapi-template, 46K stars, MIT, pushed 3 Dec 2026) — the official production-ready template by FastAPI's creator: FastAPI + SQLModel + PostgreSQL + React + shadcn/ui + Docker + CI/CD. The missing starter for his FastAPI backend stack — reach for it when a new FastAPI + React product starts, instead of wiring the stack by hand.

## Database & BaaS
- **Supabase** — Postgres + auth + RLS + storage (the default for new full-stack work).
- **Neon** — serverless Postgres when Supabase is more than the job needs.

- **Better Auth** (github.com/better-auth/better-auth, ~31.2K stars, MIT, release v1.7.32 on 23 Dec 2026) — framework-agnostic TypeScript auth that runs inside your own app/database: email/password, OAuth, 2FA, organisations, plugins. Now part of Vercel, remains MIT and platform-agnostic. Supabase Auth stays the default when Supabase is the backend; Better Auth is the answer when auth must live in your own Postgres/Next.js app without a hosted auth bill — never hand-roll sessions instead.

## ML / LLM operations
- **Langfuse** (github.com/langfuse/langfuse, 38.5K stars, MIT core, pushed 11 Dec 2026) — open-source LLM/agent observability, evals and prompt management: the "what did my AI feature actually do in production" layer. MLflow tracks training runs, not live LLM calls — this is the missing half beside it.
- **uv** (github.com/astral-sh/uv, 93K stars, Apache-2.0, pushed 11 Dec 2026) — extremely fast Python package/project manager (Rust); replaces pip/venv/pyenv friction in FastAPI and ML projects.

- **Promptfoo** (github.com/promptfoo/promptfoo, ~28.6K stars, MIT, release 0.128.0 on 13 Dec 2026) — CLI/library for evaluating and red-teaming LLM apps: declarative prompt/model/test configs, side-by-side model comparison, prompt-injection/jailbreak scanning, CI gating. Now part of OpenAI but remains open source and MIT. Langfuse watches production calls; promptfoo is the pre-ship test suite beside it — reach for it before any AI feature faces users.
- **Vercel AI SDK** (github.com/vercel/ai, Apache-2.0, v7 since Jun 2026, Node 22+/ESM) — provider-agnostic TypeScript toolkit for streaming AI features in Next.js/React: one API across model providers, `useChat` UI hooks, structured output, tool calling, agents. The default way to add a chat/assistant surface to a Next.js product without hand-rolling streaming; note plain model IDs route via Vercel's AI Gateway unless a provider package is configured directly.

## Quality, SEO, audit
- **is-it-vibecoded** (is-it-vibecoded.vercel.app) — a slop-score sanity check for AI-built sites; pair with the de-slop list in `../01-design-system/frontend-preferences.md`.
- **Google Search Console** — verify, submit sitemap.xml, keep robots.txt + llms.txt + OG cards in place (raster og:image, same-domain, redirect-free).
- The 15-phase audit: `../09-process/website-audit-playbook.md`.

- **Playwright** (github.com/microsoft/playwright, Apache-2.0, Microsoft-maintained, stable 1.65.x Nov 2026) — end-to-end browser testing across Chromium/Firefox/WebKit with auto-waiting, semantic locators, trace viewer and parallel CI sharding. This repo's pre-ship gate says verify live as a user; Playwright is how that check becomes repeatable instead of manual — the first suite to add when a project grows login/checkout/dashboard flows that must not regress silently.

## Domains (free names, honestly labelled)
- **is-a.dev** — free `yourname.is-a.dev` via a GitHub PR; for developer projects; no renewal.
- **runs-on.dev** — free name with CNAME/TXT records; can front a Vercel project properly.
- **eu.org** — free since 1996, volunteer-run, slow manual approval, bring your own nameservers.
- **JS.ORG** — for JavaScript projects, PR-based.
- Cautionary tale: Freenom's free TLDs died in 2023 — **a free name is never truly yours; anything on a CV or in print belongs on a paid registrar domain.**

## Learning
- **NASA Open Science training** (science.nasa.gov/open-science/training) — free, certificated: Open Science Essentials (~2h) and Open Science 101 (~12h); FAIR data and reproducible research, directly useful for ML work.
- **MiniMind** (github.com/jingyaogong/minimind, 72K stars) — train your own 64M-parameter LLM from scratch in ~2 hours, in plain PyTorch (pretraining, fine-tuning, LoRA, DPO, RL). The fastest honest way to learn what actually happens inside LLM training instead of only calling APIs — the right first step before any FYP that trains its own model. Sibling repos: minimind-v (65M VLM) and minimind-o (0.1B omni model).
- **DVC** (github.com/treeverse/dvc, 16K stars, Apache-2.0, pushed 1 Dec 2026) — Git-style versioning for datasets and model files, so an ML run is repeatable on the same data. Not yet used in his projects — the missing layer beside MLflow (MLflow tracks runs, DVC versions the data); the one to reach for when an FYP or ML project needs reproducible data + model versioning.
- **MarkItDown** (github.com/microsoft/markitdown, 201K stars, MIT, pushed 3 Dec 2026) — converts Office/PDF/etc. documents to clean Markdown: exactly the ingestion step for study material, assignment docs, and feeding documents to agents/RAG. Small, single-purpose, official Microsoft repo.
- **roadmap.sh** — public learning roadmaps for almost every stack role.
- **free-for-dev** (github.com/ripienaar/free-for-dev) — the maintained index of free tiers for developers; check it before paying for anything.
