# ReachInbox Email Scheduler — Project Context

> **Link and status check, 2026-12-19:** Repo is still private, so recruiters cannot open it.

**GitHub:** https://github.com/vajeedashaik/reachinbox-email-scheduler (**PRIVATE** as of 2026-11-18; recruiters cannot open it until it is made public)
**Type:** Full-stack hiring-assignment project for ReachInbox. Last push 2026-10-02. Primary language TypeScript.
**Written:** 2026-11-18 from the README plus direct reads of `rateLimit.service.ts`, `sendEmail.processor.ts` and `email.service.ts`. Load-test numbers below are the README's own; they were NOT re-run.

## What it is
A signed-in user uploads leads, writes an email, and picks a start time, delay between emails and hourly limit. The backend stores every email in Postgres and sends each at its time through Ethereal SMTP using BullMQ delayed jobs (no cron, no polling).

## Stack
- Backend: Node.js, Express, TypeScript, Prisma + PostgreSQL, BullMQ + Redis (AOF, noeviction), Elasticsearch (Postgres fallback), Slack OAuth v2 + webhook, Bull Board at `/admin/queues`, Nodemailer, zod, helmet, sanitize-html, Google OAuth, JWT in httpOnly cookie.
- Frontend: React 19, TanStack Start/Router/Query, Tailwind 4, shadcn/ui, Tiptap.
- Ops: Dockerfiles, `docker-compose(.prod).yml`, Caddyfile, deploy scripts. Whether it is actually deployed is NOT confirmed.

## Verified from source code
- **Atomic claim:** `claimForSending` is one conditional `UPDATE ... WHERE status IN ('SCHEDULED','RATE_LIMITED')`, so at most one worker wins; losers skip SMTP and refund their rate-limit slot.
- **Redis Lua scripts** (`RESERVE_SLOT_LUA`, `RESERVE_GAP_LUA`, `SEND_GATE_LUA`): atomic per-sender and per-campaign slot reservation, per-sender minimum gap on Redis' own clock.
- **Idempotency:** `jobId = email.id`; reservation persisted in job data so a stalled job re-run reuses its slot.
- **Fixed-window trade-off** (up to 2x limit across a boundary) is documented in code comments, as is the single-node-Redis key assumption.
- **At-most-once trade-off:** a hard kill between SMTP accept and the `SENT` write leaves `SENDING`; the re-run marks it `FAILED` ("Delivery uncertain") rather than resend.

## Reported in README, not independently verified
- Startup reconciliation re-creates jobs missing after an API/Redis crash.
- Load test: 1,000 emails, 2 senders, 2 worker processes x concurrency 10, `MAILER_DRY_RUN=true`, 60 s windows. No kill: 1000 sent / 0 failed, no duplicates, max 100 per sender per window. One worker hard-killed at 500 sent: 999 sent / 1 failed (the at-most-once case). Min gap measured 193 ms and 199 ms against a 200 ms setting.
- Elasticsearch search, Slack limit alerts, dashboard features.

## Caveats
- Load test used SMTP **dry-run**, not real Ethereal sends.
- Scripts `test:schedule`, `test:duplicate`, `test:load`, `test:search` are CLI scripts, not an automated unit-test suite (no test runner in package.json).
- Fixed-window rate limiting (documented trade-off).

## Resume wording that is safe
"1,000-email load test on 2 workers (SMTP dry-run) showed no duplicate sends and limits never exceeded." Do NOT claim production traffic, real-world volume or a hard-kill zero-loss result.

## My contribution
[FILL] — not yet provided by the user.
