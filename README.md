# Credvia

**Professional Community and Career Intelligence Platform**

Credvia combines professional communities, reputation, startup validation, career matching, resume intelligence, and real-time communication in a Next.js application backed by Supabase.

![Next.js](https://img.shields.io/badge/Next.js-14-black)
![React](https://img.shields.io/badge/React-18-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688)

> Status: this README describes the repository as inspected. Some integrations are implemented, while others are present as configuration or scaffolding rather than fully connected user-facing workflows.

## Overview

Credvia is intended for professionals, founders, and job seekers who need more than a static profile. The platform combines:

- Contribution-based professional communities and discussion.
- Profiles, following, endorsements, reputation, and trust signals.
- Startup-idea validation, revision history, founder feedback, and voting.
- Job discovery, resume matching, ATS-oriented analysis, and career guidance.
- Resume extraction through a dedicated Python/FastAPI service.
- Authenticated direct messages and idea discussions backed by Supabase Realtime.

The application is primarily a Next.js 14 App Router project. Supabase supplies authentication, PostgreSQL, storage, row-level security, and realtime subscriptions. AI execution uses persisted run records and a custom worker loop; the repository also contains Inngest function definitions, but no Inngest HTTP serving route was found.

## Key Features

### Community and Professional Network

- Communities, membership, community pages, rules, contributors, and about views.
- Posts, comments, nested discussions, voting, saves, tags, search, and feed ranking.
- User profiles with posts, comments, saved items, reputation, following, and endorsements.
- Notifications with realtime updates.
- Moderation and reporting interfaces and API routes.
- Reputation and trust-oriented data structures and recomputation utilities.

### Startup Validation

- Startup idea creation and detail pages.
- Idea revisions and revision timelines.
- Following, voting, reports, and traction-oriented sorting.
- Founder-focused AI feedback endpoints and UI, with persisted AI run state.
- Startup evidence storage support through Supabase migrations.

### Career and Resume Intelligence

- Career hub and public job/job-detail views.
- Job search, filters, saved jobs, and match views.
- Resume upload, extraction, analysis, and lifecycle-oriented persistence.
- Parsed resume insights, skills, education, projects, ATS analysis, and improvement views.
- Career copilot endpoint backed by structured AI output.
- Job matching and recomputation routes.

### Communication

- Direct-message conversations and idea-based discussions.
- Conversation preferences, read state, presence, reactions, and key-pair endpoints.
- Supabase Realtime subscriptions for messages, reactions, presence, and inbox updates.
- End-to-end encryption primitives and key-pair API routes are present; deployment and user behavior should be verified before describing the feature as fully production-ready.

### Operations and Integrations

- Supabase authentication and middleware-based onboarding/session handling.
- Resend email templates for welcome, password reset, and notification digest flows.
- PostHog analytics initialization and server helpers.
- Sentry instrumentation files/dependencies are present; confirm production DSN and release configuration externally.
- Upstash Redis rate limiting is conditionally enabled.
- Resume extraction supports PDF/DOCX parsing, OCR, deterministic heuristics, and optional Groq/OpenAI-backed LLM processing.

## Screenshots

No verified screenshots are stored in the repository. Add screenshots here after capturing the running application:

```markdown
![Credvia dashboard](docs/screenshots/dashboard.png)
![Career match view](docs/screenshots/career-match.png)
![Resume analysis](docs/screenshots/resume-analysis.png)
```

## System Architecture

```mermaid
flowchart LR
    Browser["Browser / React 18"] --> Next["Next.js 14 App Router"]
    Next --> Auth["Supabase Auth"]
    Next --> DB["PostgreSQL via Supabase"]
    Next --> Storage["Supabase Storage"]
    Next --> Realtime["Supabase Realtime"]
    Next --> Redis["Upstash Redis"]
    Next --> Resend["Resend"]
    Next --> Analytics["PostHog / Sentry"]
    Next --> Worker["Custom AI Worker"]
    Worker --> AIRuns["ai_runs / Supabase"]
    AIRuns --> Provider["Groq / OpenAI / Anthropic adapter"]
    Next --> ResumeAPI["Resume Extractor API"]
    ResumeAPI --> PDF["PDF/DOCX parsing"]
    ResumeAPI --> OCR["Tesseract OCR"]
    ResumeAPI --> LLM["Groq / OpenAI"]
```

### Frontend

The frontend uses the Next.js App Router with React 18, TypeScript, Tailwind CSS, Radix UI primitives, React Query, Zustand, React Hook Form, Zod, TipTap, and Framer Motion. Route groups separate authenticated application pages, public pages, authentication pages, and onboarding.

### Backend

Next.js route handlers under `app/api/v1` implement application APIs. Middleware refreshes Supabase sessions, protects non-public routes, performs selected public-route checks, and applies career-route canonical redirects.

### Database and Storage

Supabase PostgreSQL is the primary persistence layer. Repository migrations cover identity, communities, posts/comments, voting/saves/follows, reputation, notifications, moderation, startup ideas, careers, resume lifecycle, chat, AI runs, and related row-level security. Supabase Storage is used by resume and evidence-related workflows.

### AI and Resume Services

The application has a custom AI execution runtime that persists runs in Supabase, claims and leases them through database RPC helpers, executes feature-specific structured workflows, retries failures, and records execution metadata. The separate FastAPI resume extractor accepts PDF/DOCX uploads, extracts text/layout information, optionally performs OCR, and can call an LLM for structured enrichment.

### Background and Integration Services

- Custom AI worker: `npm run ai:worker` polls the application worker endpoint.
- Optional health-port worker wrapper: `npm run ai:worker:web`.
- Upstash Redis: conditional rate limiting.
- Resend: transactional email helpers.
- PostHog: analytics initialization and server capture helpers.
- Sentry: instrumentation and client/server dependencies/configuration are present.
- Inngest: function definitions exist for reputation, identity recomputation, notifications, and email digest concepts, but no application route that serves Inngest functions was found.

## AI Architecture

```mermaid
sequenceDiagram
    participant UI as Credvia UI
    participant API as Next.js API
    participant DB as Supabase ai_runs
    participant Worker as AI Worker
    participant Provider as Groq/OpenAI/Anthropic

    UI->>API: Request AI feature
    API->>DB: Create/persist run
    Worker->>API: POST /api/v1/ai/worker
    API->>DB: Claim eligible run with lease
    API->>Worker: Execute feature workflow
    Worker->>Provider: Structured generation request
    Provider-->>Worker: Model output
    Worker->>Worker: Parse and validate Zod schema
    Worker->>DB: Mark succeeded or schedule retry/failure
    UI->>API: Read run state/output
```

Implemented AI features and runtime behavior include:

- Feature-specific prompts and Zod schemas for founder feedback, career copilot, and moderation review.
- Provider abstraction and runtime configuration for Groq, OpenAI, and Anthropic.
- Groq key/model isolation and validation in the application runtime.
- Persisted AI run lifecycle with queued, running, succeeded, retried, and failed states.
- Lease-based claiming and heartbeat support.
- Configurable batch size, parallelism, timeout, lease, backoff, and polling limits.
- Structured output parsing and schema validation.
- Retry classification and bounded retry attempts.
- Execution metadata, error metadata, request IDs, output hashes/previews, and run logging in the worker/database layer.
- Worker authentication through `AI_WORKER_SECRET` using a custom header or bearer token.

The resume extractor has its own asynchronous-capable HTTP boundary and optional LLM configuration. It is not the same runtime as the Supabase-backed application AI worker.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Next.js 14.2, React 18.3, TypeScript 5.9 |
| Styling/UI | Tailwind CSS 3.4, Radix UI, Lucide, Framer Motion |
| Forms/validation | React Hook Form, Zod |
| Rich text | TipTap |
| State/data | Zustand, TanStack React Query |
| Backend | Next.js route handlers and middleware |
| Database/auth/storage/realtime | Supabase, PostgreSQL |
| Caching/rate limiting | Upstash Redis (optional/conditional) |
| AI application runtime | Custom persisted worker + Groq/OpenAI/Anthropic adapter |
| AI workflow definitions | Inngest dependency and function scaffolding |
| Resume extraction | Python 3.11, FastAPI, Uvicorn |
| Document processing | PyMuPDF, python-docx, PyTesseract, Pillow |
| OCR | Tesseract OCR |
| Email | Resend and React Email |
| Analytics/monitoring | PostHog and Sentry |
| Testing | Vitest, Testing Library, Playwright |
| Deployment | Vercel workflow, Docker, Fly.io configuration |

## Project Structure

```text
.
├── app/
│   ├── (app)/                 # Authenticated application pages
│   ├── (auth)/                # Login, signup, password flows
│   ├── (onboarding)/          # Onboarding pages
│   ├── (public)/              # Public marketing/jobs/legal pages
│   ├── api/v1/                # Application API routes
│   ├── auth/callback/         # Supabase OAuth callback
│   └── layout.tsx
├── components/                # Feature and UI components
├── emails/                    # React Email templates
├── e2e/                       # Playwright end-to-end tests
├── lib/
│   ├── ai/                    # AI runtime, schemas, workers, retry logic
│   ├── inngest/               # Inngest function definitions
│   ├── resume-extractor/      # Extractor client/configuration
│   ├── supabase/              # Supabase clients and helpers
│   └── ...                    # Matching, chat, reputation, email, utilities
├── scripts/                   # Worker, verification, and production probe scripts
├── services/
│   └── resume-extractor/      # FastAPI/Python extractor
├── supabase/
│   ├── migrations/            # Ordered PostgreSQL migrations
│   ├── config.toml            # Local Supabase configuration
│   └── seed.sql
├── tests/                     # Vitest unit/integration tests
├── .github/workflows/ci.yml   # CI, migration, and Vercel deployment workflow
├── Dockerfile                 # Production Next.js container
├── docker-compose.resume-extractor.yml
├── fly.toml                   # Fly.io Next.js app configuration
├── vercel.json                # Vercel project configuration
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 20 or later.
- npm.
- A Supabase project for database, auth, storage, and realtime.
- Credentials for features you intend to use: AI provider, Resend, Upstash, PostHog, and Sentry.
- Python 3.11 only if running the resume extractor locally.
- Docker optional for containerized resume extraction or the Next.js application.

### Install the Application

```bash
git clone https://github.com/vlaasya10/Credvia.git
cd Credvia
npm ci
cp .env.example .env.local
```

Fill in the required values in `.env.local`; do not commit that file.

### Run Development

```bash
npm run dev
```

Open `http://localhost:3000`.

Useful development commands:

```bash
npm run dev:webpack       # Next.js dev server without Turbopack
npm run build             # Production build
npm run start             # Start a built application
npm run lint
npm run type-check
npm test
npm run test:watch
npm run format
```

### Run the Resume Extractor

From the repository root:

```bash
docker compose -f docker-compose.resume-extractor.yml up --build
```

The compose configuration exposes the service on `http://localhost:8000`. For local Python execution:

```bash
cd services/resume-extractor
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The FastAPI service provides `/`, `/health`, and `/extract`.

## Environment Variables

Use `.env.example` as the baseline. Never commit real values.

### Required for Core Supabase Features

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_DEFAULT_KEY` | Preferred browser publishable key |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Legacy/browser anon-key fallback |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side privileged Supabase operations |

The code accepts either the publishable default key or the anon key for browser configuration.

### Application and AI Worker

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_APP_URL` | Public application URL used in links and email flows |
| `CREDVIA_APP_URL` | Worker target URL; expected to be non-localhost in production |
| `AI_PROVIDER` | Explicit provider: `groq`, `openai`, or `anthropic` |
| `AI_GROQ_API_KEY` | Groq credential for the application AI runtime |
| `GROQ_BASE_URL` | Groq-compatible API base URL |
| `AI_GROQ_MODEL` | Groq model; validated application runtime supports configured allowlisted models |
| `AI_PROVIDER_TIMEOUT_MS` | Provider request timeout |
| `AI_PROVIDER_MAX_RETRIES` | Provider retry count |
| `AI_WORKER_SECRET` | Shared secret for worker-trigger authentication |
| `AI_WORKER_BATCH_SIZE` | Worker batch size |
| `AI_WORKER_LEASE_SECONDS` | Run lease duration |
| `AI_WORKER_MAX_RETRIES` | Maximum worker attempts |
| `AI_WORKER_TIMEOUT_MS` | Per-run timeout |
| `AI_WORKER_BACKOFF_BASE_MS` | Retry backoff base |
| `AI_WORKER_POLL_INTERVAL_MS` | Worker polling interval |
| `AI_WORKER_POLL_JITTER_MS` | Poll jitter; consumed by worker-loop scripts |
| `AI_WORKER_PARALLELISM` | Worker concurrency |

The application runtime also recognizes provider-specific variables for OpenAI and Anthropic. `AI_EXECUTOR_INLINE` is read by executor code for internal execution-mode control and is not documented in `.env.example`; only set it if intentionally testing that mode.

### Optional AI Feature Controls

| Variable | Purpose |
|---|---|
| `AI_FEATURE_FOUNDER_ENABLED` | Enable/disable founder feedback feature |
| `AI_FEATURE_CAREER_ENABLED` | Enable/disable career copilot feature |
| `AI_FEATURE_MODERATION_ENABLED` | Enable/disable moderation review feature |
| `AI_PROMPT_VERSION_FOUNDER` | Founder prompt version override |
| `AI_PROMPT_VERSION_CAREER` | Career prompt version override |
| `AI_PROMPT_VERSION_MODERATION` | Moderation prompt version override |

### Resume Extractor

| Variable | Purpose |
|---|---|
| `RESUME_EXTRACTOR_URL` | Server-side extractor URL |
| `NEXT_PUBLIC_RESUME_EXTRACTOR_URL` | Browser-facing extractor URL |
| `RESUME_EXTRACTOR_TIMEOUT_MS` | Extractor request timeout |
| `RESUME_EXTRACTOR_RETRY_COUNT` | Extractor retry count |
| `RESUME_EXTRACTOR_GROQ_API_KEY` | Extractor-specific Groq key |
| `LLM_ALWAYS_ON` | Enable LLM processing by default |
| `LLM_PROVIDER` | Extractor LLM provider |
| `GROQ_MODEL` | Extractor Groq model |
| `OPENAI_API_KEY` | Optional extractor OpenAI credential |
| `OPENAI_MODEL` | Optional extractor OpenAI model |
| `OCR_ENABLED` | Enable OCR |
| `MAX_INPUT_SIZE_BYTES` | Maximum upload size |
| `MAX_LLM_TEXT_CHARS` | Maximum text sent to the LLM |
| `TRUSTED_SOURCE_CIDRS` | Trusted proxy CIDRs for forwarded headers |
| `ALLOWED_PROXY_CIDRS` | Allowed proxy CIDRs |

The application and extractor AI credentials are intentionally isolated: the extractor-specific key is `RESUME_EXTRACTOR_GROQ_API_KEY`.

### Integrations

| Variable | Purpose |
|---|---|
| `UPSTASH_REDIS_REST_URL` | Upstash Redis REST endpoint |
| `UPSTASH_REDIS_REST_TOKEN` | Upstash Redis token |
| `INNGEST_EVENT_KEY` | Inngest event key |
| `INNGEST_SIGNING_KEY` | Inngest signing key |
| `RESEND_API_KEY` | Resend API credential |
| `NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` | PostHog browser/server project token |
| `NEXT_PUBLIC_POSTHOG_HOST` | PostHog endpoint |
| `SENTRY_DSN` | Sentry server DSN |
| `NEXT_PUBLIC_SENTRY_DSN` | Sentry browser DSN |
| `SENTRY_AUTH_TOKEN` | Sentry release/auth token |
| `CORS_ALLOWED_ORIGIN` | Optional founder-feedback CORS override |
| `CAREER_MATCH_SYNC_SECRET` | Secret protecting career source synchronization |

## Database and Supabase Setup

The repository includes 29 numbered SQL migrations. Apply them to a linked Supabase project:

```bash
npx supabase login
npx supabase link --project-ref <project-ref>
npx supabase db push
```

For a local Supabase stack:

```bash
npx supabase start
npx supabase db reset
```

The local configuration in `supabase/config.toml` enables the database, API, Studio, email testing, authentication, storage, and Realtime. Review authentication redirect settings before using OAuth or password recovery.

Migration areas include:

- Core identity and signup profile bootstrap.
- Communities, posts/comments, votes/saves/follows.
- Reputation and notification/report/moderation support.
- Startup ideas, revisions, follows, and evidence storage.
- Career match foundation and resume lifecycle hardening.
- Persona/onboarding and adaptive intelligence.
- Chat, presence, preferences, reactions, and RLS.
- Shared AI infrastructure and runtime hardening.
- Moderation AI overrides.

Supabase migrations and edge functions should be reviewed against the target environment before applying. The repository does not contain a generated migration reset procedure beyond the local Supabase CLI workflow.

## API Documentation

The application exposes Next.js route handlers at `/api/v1`. Important verified endpoint groups include:

| Area | Endpoint | Methods | Purpose |
|---|---|---|---|
| Auth | `/api/v1/auth/login`, `/api/v1/auth/logout` | POST | Login/logout handlers |
| Users | `/api/v1/users/me` | GET, PATCH | Current user/profile |
| Users | `/api/v1/users/me/onboarding` | POST | Onboarding state |
| Users | `/api/v1/users/[username]` | GET | Public profile |
| Users | `/api/v1/users/[username]/follow` | POST, DELETE | Follow/unfollow |
| Communities | `/api/v1/communities` | GET | Community discovery |
| Communities | `/api/v1/communities/[id]/join` | POST | Join a community |
| Posts | `/api/v1/posts` | GET, POST | Feed post collection |
| Posts | `/api/v1/posts/[id]` | GET | Post detail |
| Posts | `/api/v1/posts/[id]/comments` | GET, POST | Comments |
| Posts | `/api/v1/posts/[id]/vote` | POST | Post voting |
| Ideas | `/api/v1/ideas` | GET, POST | Startup ideas |
| Ideas | `/api/v1/ideas/[id]` | GET | Idea detail |
| Ideas | `/api/v1/ideas/[id]/ai-feedback` | GET, POST | AI feedback lifecycle |
| Jobs | `/api/v1/jobs` | GET | Job discovery |
| Jobs | `/api/v1/jobs/[id]` | GET | Job detail |
| Matches | `/api/v1/matches` | GET | Current career matches |
| Matches | `/api/v1/matches/[id]/save` | POST | Save match |
| Resumes | `/api/v1/resumes` | GET, POST | Resume collection/upload |
| Resumes | `/api/v1/resumes/[id]/extract` | POST | Resume extraction |
| Resumes | `/api/v1/resumes/[id]/analyze` | POST | Resume analysis |
| Career | `/api/v1/career/copilot` | GET, POST | Career copilot |
| Chat | `/api/v1/chat/conversations` | GET | Conversation list |
| Chat | `/api/v1/chat/conversations/[id]/messages` | GET, POST | Messages |
| Chat | `/api/v1/chat/dm` | POST | Direct conversation creation |
| Chat | `/api/v1/chat/me/presence` | PUT | Presence |
| AI runs | `/api/v1/ai/runs` | GET, POST | Create/list AI runs |
| AI worker | `/api/v1/ai/worker` | GET, POST | Authenticated worker trigger |
| Notifications | `/api/v1/notifications` | GET, PATCH | Notifications |

The route handlers should be treated as the source of truth for request bodies and response shapes. Authentication is enforced by middleware and/or route-specific Supabase checks. `/api/v1/ai/worker` requires `AI_WORKER_SECRET`; other routes vary between public, authenticated, and privileged behavior.

### Resume Extractor API

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Extractor status and runtime configuration summary |
| `/extract` | POST | Multipart upload with `file`, optional MIME/filename/request metadata |
| `/` | GET | Service status |

The extractor uses `UploadFile` multipart data and returns a structured extraction response.

## Background Jobs and AI Workflows

### Custom AI Worker

The custom worker is the primary implemented AI background path:

1. A feature route creates or reuses an AI run in Supabase.
2. The run enters a queued/claimable state.
3. The worker loop calls `/api/v1/ai/worker` with the worker secret.
4. The route claims eligible runs using database RPC helpers and leases.
5. Feature-specific workflow code executes a provider request.
6. Output is parsed and checked against Zod schemas.
7. The run is marked successful or requeued/failed according to retry policy.

Start locally:

```bash
npm run ai:worker
```

Run the worker in health-port mode:

```bash
npm run ai:worker:web
```

The worker loop and route configuration clamp polling, batch size, parallelism, retry, and timing values. The route accepts `batchSize`, `leaseSeconds`, and `parallelism` overrides within validated limits.

### Inngest

Inngest client and function definitions are present for reputation events, identity recomputation, notifications, and email digest concepts. No `/api/inngest` or equivalent serving route was found, and no call sites for the exported functions were found. Treat the Inngest layer as scaffolding until a serving route and event publishers are added.

## Testing

The repository includes 74 Vitest test files under `tests/` and Playwright specifications under `e2e/`.

Run application tests:

```bash
npm test
```

Run in watch mode:

```bash
npm run test:watch
```

Run static checks and build:

```bash
npm run lint
npm run type-check
npm run build
```

Run browser tests (requires the app environment and the Playwright setup):

```bash
npx playwright test
```

Run verified career-route checks:

```bash
npm run verify:career-manifest
npm run verify:career-routes
```

The resume extractor has Python tests under `services/resume-extractor/tests/`, but no Python test runner dependency or repository script was identified. The extractor Docker image is the supported local/container execution path.

## Deployment

### Vercel

The repository includes a GitHub Actions workflow that:

1. Installs dependencies with `npm ci`.
2. Runs lint, type checks, tests, build, and career route verification.
3. Optionally links and pushes Supabase migrations.
4. Optionally pulls Vercel configuration, builds, and deploys the prebuilt application.

Required GitHub Actions secrets for the full workflow include Supabase and Vercel credentials. The workflow skips Supabase migration and Vercel deployment when required secrets are absent.

For a manual Vercel deployment, configure environment variables in the Vercel project, apply Supabase migrations, then use the Vercel CLI or the repository workflow.

### Docker

The root `Dockerfile` builds a standalone Next.js 14 application on Node.js 20 and exposes port `8080`.

```bash
docker build -t credvia .
docker run --rm -p 8080:8080 --env-file .env.local credvia
```

The container assumes a production build with all required environment variables available at build/runtime as appropriate.

### Resume Extractor

The extractor has its own Dockerfile, Python 3.11 base image, Tesseract OCR installation, and port default of `10000` in the image. The compose file exposes it on host port `8000`.

```bash
docker compose -f docker-compose.resume-extractor.yml up --build
```

Deploying the extractor separately is recommended when using `RESUME_EXTRACTOR_URL` or `NEXT_PUBLIC_RESUME_EXTRACTOR_URL` to point the application at a remote service.

### Fly.io

`fly.toml` contains a Next.js app configuration using the root Dockerfile, port `8080`, HTTPS, health checks, and an always-on process. Review and supply application secrets before deploying.

## Future Improvements

The repository contains partial or inconsistent areas that should be resolved before production sign-off:

- Add and serve an Inngest HTTP route and event publishers if Inngest is intended to execute background jobs.
- Consolidate the PostHog environment naming (`NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN` in code versus `NEXT_PUBLIC_POSTHOG_KEY` in the older README/example references).
- Verify Sentry initialization and release mapping for both browser and server.
- Confirm that all chat encryption/key-pair behavior is fully production-tested.
- Add verified screenshots and visual regression baselines.
- Add an explicit Python test script/dependency declaration for resume-extractor tests.
- Verify public API authorization and request/response contracts with integration tests across all route groups.
- Add an explicit license file if the project is intended for open-source distribution.

## License and Acknowledgements

The existing project documentation declares **Proprietary**. No `LICENSE` file was found, and the repository package is marked private. If redistribution terms are required, add a license file and update this section.

The project uses open-source libraries listed in `package.json` and `services/resume-extractor/requirements.txt`, including Next.js, React, Supabase, FastAPI, Tailwind CSS, Radix UI, Tesseract, and supporting AI/testing tools.
