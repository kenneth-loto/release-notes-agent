# PLAN.md — Release Notes Agent Build Plan

This is a module-by-module checklist, in build order. Each module is meant to be completed and tested in isolation before moving to the next — later modules depend on earlier ones being solid, especially the `github` module's first-release fallback.

Companion doc: see `README.md` for what this project is/isn't and the full stack rationale.

---

## 0. Project Setup

- [ ] Initialize NestJS project (`nest new release-notes-agent`)
- [ ] Install core deps: `@nestjs/config`, `class-validator`, `class-transformer`
- [ ] Set up `.env` + `.env.example` with placeholders for:
  - [ ] `DATABASE_URL`
  - [ ] `GITHUB_WEBHOOK_SECRET`
  - [ ] `GITHUB_TOKEN` (personal access token, repo scope, for API calls)
  - [ ] `GROQ_API_KEY`
- [ ] Set up `ConfigModule.forRoot({ isGlobal: true })` in `app.module.ts`
- [ ] Add `.gitignore` entries for `.env`, `node_modules`, `dist`
- [ ] Confirm `bun run start:dev` boots cleanly with an empty `AppModule`

---

## 1. Prisma / Database Layer

**Goal:** a working, migrated schema before any module needs to write to it.

- [ ] Install `prisma` + `@prisma/client`
- [ ] `bunx prisma init` → configure `DATABASE_URL` (local Postgres via Docker, or free-tier hosted instance)
- [ ] Define `Release` model in `schema.prisma`:
  - [ ] `id` (uuid, primary key)
  - [ ] `owner` (string)
  - [ ] `repo` (string)
  - [ ] `previousTag` (string, nullable — null on first-release path)
  - [ ] `newTag` (string)
  - [ ] `rawCommits` (Json — store the raw commit list used)
  - [ ] `categorized` (Json — the bucketed commits sent to the AI)
  - [ ] `markdown` (text, nullable until generation completes)
  - [ ] `status` (enum: `pending`, `streaming`, `completed`, `failed`)
  - [ ] `publishedToGithub` (boolean, default false)
  - [ ] `createdAt` (datetime, default now)
- [ ] Run first migration (`bunx prisma migrate dev --name init`)
- [ ] Create a `PrismaModule` + `PrismaService` (standard NestJS Prisma wrapper, `onModuleInit` connects, `onModuleDestroy` disconnects)
- [ ] Write one throwaway script/test to confirm you can create + read a `Release` row

**Feature checklist — Prisma layer**

- [ ] Schema reflects every field the `releases` module will need (no late migrations mid-build)
- [ ] `PrismaService` is injectable and reused across modules — not re-instantiated per module
- [ ] Migration committed to repo (`prisma/migrations/`)

---

## 2. `github` Module

**Goal:** reliable commit-range fetching, including the first-release fallback, isolated so nothing downstream needs to know which path was taken.

- [ ] Install an HTTP client (`@nestjs/axios` + `axios`, or plain `fetch` with a typed wrapper)
- [ ] Create `GithubService` with methods:
  - [ ] `getTags(owner: string, repo: string): Promise<Tag[]>`
  - [ ] `compareCommits(owner: string, repo: string, prev: string, next: string): Promise<Commit[]>`
  - [ ] `getCommitHistory(owner: string, repo: string, ref: string): Promise<Commit[]>` — fallback path, walks history from `ref` backward
  - [ ] `getCommitRange(owner: string, repo: string, newTag: string): Promise<{ commits: Commit[]; previousTag: string | null }>` — the ONLY method other modules call
  - [ ] `createRelease(owner: string, repo: string, tag: string, body: string): Promise<void>`
- [ ] Implement first-release fallback logic inside `getCommitRange()`:
  - [ ] Call `getTags()`
  - [ ] If fewer than 2 tags exist, or no tag exists before `newTag` → call `getCommitHistory()` instead, return `previousTag: null`
  - [ ] Otherwise → call `compareCommits()` with the tag immediately preceding `newTag`
