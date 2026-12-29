# ContribIQ

**Engineering intelligence for developers.** ContribIQ turns a GitHub history into a *verifiable* profile of real engineering work: PR-centric contribution analysis, collaboration evidence, an evidence-backed skill graph, resume bullets, STAR interview answers, job-description tailoring, and a shareable recruiter dossier.

> Most tools ask *"how active is this developer on GitHub?"* ContribIQ asks a harder question: ***"what engineering work has this developer demonstrably contributed to, and what is the proof?"***

**Contents:** [Overview](#overview) · [Features](#features) · [How it works](#how-it-works) · [Scoring](#scoring-model) · [Eligibility](#repository-eligibility-engine) · [Architecture](#architecture) · [Quick start](#quick-start) · [User manual](#user-manual) · [API](#api-reference) · [Testing](#testing) · [Security](#security--privacy) · [Troubleshooting](#troubleshooting) · [Limitations](#known-limitations)

---

## Overview

### The problem

GitHub profiles are noisy. Commit counts, green squares and star totals reward volume, not substance, and they say nothing about whether work was *reviewed*, *merged*, *tested* or *reverted*. Recruiters can't verify claims on a resume, and developers struggle to turn months of pull requests into concrete, defensible bullet points.

### The solution

ContribIQ treats the **pull request** as the primary unit of engineering contribution. For every PR you authored it collects the changed files (with patches), reviews, review and conversation comments, per-commit CI checks, linked issues and timeline events, stores them as queryable evidence, scores them deterministically, and then uses an LLM *only to interpret that evidence*, never to invent it.

### Why it matters

| For developers | For recruiters and hiring managers |
|---|---|
| Resume bullets and STAR answers that each link to the PRs proving them | A verifiable dossier instead of self-reported claims |
| A skill profile weighted by *evidence*, not keyword lists | Clear separation of own-repo work from real open-source collaboration |
| Bullets tailored to a specific job description | Honest coverage reporting, so partial history is never passed off as complete |
| Full control: exclude repos, purge data, revoke links | Time-limited, revocable share links |

### Design principles

- **Evidence first.** Every claim links to PRs. Claims without evidence are dropped.
- **Deterministic scoring.** Scores are pure functions of collected facts. The LLM classifies and writes but cannot change a score's facts.
- **Honesty over flattery.** Merged is not automatically excellent, closed is not worthless, own-repo work earns no collaboration credit, and missing evidence lowers *confidence*, never fabricates a conclusion.
- **Graceful degradation.** No LLM key? Heuristic fallbacks. No GitHub OAuth? A demo profile still works.

---

## Features

**Analysis**
- **PR-centric evidence collection.** Files and patches, reviews, review/conversation comments, CI checks per commit, linked issues, and timeline events (reverts, superseded).
- **Search-driven discovery** of authored PRs, authored issues, reviews written and commits via the GitHub Search API, using recursive `created:`/`author-date:` window bisection to get past the **1,000-results-per-query ceiling**. Windows that cannot be fully fetched are recorded as `partial`.
- **Repository eligibility engine** with auditable ownership verdicts (see [below](#repository-eligibility-engine)).
- **Snapshot-safe evidence.** Child collections are replaced only when their fetch succeeds; a failed fetch keeps the previous snapshot, with per-collection status and a snapshot version on the PR.
- **Integration outcomes.** Reverted PRs lose acceptance credit but keep technical merit.
- **Six-dimension deterministic scoring** plus repository context and an evidence-confidence rating.
- **Incremental re-runs.** A PR is re-fetched only when its `updated_at` changes; existing rows are rescored without another LLM pass.

**Outputs**
- **Contributions view** with filters, search and a per-PR evidence drawer.
- **Skill graph** aggregated from evidence count, repository diversity and recency, with High/Medium/Low confidence.
- **Insights:** a recruiter summary, resume bullets and STAR answers, each with evidence links. You can pin the ones you like, and pinned insights survive regeneration.
- **Job tailoring:** paste a job description and get a match summary, bullets and STAR answers drawn from your real contributions.
- **Recruiter dossier:** a public, expiring, revocable link (7 / 30 / 90 days) with print-to-PDF styling.
- **Coverage report** (`GET /api/coverage`): search windows completed, eligibility verdicts, per-PR evidence completeness.

**Operations**
- GitHub OAuth (PKCE + state) or a one-click demo profile
- Optional weekly auto-sync via a cron webhook
- Open-source-only mode, per-repo exclusions, and a one-click "delete my data" purge

---

## How it works

```text
GitHub account
      |
      v
 1. DISCOVER      Partitioned GitHub Search: authored PRs, issues, reviews, commits
      |           (date windows bisected to beat the 1,000-result cap; coverage stored)
      v
 2. PR EVIDENCE   Per authored PR: detail, files + patches, reviews, comments,
      |           commits, CI checks, linked issues, timeline (revert/superseded)
      v
 3. ELIGIBILITY   Judge each PR's BASE repo: external / self-owned / controlled org / unknown
      |
      v
 4. CLASSIFY      LLM (batched) assigns category + complexity from the evidence;
      |           keyword heuristics if no LLM key is configured
      v
 5. RESCORE       Deterministic six-dimension score + confidence
      |
      v
 6. SKILLS        Aggregate evidence count + repo diversity + recency -> confidence
      |
      v
 7. INSIGHTS      Evidence-linked bullets, STAR answers, recruiter summary
      |
      v
 Dashboard  /  Recruiter dossier  /  Job-tailored sets
```

`POST /api/analysis/start` launches this as a managed background job; progress is exposed at `GET /api/analysis/status` and the dashboard polls it every 2 seconds while a job is active. Jobs left in `running` for more than 15 minutes are marked failed.

**Discovery details**
- Queries used: `author:` (PRs), `reviewed-by:`, `is:issue author:`, and commit `author:`.
- Bisection never splits below a **14-day** window. History denser than that is marked `partial` in `sync_coverage`, never claimed complete.
- The client is rate-limit aware and retries.
- Contributions are upserted by dedupe key, so merge state and scores stay current.

---

## Scoring model

Each PR is scored on **six independent dimensions** plus repository context. Technical merit and acceptance are scored *separately*, which is the key to keeping the score honest.

| Dimension | Weight | What it looks at |
|---|---:|---|
| Technical substance | 0.22 | Log-dampened change size, breadth across source files, layer spread (source + tests + config) |
| Code quality (proxy) | 0.13 | Inspectable patches, scope discipline, tests shipped with source |
| Testing & validation | 0.12 | Test files added or changed, CI outcome |
| Problem significance | 0.13 | Linked issues, labels, classifier complexity grade |
| Review collaboration | 0.15 | Reviews, approvals, change requests, author replies, **gated by repo eligibility** |
| Acceptance & integration | 0.15 | Merged state, reverts, supersession |
| Repository context | 0.10 | How independent the repo is: external repos score highest, own/controlled repos lowest, with a small bump for member/collaborator association |

Additional rules:
- Raw additions, deletions, commit, comment and reviewer counts are **log-dampened signals**, never direct quality proxies.
- Docs-only or config-only PRs are capped well below substantive source changes. Trivial diffs (about 15 lines or fewer) are capped.
- Missing evidence lowers the **confidence** rating instead of counting as a negative.
- Skill aggregation weights evidence by kind: PR 5, review 3, issue 2, commit 1.

**Calibration.** `backend/tests/fixtures/pr_eval_cases.py` holds 12 hand-built PR archetypes (race-condition fix, SQL-injection fix, docs-only, test-only, reverted, own-repo and others). `test_calibration.py` asserts **ordering invariants**, not exact scores. For example, an unmerged substantial PR must outrank a merged typo fix on *substance* while losing on *acceptance*. See [`backend/CALIBRATION.md`](backend/CALIBRATION.md), including its honest list of limitations (the weights are engineering judgement, not validated psychometrics).

---

## Repository eligibility engine

The repository judged is the PR's **base** repo, which is where the collaboration actually happened. A PR from your personal fork to an upstream project is judged on the upstream.

| Verdict | Meaning | Collaboration credit |
|---|---|---:|
| `ELIGIBLE_EXTERNAL` | Independent repo, including orgs where you are only a *member* | 1.0x |
| `REVIEW_REQUIRED` | Ownership evidence incomplete or contradictory | 0.4x |
| `UNKNOWN` | Repo inaccessible or ownership undeterminable | 0.3x |
| `EXCLUDED_SELF_OWNED` | You own it (or it is a fork of your own repo) | 0x |
| `EXCLUDED_CONTROLLED_ORGANIZATION` | An org you **administer** (admin role = control) | 0x |

Excluded repositories **keep their technical evidence** (it still shows up as portfolio work) but earn no open-source collaboration credit. Browse the verdicts at `GET /api/prs/eligibility`.

---

## Architecture

```text
 Browser (React 19 SPA, Vite dev server :3000)
     |   relative /api/* calls  (Vite proxies to :8001)
     v
 FastAPI backend (:8001)
     |-- routers/    auth, analysis, dashboard, prs, repos, settings, shares, tailored, cron
     |-- services/   pipeline, github_client, evidence, eligibility, scoring,
     |               classifier, insights_gen, tailor_gen
     |-- lib/        db (Motor + indexes), session, llm (OpenAI-compatible), demo
     |
     +--> MongoDB (async via Motor)       users, sessions, contributions, prs + children,
     |                                    skills, insights, jobs, share_tokens, sync_coverage...
     +--> GitHub REST + Search API        user's OAuth token (server-side only)
     +--> Any OpenAI-compatible LLM API   optional
```

### Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Motor (async MongoDB), Pydantic v2, httpx |
| Database | MongoDB (string UUID `id` everywhere, never ObjectId) |
| Frontend | Vite, React 19, TypeScript (strict), Tailwind CSS v4, shadcn/ui on Base UI, TanStack Query, Recharts, Motion |
| Auth | GitHub OAuth with PKCE + state; opaque HttpOnly session cookie |
| AI | Any OpenAI-compatible chat endpoint (OpenAI, OpenRouter, Groq, Together, local vLLM/Ollama) |
| Testing | pytest (+ xdist, asyncio), Playwright workspace for e2e |
| Tooling | yarn, oxlint, `tsc -b` |

### Project structure

```text
ContribIQ/
├── backend/
│   ├── server.py                 # FastAPI app, CORS, router wiring
│   ├── seed.py                   # seeds the demo profile
│   ├── routers/                  # HTTP layer (auth, analysis, dashboard, prs, repos, settings, shares, tailored, cron)
│   ├── services/                 # pipeline, github_client, evidence, eligibility, scoring, classifier, insights_gen, tailor_gen
│   ├── models/contribiq.py       # Pydantic models
│   ├── lib/                      # db, session, llm, demo data, date helpers
│   ├── tests/                    # 72 offline tests + PR evaluation fixtures
│   ├── CALIBRATION.md            # scoring calibration methodology
│   ├── .env.example
│   └── requirements.txt
├── frontend/
│   ├── src/pages/                # Landing, Dashboard, Settings, RecruiterView
│   ├── src/components/           # tabs, PR evidence sheet, repo picker, pipeline progress, ui/*
│   ├── src/lib/                  # api client, session cache, query client
│   └── package.json
├── tests/                        # Playwright e2e workspace
└── memory/SPEC.md                # original app spec
```

---

## Quick start

### Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Python | 3.12+ (project targets 3.13) | |
| Node.js | 20+ (tested on 22) | |
| Yarn | 1.x | `npm i -g yarn` |
| MongoDB | 6+ | Local install **or** Docker |
| Git | any | |

Optional: a GitHub OAuth App (real logins) and an LLM API key (AI-written insights). **Neither is required** to try the demo.

### 1. Clone

```bash
git clone https://github.com/Namraa310806/ContribIQ.git
cd ContribIQ
```

### 2. Start MongoDB

```bash
# Option A: Docker
docker run -d --name contribiq-mongo -p 27017:27017 mongo:7

# Option B: a local mongod already listening on mongodb://localhost:27017
```

### 3. Backend (terminal 1)

```bash
cd backend
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env                 # then edit values (see Configuration)
python seed.py                       # optional: pre-seeds the demo profile
python -m uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```

Check it is up: open <http://localhost:8001/docs> for the interactive API docs.

### 4. Frontend (terminal 2)

```bash
cd frontend
yarn install
yarn dev                             # http://localhost:3000, proxies /api -> :8001
```

### 5. Open the app

Go to **<http://localhost:3000>** and click **"Explore the live demo profile"**. No credentials needed.

### Configuration (`backend/.env`)

| Variable | Required | Purpose |
|---|:---:|---|
| `MONGO_URL` | yes | Mongo connection string, e.g. `mongodb://localhost:27017` |
| `DB_NAME` | yes | Database name, e.g. `contribiq` |
| `APP_URL` | for OAuth | Frontend origin, used to build the OAuth callback (`http://localhost:3000`) |
| `CORS_ORIGINS` | no | Comma-separated allowed origins (default `*`) |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | for real logins | GitHub OAuth App credentials |
| `LLM_API_KEY` | no | Any OpenAI-compatible key. Without it, heuristic fallbacks are used |
| `LLM_BASE_URL` | no | Default `https://api.openai.com/v1` |
| `LLM_MODEL` | no | Default `gpt-4o-mini` |
| `WEBHOOK_CRON_SECRET` | for cron | Bearer secret protecting `POST /api/cron/weekly-sync` |

### Enabling real GitHub login

1. On GitHub: **Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Homepage URL: `http://localhost:3000`
3. Authorization callback URL: `http://localhost:3000/api/auth/github/callback`
4. Copy the Client ID and a generated Client Secret into `backend/.env`, and set `APP_URL=http://localhost:3000`.
5. Restart the backend. The landing page will now offer "Continue with GitHub".

> Never commit your real `.env`. It is git-ignored; only `.env.example` belongs in the repo.

### Enabling AI-written insights

Set `LLM_API_KEY` (and optionally `LLM_BASE_URL` / `LLM_MODEL`) in `backend/.env`. For OpenRouter, for instance: `LLM_BASE_URL=https://openrouter.ai/api/v1` and a model name from their catalogue. Restart the backend.

---

## User manual

### 1. Sign in

- **Demo profile:** click *Explore the live demo profile*. It loads a seeded developer (`alexchen-dev`) with 20 contributions, 11 skills and 9 insights, so you can explore every screen without GitHub access.
- **GitHub:** click *Continue with GitHub* (needs OAuth configured). ContribIQ requests only the `read:user` scope, so it analyses your **public** activity.

### 2. Run an analysis

On the **Dashboard**, click **Analyze My GitHub**. A progress view shows each stage (fetch → classify → skills → insights) and live stats. You can leave the page; the job runs server-side. Re-running is cheap: unchanged PRs are skipped and existing rows are rescored without another LLM pass.

### 3. Explore the dashboard

| Tab | What you get |
|---|---|
| **Contributions** | Every PR, issue, review and commit with category, complexity and impact score. Filter by kind or category and search by text. Open a PR to see its **evidence sheet** (files, reviews, CI, eligibility verdict, score dimensions). |
| **Skills** | Your skill graph: score, confidence (High / Medium / Low), evidence count, repo count and last-used date. |
| **Insights** | A recruiter summary, resume bullets and STAR answers. Each is linked to the PRs that prove it. **Pin** the ones you want to keep. They survive regeneration. |
| **Tailor** | Paste a job description (40 to 8,000 characters) with a title. Get a match summary plus bullets and STAR answers built from your real work. Each job is saved as its own set and can be deleted. Takes roughly 10 to 30 seconds with an LLM. |

### 4. Control what is analysed (Settings)

- **Repository picker:** exclude repos from *future* fetches. Already-analysed work stays visible.
- **Open-source-only mode:** future syncs skip repos you own, collaborate on, or whose owning org you belong to.
- **Weekly auto-sync:** toggle automatic re-analysis (requires the cron webhook to be wired up, see below).
- **Coverage note:** shows how complete your discovered history is.

### 5. Share with a recruiter

1. Go to **Settings → Recruiter dossier link**.
2. Choose an expiry (**7, 30 or 90 days**) and generate the link (`/r/<token>`). One active link per user.
3. Send it. Recruiters need no account.
4. Click **Revoke** any time. Revoked links return 404 and expired ones 410.
5. On the dossier page, **Download PDF** uses the browser print dialog; print styles switch the page to dark-ink-on-white.

A permanent demo dossier is available at `/r/contribiq-demo-dossier`.

### 6. Privacy controls

**Settings → Danger zone** (delete your data button) removes everything derived from your GitHub account (contributions, skills, insights, jobs, share links, tailored sets) while keeping your account and session.

### 7. Scheduled weekly sync (optional)

Set `WEBHOOK_CRON_SECRET`, then have a scheduler call:

```bash
curl -X POST https://<your-host>/api/cron/weekly-sync \
  -H "Authorization: Bearer $WEBHOOK_CRON_SECRET" \
  -H "X-Webhook-Id: run-$(date +%s)" \
  -H "Content-Type: application/json" -d '{}'
```

The endpoint acks with `202`, is idempotent on `X-Webhook-Id`, and re-analyses (one user at a time) users with auto-sync enabled, a stored GitHub token, and a last sync that is empty or 7+ days old.

---

## API reference

All routes live under `/api`. Interactive docs: `http://localhost:8001/docs`.

| Area | Method and path | Purpose |
|---|---|---|
| Auth | `GET /auth/github-url` | Returns `{configured, url}` and sets short-lived state/verifier cookies |
| | `GET /auth/github/callback` | OAuth callback (PKCE + state), sets the session |
| | `POST /auth/demo` | Start a demo session |
| | `GET /auth/me`, `POST /auth/logout` | Current user, sign out |
| Analysis | `POST /analysis/start` | Start a full analysis job |
| | `GET /analysis/status` | Job stage, progress, stats |
| Dashboard | `GET /overview` | Headline stats |
| | `GET /contributions?kind&category&q&limit` | Contribution list |
| | `GET /skills` | Skill graph |
| | `GET /insights` | Bullets, STARs, summary |
| | `POST /insights/{id}/pin` | Pin or unpin an insight |
| | `POST /insights/regenerate` | Regenerate insights only |
| PR evidence | `GET /prs?repo=owner/name&number=N` | Full evidence for one PR |
| | `GET /prs/eligibility` | Ownership verdicts per repo |
| | `GET /coverage` | Sync coverage report |
| Repos | `GET /repos`, `PUT /repos/excluded` | List repos, set exclusions |
| Settings | `PUT /settings/auto-sync`, `PUT /settings/oss-only` | Toggles |
| | `DELETE /user/data` | Purge derived data |
| Sharing | `GET`, `POST`, `DELETE /share` | Manage your link |
| | `GET /share/{token}` | Public dossier |
| Tailoring | `GET`, `POST /tailored`, `DELETE /tailored/{id}` | Job-tailored sets |
| Cron | `POST /cron/weekly-sync` | Scheduled sync webhook |

> Note: `server.py` still contains the starter `GET /api/` and `/api/status` endpoints from the project template. They are harmless but unrel
