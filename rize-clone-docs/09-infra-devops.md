# 09 — Infrastructure & DevOps

Rize runs on AWS (us-west-1) with Stripe/Postmark/New Relic/Rollbar/Amplitude. We mirror the shape with 2026-standard tooling, sized for a small team.

---

## 1. Environments & Hosting

| Component | Choice |
|---|---|
| Cloud | AWS, single region to start (us-east-1 or eu-central-1 for EU residency later) |
| Compute | ECS Fargate (api, workers) — or start on Render/Fly for speed, migrate at scale |
| DB | RDS Postgres 16 (Multi-AZ at revenue), pg_partman; read replica for reports at ~5k users |
| Cache/queue | ElastiCache Redis + BullMQ |
| Storage | S3 (exports, invoice PDFs, avatars) + CloudFront |
| Web dashboard | Vercel (Next.js) or CloudFront+S3 |
| Envs | dev → staging → prod; PR preview deploys for web |

## 2. CI/CD

- GitHub Actions monorepo (pnpm/turborepo): `api`, `workers`, `web`, `desktop`, `android`, `extension`, `shared` (types, tokens, rules engine).
- Backend: test → build image → deploy staging on merge → prod via tagged release; migrations via `migrate deploy` step with lock; zero-downtime (rolling + health checks).
- Schema changes: expand-migrate-contract pattern; never breaking within a release.

## 3. Desktop Release Pipeline (the hard part — Rize's is the model)

- electron-forge makers: dmg+zip (mac arm64/x64 universal), Squirrel .exe/.nupkg + RELEASES (win), deb/rpm/AppImage (linux).
- **Channels:** prod / beta / dev (Rize runs exactly this: `lua`, `lua-beta`, `lua-development`), staged rollouts (10%→50%→100%) with kill-switch.
- macOS: CI signs (Developer ID) + Hardened Runtime + `notarytool` + staple — needs macOS runner + certs in secure keychain.
- Windows: Azure Trusted Signing in CI; SmartScreen reputation warms per release — keep release cadence steady, consider MS Store channel.
- Auto-update: electron autoUpdater (Squirrel) against an S3/CloudFront update feed (or self-hosted Nucleus/Hazel); GitHub Releases acceptable early (Rize uses public GitHub releases repo).
- Crash reporting: Sentry (main + renderer), symbol upload in CI.

## 4. Android Release

- GitHub Actions → Play Console via Gradle Play Publisher; internal → closed → open → prod tracks; staged rollouts.
- Play data-safety form + PACKAGE_USAGE_STATS declaration prepared (see 06 doc); pre-launch report on Firebase Test Lab matrix.

## 5. Observability

| Layer | Tool |
|---|---|
| Errors | Sentry (all apps) |
| APM/metrics | OpenTelemetry → Grafana Cloud (or New Relic, Rize's choice) |
| Logs | Structured JSON → CloudWatch/Loki; titles/URLs scrubbed |
| Product analytics | PostHog (self-host option aligns with privacy story) or Amplitude |
| Uptime/status | Better Stack + public status page |
| Alerts | ingest error rate, queue depth, AI job latency/cost, Stripe webhook failures, partition-creation job |

## 6. Cost Model (early stage, ~2k active users)

| Item | $/mo (est) |
|---|---|
| Fargate api+workers | 150–300 |
| RDS (db.r6g.large Multi-AZ) | 250–400 |
| Redis | 50 |
| S3/CloudFront/misc | 50 |
| Sentry/Grafana/PostHog | 100–200 |
| LLM (see 04 doc, <$1/user) | 500–1,500 |
| Apple ($99/yr) + Play ($25) + Azure signing ($10/mo) | ~20 |
| **Total** | **~$1.2–2.5k/mo** |

## 7. DR & Ops Policies

- RPO ≤ 15 min (WAL), RTO ≤ 4h; backup restore drill quarterly.
- Infra as code (Terraform/SST); no console-clicked resources.
- On-call: founders initially; runbooks for top 10 alerts; incident postmortems public when user-facing (trust content).