- [ ] Add typed DTOs/interfaces for `Tag` and `Commit` (map only the fields you actually use: sha, message, author, date)
- [ ] Handle GitHub API rate limiting — read `X-RateLimit-Remaining` header, throw a clear error if exhausted (don't let it fail silently)
- [ ] Handle pagination on `compareCommits`/`getCommitHistory` for repos with large commit counts

**Feature checklist — `github` module**

- [ ] Unit test: repo with 0 tags → falls back to `getCommitHistory`
- [ ] Unit test: repo with exactly 1 tag (the new one being released) → falls back correctly
- [ ] Unit test: repo with 2+ tags → uses `compareCommits` with the correct previous tag
- [ ] Integration test against a real small public repo to confirm actual API shape matches your typed interfaces
- [ ] `getCommitRange()` is the only exported method used outside this module — fallback logic is fully encapsulated
- [ ] Rate limit / auth failure produces a clear, typed error (not a raw axios exception bubbling up)

---

## 3. `changelog` Module (Categorizer)

**Goal:** pure, deterministic bucketing — no AI, no network calls, fastest module to fully test.

- [ ] Create `Categorizer` as a pure class/function (no NestJS DI needed, but fine to wrap in a service for consistency)
- [ ] Define the category map: `feat` → Features, `fix` → Fixes, `chore`/`refactor`/`docs`/`style`/`test` → Maintenance, anything unmatched → Other
- [ ] Parse each commit message's Conventional Commit prefix (regex against `type(scope): description` and `type: description`)
- [ ] Handle edge cases:
  - [ ] Commit message with no colon at all (malformed despite commitlint — shouldn't happen, but don't crash) → bucket into `Other`
  - [ ] Merge commits (`Merge pull request #...`) → exclude from categorized output entirely
  - [ ] Empty commit range (no commits between tags) → return an empty categorized object, let the caller decide what to do (likely skip AI call entirely)
- [ ] Create `PromptBuilder` — takes categorized commits, produces the final prompt string sent to Groq
  - [ ] Prompt explicitly instructs: output only markdown, use only the categories provided, no extra commentary before/after

**Feature checklist — `changelog` module**

- [ ] Unit test: mixed commit list buckets correctly into all categories
- [ ] Unit test: malformed commit message doesn't throw, lands in `Other`
- [ ] Unit test: merge commits are filtered out
- [ ] Unit test: empty commit list returns empty categorized structure without erroring
- [ ] `PromptBuilder` output is deterministic given the same categorized input (needed for reliable testing/demoing)

---

## 4. `ai` Module (Groq + Validation)

**Goal:** streaming LLM integration with safe cleanup on disconnect, and a framework-free validator run once on the assembled output.

- [ ] Install Groq SDK (or use raw HTTP if SDK streaming support is limited)
- [ ] Create `GroqService.streamChangelog(prompt: string): Observable<string>`
  - [ ] Wraps Groq's streaming response into an RxJS `Observable`
  - [ ] Each emitted value is a text chunk
  - [ ] Errors from the Groq API surface as Observable errors, not silent failures
- [ ] Create `markdown-validator.ts` as a **pure function**, zero NestJS imports:
  - [ ] `validateMarkdown(markdown: string): { valid: boolean; errors: string[] }`
  - [ ] Check: code fences are balanced and properly closed (track open/close sequentially, not just even count)
  - [ ] Check: document doesn't end mid-fence (dangling unclosed block)
  - [ ] Check: at least one recognized header exists per category that was in the prompt's categorized input
  - [ ] Check: no leftover template/prompt artifacts (stray `{{`, `}}`, or obvious prompt echo)
  - [ ] Check: output is non-empty and non-trivial (minimum length threshold)
- [ ] Decide and document a retry policy: on validation failure, do NOT auto-retry against Groq silently (burns free-tier quota) — surface the failure, log the raw output, let the caller decide

**Feature checklist — `ai` module**

- [ ] Unit test: `markdown-validator` catches unbalanced fences
- [ ] Unit test: `markdown-validator` catches a dangling unclosed fence at end of document
- [ ] Unit test: `markdown-validator` passes a known-good sample changelog
- [ ] Unit test: `markdown-validator` runs in milliseconds with no NestJS testing module bootstrap required
- [ ] `GroqService` Observable completes cleanly on a normal successful stream
- [ ] `GroqService` Observable errors cleanly (not silently swallowed) on a Groq API failure
- [ ] Fallback provider noted in code comments (OpenRouter or Ollama) in case Groq free tier is rate-limited during demo — not necessarily implemented, but the swap point is clearly isolated to this module

---

## 5. `releases` Module (Orchestration)

**Goal:** wire everything together — this is where the SSE bridge, the validation gate, and persistence all meet.

- [ ] Create `GenerateReleaseDto` with `class-validator` decorators: `owner` (string, required), `repo` (string, required), `newTag` (string, required, semver-ish pattern check)
- [ ] Create `ReleasesService` with:
  - [ ] `orchestrate(dto: GenerateReleaseDto): Promise<{ id: string }>`
    - [ ] Creates a `Release` row in Postgres with `status: pending`
    - [ ] Calls `github.getCommitRange()`
    - [ ] Calls `categorizer` to bucket commits
    - [ ] If empty commit range → mark `status: completed`, `markdown: null` or a "no changes" message, skip AI entirely, return early
    - [ ] Creates an in-memory `Subject<MessageEvent>`, stores it in a `Map<id, Subject>` keyed by the release id
    - [ ] Kicks off `groq.streamChangelog()`, subscribes internally, forwards each chunk into the stored `Subject`, accumulates the full string
    - [ ] On stream complete: runs `markdown-validator` on the assembled string
      - [ ] If valid → updates the `Release` row (`markdown`, `status: completed`), emits a final SSE `complete` event, closes the `Subject`
      - [ ] If invalid → updates `status: failed`, logs raw output, emits an SSE `error` event, closes the `Subject`
    - [ ] Uses `.pipe(finalize(() => cleanup()))` on the Groq observable subscription to guarantee the `Map` entry is removed and connection cleaned up if the client disconnects early
  - [ ] `getStream(id: string): Observable<MessageEvent>` — looks up the `Subject` in the `Map`, returns it (throws a typed 404-equivalent if the id doesn't exist or has already completed)
  - [ ] `listReleases(): Promise<Release[]>`
  - [ ] `getRelease(id: string): Promise<Release>`
  - [ ] `publishToGithub(id: string): Promise<void>` — optional explicit action, calls `github.createRelease()`, sets `publishedToGithub: true`
- [ ] Create `ReleasesController`:
  - [ ] `POST /releases/generate` → calls `orchestrate()`, returns `{ id }` immediately (does not block on generation)
  - [ ] `GET (SSE) /releases/stream/:id` → calls `getStream(id)`
  - [ ] `GET /releases` → `listReleases()`
  - [ ] `GET /releases/:id` → `getRelease()`
  - [ ] `POST /releases/:id/publish` → `publishToGithub()`

**Feature checklist — `releases` module**

- [ ] Full manual flow works end-to-end: `POST /releases/generate` → open `GET /releases/stream/:id` → see tokens arrive → final markdown persisted
- [ ] Disconnecting the SSE client mid-stream does not leave orphaned entries in the `Map` (verify via logging/memory inspection)
- [ ] Invalid markdown output correctly blocks persistence and publishing — confirm by temporarily forcing a bad validator response
- [ ] Empty commit range path (no commits since last tag) does not call Groq at all and completes immediately
- [ ] `GET /releases/:id` on a non-existent id returns a proper 404, not a crash
- [ ] Concurrent generation requests (two different `id`s) don't cross-contaminate streams

---

## 6. `webhooks` Module

**Goal:** wired up last, once the manual endpoint has already proven the pipeline works — so any bug found here is isolated to GitHub integration, not the core pipeline.

- [ ] Create `WebhooksController` with `POST /webhooks/github`
- [ ] Implement HMAC-SHA256 signature verification:
  - [ ] Read `X-Hub-Signature-256` header
  - [ ] Compute HMAC of the raw request body using `GITHUB_WEBHOOK_SECRET`
  - [ ] Use a timing-safe comparison (`crypto.timingSafeEqual`), not `===`
  - [ ] Reject (401) any request that fails verification, before touching the payload
  - [ ] **Note:** NestJS's default body parser JSON-parses the body before your handler sees it — you need the raw body available for signature verification. Configure raw body capture (`rawBody: true` in `NestFactory.create` options, or a custom middleware) before this will work correctly.
- [ ] Parse the webhook payload — filter for the specific event type you care about (`release: created` or a `push` matching `refs/tags/*`)
- [ ] Extract `owner`, `repo`, `newTag` from the payload and call `releasesService.orchestrate()`
- [ ] Ignore/200-ack any webhook event type you're not handling (don't error on events you don't care about — GitHub will retry/flag repeated failures)
- [ ] In your GitHub repo settings, configure the actual webhook: payload URL, secret (matching `.env`), content type `application/json`, select events

**Feature checklist — `webhooks` module**

- [ ] Request with an invalid/missing signature is rejected with 401, never reaches `orchestrate()`
- [ ] Request with a valid signature but an irrelevant event type returns 200 without side effects
- [ ] Request with a valid signature and a relevant event type successfully triggers generation (verify by checking a new `Release` row appears)
- [ ] Raw body capture confirmed working (log the raw body once during dev to be sure it's not pre-parsed JSON)
- [ ] Tested against a real webhook delivery from GitHub, not just a manually-crafted local request (GitHub's webhook delivery UI lets you redeliver test payloads)

---

## 7. Cross-Cutting / Polish

- [ ] Global `ValidationPipe` (`whitelist: true, forbidNonWhitelisted: true`) registered in `main.ts` so DTOs actually enforce their contracts
- [ ] Global exception filter for consistent error response shape across all modules
- [ ] Basic logging interceptor (log method, path, duration) — not full observability, just enough to debug during demo
- [ ] `README.md` reviewed for accuracy against what actually got built (update if scope shifted during implementation)
- [ ] Deploy to a free-tier host (Railway/Render), confirm webhook + manual endpoints both work against the deployed URL, not just localhost

---

## Explicitly Out of Scope (v1)

Do not build these unless the plan is revisited:

- [ ] ~~Commit message validation/enforcement~~ — commitlint's job
- [ ] ~~Multi-repo dashboard / GitHub App marketplace installation~~ — deferred scaling story
- [ ] ~~Editing/regenerating a changelog after it's published~~ — v1 is generate-once
- [ ] ~~Support for non-Conventional-Commit repos~~ — would require reintroducing parsing/enforcement logic this project deliberately avoids
- [ ] ~~Vector search / embeddings~~ — not relevant to this project's job

---

## Build Order Summary

```
0. Project setup
   ↓
1. Prisma schema + migration
   ↓
2. github module (+ first-release fallback)   ← test this fallback FIRST, every repo's first release hits it
   ↓
3. changelog module (categorizer — pure logic, fast to verify)
   ↓
4. ai module (Groq streaming + markdown validator)
   ↓
5. releases module (orchestration — SSE bridge, validation gate, persistence)
   ↓
6. webhooks module (wired last, once manual flow is proven end-to-end)
   ↓
7. Polish + deploy
```
