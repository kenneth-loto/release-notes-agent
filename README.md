# Release Notes Agent

A NestJS service that fetches commit history between two release tags and uses an LLM to generate categorized, streamed changelog copy — then optionally publishes it as a GitHub Release.

## What this is

- A backend that turns raw git commit history into readable, categorized release notes (Features / Fixes / Chores / etc).
- A demonstration of a **modular monolith** architecture in NestJS: clean module boundaries, one deployable, no microservice overhead.
- A real streaming implementation — commit categorization happens deterministically, then an LLM (Groq) generates the prose, streamed token-by-token back to the client over SSE.
- A project that assumes clean input. It trusts that commit messages already follow the Conventional Commits spec.

## What this is NOT

- **Not a commit linter.** It does not validate, enforce, or reject commit message formats. That job already belongs to `commitlint` + `husky`, running locally at commit time, before code ever reaches GitHub. This project does not duplicate that.
- **Not a CI/CD pipeline.** It doesn't build, test, or deploy anything. It only reads commit history and writes release notes.
- **Not a multi-tenant SaaS or GitHub Marketplace app (v1).** It's a self-hosted service you point at your own repos, triggered manually or via a webhook you configure yourself. No OAuth install flow, no per-tenant billing, no dashboard for managing multiple external users. (This could be a v2 — see "Explicitly Out of Scope" in `PLAN.md`.)
- **Not a general-purpose AI chatbot.** The LLM has exactly one job: turn a categorized list of commits into well-written changelog prose. No open-ended conversation, no unrelated prompts.
- **Not dependent on paid infrastructure.** Every service used has a free tier sufficient for building and demoing this project (see Stack below).

## Core assumption

Commit hygiene is guaranteed **upstream**, by `commitlint`/`husky`, before this service ever sees a commit. If your commits aren't already Conventional-Commit-formatted, this project's categorization step will not behave correctly — that's expected, not a bug to fix here.

## How it works (high level)

1. A trigger arrives — either a GitHub webhook (on a new tag/release push) or a manual `POST /releases/generate` call.
2. The service resolves the commit range between the previous tag and the new one, fetching commits from the GitHub API — with a fallback path for repos cutting their very first release (no previous tag exists).
3. Commits are deterministically bucketed by their Conventional Commit prefix (`feat`, `fix`, `chore`, etc.) — no AI involved in this step.
4. The categorized commits are sent to an LLM (Groq, free tier), which streams back changelog prose over Server-Sent Events (SSE).
5. Once the stream completes, the assembled markdown is validated (balanced code fences, expected headers present, no leftover prompt artifacts) before anything is saved or published.
6. The final changelog is persisted to Postgres and, optionally, published back to GitHub as an actual Release.

## Stack

| Layer                         | Choice                                                                                  | Why                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Framework                     | NestJS                                                                                  | Modular monolith architecture, DI, guards, interceptors, native SSE support           |
| Language                      | TypeScript                                                                              | Type safety across DTOs, GitHub API responses, and Prisma models                      |
| Database                      | PostgreSQL                                                                              | Relational, reliable, free-tier hosting widely available (Railway, Render, Supabase)  |
| ORM                           | Prisma                                                                                  | Type-safe client, clean migration history, low-complexity schema doesn't need raw SQL |
| AI Provider                   | Groq (free tier)                                                                        | Fast inference, generous free daily quota, no credit card required                    |
| Streaming                     | RxJS Observables + NestJS `@Sse()`                                                      | Native NestJS pattern, no extra libraries needed                                      |
| Source control integration    | GitHub REST API + Webhooks                                                              | Commit history, tag comparison, release publishing                                    |
| Validation                    | `class-validator` / `class-transformer` (DTOs), custom pure-function markdown validator | Strict input contracts, framework-free output validation for fast unit tests          |
| Deployment target (suggested) | Railway / Render free tier                                                              | No-cost hosting sufficient for a portfolio deployment                                 |

## Explicitly not using

- No message queue / broker (Redis, RabbitMQ, Kafka) — a modular monolith with in-process RxJS streams doesn't need one at this scale.
- No microservices — everything runs as a single NestJS application.
- No vector database — this project doesn't do retrieval or search, only categorization + generation.
- No paid AI API — Groq's free tier is sufficient; see `PLAN.md` for fallback provider notes.

## Getting started

See `PLAN.md` for the full build checklist, broken down module by module, in build order.
