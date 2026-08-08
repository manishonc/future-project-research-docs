# 09 — Infrastructure, DevOps & Cost Model

Purpose: environments, AWS layout, GPU/ASR capacity plan, CI/CD (including the desktop signing/update pipeline), observability + SLOs, the monthly cost model at Y1/Y2 (CANON §3.7), and incident response. Architecture context: `02-backend-architecture-and-api.md`; DB sizing: `03-database-schema.md` §10.

Positioning anchor: Wispr runs AWS us-west-2 + Baseten + Supabase + Sentry (https://formulae.brew.sh/api/cask/wispr-flow.json, https://www.baseten.co/resources/customers/wispr-flow/, https://docs.wisprflow.ai/articles/1444083812), states a 99.99% uptime goal (https://wisprflow.ai/post/technical-challenges) and an RTO of 4 hours (https://trust.wispr.ai) — yet had a visible June 2026 outage/reliability crisis (changelog: https://wisprflow.ai/whats-new) with **no public status page**. Differentiator #4: Sotto ships `status.sotto.app` with published SLOs from day 1, and the client degrades to local mode instead of failing (02 §3.5).

## 1. Environments

| Env | Purpose | Shape | Data |
|---|---|---|---|
| `dev` | per-engineer | docker-compose (Postgres 16 + Redis + gateway + control plane) or Supabase branch DBs; ASR/LLM stubbed or personal Deepgram/OpenAI dev keys | seeded fixtures only |
| `staging` | prod-shaped rehearsal | full stack, 1 gateway node, 1 Fargate task/service, Supabase staging project, Modal dev workspace; every desktop `beta`-channel build points here | synthetic + team dogfood; no customer data |
| `prod` | customers | below | RLS + service roles per 03 §8 |

Rules: staging runs the same Terraform with a small `tfvars`; schema migrations hit staging ≥24 h before prod; synthetic dictation probes (§5) run against both; nobody deploys to prod what staging hasn't run.

## 2. AWS us-west-2 layout

Region parity with Wispr keeps our provider RTTs comparable (their S3 buckets are us-west-2 — https://formulae.brew.sh/api/cask/wispr-flow.json). Single-region day 1 + CloudFront; multi-region gateway is Phase 4 (latency, not DR — DR is "clients go local").

```
VPC 10.20.0.0/16 (3 AZs: usw2-az1/2/3)
├─ public subnets:  NLB (gateway), NAT GW ×1 (Y1; ×3 at Y2)
├─ private subnets (app):
│   ├─ EC2 ASG "gateway"  — Go WS ingest, c7g.large ×2 (Y1) / c7g.xlarge ×4 (Y2)
│   │    behind NLB (TCP/443, TLS terminated on-instance, proxy-protocol v2,
│   │    cross-zone on; conn draining 300 s for long-lived WS)
│   ├─ ECS Fargate cluster "control-plane"
│   │    services: api (FastAPI ×3 tasks 0.5vCPU/1GB), webhook-dispatcher (×2),
│   │    mcp (×2), workers (usage-batcher, stripe-sync) — ALB in front of api/mcp
│   └─ ElastiCache Redis 7 — cache.t4g.small primary+replica (Y1) → r7g.large (Y2)
├─ data:
│   ├─ Postgres: **Supabase (managed, external)** day 1 — auth+DB+RLS, matches
│   │    original (CANON §3.4). DECISION GATE → migrate to RDS PG16 Multi-AZ
│   │    (db.r6g.xlarge) when ANY of: >5k paying, SOC 2 audit demands VPC-private
│   │    DB, p99 pooler latency >20 ms, or Supabase egress fees > RDS delta.
│   │    Rehearsed quarterly via logical replication (03 §11 rule 8).
│   └─ S3: sotto-releases (installers/update feeds), sotto-assets, sotto-tfstate,
│        sotto-logs-archive (Loki→S3), all SSE-S3 + versioning + object lock (releases)
├─ CloudFront: dl.sotto.app → sotto-releases (signed URLs off; immutable artifacts)
│    NOTE: local model weights (Parakeet ~600 MB, whisper-large-v3-turbo ~1.6 GB)
│    ship from Cloudflare R2 (zero egress) not CloudFront — see cost model §6.
└─ no audio ever touches S3; gateway buffers are memory-only (02 §3.3)
```

Terraform (v1.9, remote state S3+DynamoDB lock, one workspace per env):

| Module | Contents |
|---|---|
| `network` | VPC, subnets, NAT, endpoints (S3, ECR, Secrets Manager) |
| `gateway` | ASG + launch template (arm64 AL2023, cloud-init pulls signed binary), NLB, health checks, instance-refresh hooks |
| `control-plane` | ECS cluster/services/task defs, ALB, autoscaling (CPU 60% + p95 latency) |
| `redis` | ElastiCache replication group, AUTH token, alarms |
| `rds` | dormant Y1 (count=0); full PG16 Multi-AZ ready for the migration gate |
| `cdn-releases` | S3 buckets, CloudFront, ACM, `dl.sotto.app` DNS |
| `dns-certs` | Route53 zones, ACM certs (api/rt/mcp/status) |
| `secrets` | Secrets Manager: Deepgram/Groq/OpenAI/Stripe/WorkOS keys, webhook signing secrets, rotation lambdas |
| `iam` | task roles, gateway instance role (least privilege: Secrets read, no S3 write) |
| `observability` | Grafana Cloud stack (grafana provider), alert rules, Sentry projects (sentry provider), Better Stack monitors |
| `budgets` | AWS Budgets + anomaly detection → Slack `#eng-alerts` |

## 3. Inference capacity plan (CANON §3.7 constants)

Constants: 150 words/min; median Pro 25k words/mo = 167 min audio; ~24 words/session ⇒ ~35 sessions/day per active user; DAU ≈ 40% of WAU (INFERRED, same as 03 §10).

**Cloud ASR (Deepgram Nova-3 streaming primary; Groq whisper-large-v3-turbo batch fallback — CANON §3.4):**

- Y1 cloud audio: 3,000 paying × 167 min = **501k min/mo**; free tier ~27k users × ~23 cloud min/mo (INFERRED: ~800 of 4,000 weekly cloud words used; local mode absorbs the rest) = **621k min/mo** ⇒ total ≈ **1.12M min/mo**.
- Peak concurrency: 1.12M min/mo = 67.3M audio-sec ÷ 2.63M sec/mo = **26 avg concurrent streams**; ×4 evening peak ×2 headroom ⇒ plan **~200 concurrent** — fits Deepgram PAYG's 150-concurrent ceiling only barely (https://deepgram.com/pricing) → sign Deepgram growth contract at launch (also buys the $0.0048/min promo→committed rate and their opt-out from training data, noted on the same pricing page).
- Y2 cloud audio: 25,000 × 167 = 4.18M + free 95k × 23 = 2.19M ⇒ **6.37M min/mo**; avg 145 concurrent, peak-planned **~1,200** ⇒ enterprise contract + AssemblyAI Universal-Streaming ($0.15/hr — https://www.assemblyai.com/pricing) wired as provider #2 behind the 02 §3.4 interface.
- Groq fallback sizing: hedge+fallback fires <2% of requests ⇒ Y2 ~127k min/mo ÷ 60 × $0.04/hr ≈ **$85/mo** — rounding error; capacity is Groq's problem (batch, 216x realtime — https://console.groq.com/docs/model/whisper-large-v3-turbo).

**Formatting LLM (day-1 `gpt-4o-mini` class API under ZDR; Phase-2 fine-tuned Llama-3.1-8B on Modal/Baseten — CANON §3.4):**

- Token volume: ≈1.7M tokens per median-paying user/mo (CANON §3.7) ⇒ Y1 3k × 1.7M = **5.1B tok/mo**; Y2 25k × 1.7M = **42.5B tok/mo** (+ free tier ≈ Y1 1.2B / Y2 4.2B at ~7% of a median user's words).
- Day-1 (API): cost rides the per-user COGS line (§6); no GPUs to run. 
- Phase-2 self-served Llama-3.1-8B (fp8, vLLM): format calls Y2 = 25k users × 35 sessions/day = 875k req/day; peak ≈ 875k/86,400 × 4 = **40 req/s**; each call ≈ 60 output tokens ⇒ at ≥100 tok/s/stream (CANON target) ≈ 0.6 s busy-time, and an L4/A10G-class GPU sustains ~15–25 concurrent streams with batching (INFERRED from vLLM 8B fp8 throughput; verify in bench) ⇒ peak **2–3 GPUs**, ×2 headroom ⇒ **6 GPU peak, scale-to-zero overnight** (Modal's model; Baseten equivalent is what Wispr buys — https://www.baseten.co/resources/customers/wispr-flow/). Avg-equivalent ≈ 2.5 GPUs ⇒ ~$1.5–2.5k/mo at ~$0.80–1.10/GPU-hr (INFERRED list-price ballpark; verify at contract time) vs $6.25k/mo staying on 4o-mini-class API at Y2 — the fine-tune pays for itself at roughly 12k paying users (breakeven math to re-run with real quotes).
- Modal vs Baseten gate (TBD-DECISION I1): Modal if we value scale-to-zero + Python-native deploys for the eval loop; Baseten if we adopt TensorRT-LLM engine-builder parity with Wispr's stack. Decide at Phase-2 fine-tune, not before.

## 4. CI/CD (GitHub Actions)

Monorepo `sotto/sotto` (gateway/, control-plane/, desktop/, mobile/, infra/). OIDC to AWS (no long-lived keys); environments `staging`/`production` with required reviewers on `production`.

| Pipeline | Stages |
|---|---|
| `gateway.yml` | go vet + golangci-lint → `go test -race` → build arm64 static binary → Trivy scan → sign (cosign) → upload S3 artifact → staging instance-refresh → synthetic WS probe gate (10 min) → prod rolling instance-refresh (max-unavailable 1, 300 s WS drain) |
| `control-plane.yml` | ruff + mypy → pytest (ephemeral PG16 service container, Alembic upgrade+downgrade test) → docker build → Trivy + pip-audit → ECR → ECS staging deploy → smoke (`/healthz`, OpenAPI diff gate) → prod ECS deploy with circuit breaker + auto-rollback |
| `migrations` | squawk lint (03 §11 rules) → staging apply → 24 h soak → prod apply (manual approve) |
| `desktop-release.yml` | detail below |
| `mobile-release.yml` | fastlane (below) |
| `infra.yml` | terraform fmt/validate → plan (PR comment) → apply on merge (staging auto, prod approve) |

All pipelines: SBOM (syft) attached to artifacts; releases are immutable (S3 object lock); every deploy posts to `#deploys` with the Grafana dashboard link.

### 4.1 Desktop release pipeline (the one that can brick trust)

Electron + electron-builder, channels `dev` → `beta` → `stable` (CANON §3.4). Auto-update: **electron-updater with NSIS on Windows** — NSIS is electron-builder's default and recommended target; "Squirrel.Windows target is maintained, but deprecated" (https://www.electron.build/docs/win/, https://www.electron.build/squirrel-windows.html). Note the contrast: Wispr still ships Squirrel on both OSes (`com.electron.wispr-flow.ShipIt`, "Windows Squirrel Setup.exe" — https://docs.wisprflow.ai/articles/1444083812, https://formulae.brew.sh/api/cask/wispr-flow.json).

macOS lane:
1. `electron-builder --mac dmg zip --arm64 --x64` (zip target required for updater).
2. Sign with **Developer ID Application** cert (Apple Developer account; cert in GitHub OIDC-gated Keychain via `apple-actions/import-codesign-certs`), **hardened runtime on**, entitlements limited to `com.apple.security.device.audio-input` + JIT only if the local-LLM runtime needs it — we do NOT disable library validation (the Apr 2026 Wispr teardown flagged their disabled library validation — https://wensenwu.com/thoughts/wispr-flow-investigation; MAS is impossible for this app category anyway due to AX APIs, per research: https://www.mitmllc.com/blog/apple-rejected-my-dictation-app/).
3. Notarize: `xcrun notarytool submit --wait` + `xcrun stapler staple` (https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).
4. Publish `latest-mac.yml` + artifacts to `s3://sotto-releases/desktop/stable/` behind `dl.sotto.app`.

Windows lane:
1. `electron-builder --win nsis --x64 --arm64`.
2. Sign via **Azure Trusted Signing — renamed "Azure Artifact Signing"** (https://azure.microsoft.com/en-us/products/artifact-signing) using `azure/trusted-signing-action`; no hardware token, CI-native. Individual onboarding is US/Canada-limited; we onboard as an entity (https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).
3. SmartScreen: **EV certificates no longer grant instant reputation — the bypass "was removed in 2024"**; all certs build reputation through clean download volume (https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation). Mitigation: submit each release to Microsoft malware analysis, keep one signing identity forever, expect SmartScreen friction for the first weeks and say so on the download page.
4. Publish `latest.yml` + NSIS installer + **differential blockmap** (electron-updater delta updates: clients download ~10–25 MB diffs instead of the ~120 MB installer).

Staged rollout (both OSes), per CANON §3.4: `latest*.yml` served with `stagingPercentage`:
- **5%** for 24 h → **25%** for 48 h → **100%**.
- Halt criteria (any ⇒ freeze percentage + page release owner): crash-free sessions < 99.5% (Sentry release health), update-success rate < 98% (§5 signal #8), insertion-latency p95 regression > 15% vs prior release, or any SEV ≥ 2 attributed to the build.
- Rollback: re-point channel feed to previous version (artifacts immutable, `generateUpdatesFilesForAllChannels: true` keeps N−1 warm); clients on the bad build downgrade on next check. Deletion of a bad release is forbidden — feeds move, artifacts stay (audit).
- Update checks: launch + every 6 h with ±25% jitter (Wispr's staggered-fleet precedent: launch + randomized 30 min–5 h — https://docs.wisprflow.ai/articles/1444083812). Enterprise MDM keys to pin/defer versions ship in the same release (policy names in doc 04).

### 4.2 Mobile

- iOS: fastlane (`match` for certs, `gym`, `pilot`) → TestFlight (internal → 2k-external beta) → App Store phased release (7-day automatic phasing, halt via App Store Connect).
- Android: fastlane `supply` → Play internal → closed → production **staged rollout 5% → 25% → 100%** with the same halt criteria; Play in-app updates API optional (IME apps must be conservative — a broken keyboard is unrecoverable for the user).

## 5. Observability & SLOs

Stack: **Sentry** (desktop main+renderer, iOS, Android, gateway via sentry-go, control plane via sentry-sdk; release health drives rollout halts) + **Grafana Cloud** (Prometheus metrics via OTel collector sidecars, Loki logs, Tempo traces; trace ID = `X-Request-Id` from 02 §4). Synthetic probes: a headless client in 3 regions runs a scripted dictation (canned WAV → WS → formatted text) every 60 s against prod + staging; this is the SLI source for signals 1–3, independent of real-user telemetry (which is opt-in only — privacy stance in doc 06).

Golden signals / SLOs (error budgets reviewed weekly; page = burn rate > 14.4× over 1 h or 6× over 6 h):

| # | SLI | SLO |
|---|---|---|
| 1 | Insertion latency (hotkey-release → formatted final), cloud path | p50 ≤ 700 ms, p95 ≤ 1.2 s (CANON §3.5) |
| 2 | WS connect success rate | ≥ 99.9% monthly |
| 3 | Mid-session WS error rate (abnormal close / `error` frames) | < 0.5% of sessions |
| 4 | Provider failure rate (fallback rung > 0, per 02 §3.5) | < 1% of sessions; alert at 3% over 10 min |
| 5 | Cloud dictation availability (probe success) | ≥ 99.9% monthly (honest number; Wispr claims a 99.99% goal — https://wisprflow.ai/post/technical-challenges) |
| 6 | Control-plane API availability / p99 latency | ≥ 99.95% / ≤ 300 ms |
| 7 | Quota-check latency (Redis path) | p99 ≤ 50 ms |
| 8 | Desktop update success rate per release | ≥ 98% within 7 days |
| 9 | Crash-free sessions (desktop + mobile) | ≥ 99.5% per release |
| 10 | Webhook delivery success within 24 h | ≥ 99.9% |

Alert routing: Grafana Alerting + Sentry → **Better Stack** (on-call + public status page in one tool). `#eng-alerts` for warnings; pager only for SLO burn, SEV1/2 conditions, or security signals. **status.sotto.app is public from day 1** with component-level states (Dictation cloud / API / Sync / Website), subscriber email/RSS, and automated "degraded" posting when signal #4 or #5 alerts fire — the client shows the same state in-app and has already fallen back to local by the time users would notice (02 §3.5; contrast Wispr's Jun 2026 reliability crisis with no status page — https://wisprflow.ai/whats-new).

## 6. Monthly cost model (CANON §3.7; arithmetic shown)

Assumptions repeated from §3: DAU = 40% WAU (INFERRED); paying median 167 cloud min/mo; free user ≈ 23 cloud min/mo; Deepgram at committed/promo $0.0048/min (contract signed at launch — https://deepgram.com/pricing); LLM day-1 ≈ $0.25/median-paying user (CANON: ~1.7M tok at 4o-mini $0.15/$0.60 per M); Y1 revenue ≈ 3,000 paying × $8.50 blended ARPU (mix of $10 monthly / $8 annual-equivalent / Team $8) = **$25.5k MRR**; Y2 = 25,000 × $8.50 = **$212.5k MRR** (Believer one-time revenue excluded — conservative).

**Y1 (30k WAU / 3,000 paying):**

| Line | $/mo | Arithmetic |
|---|---|---|
| Inference COGS — paying ASR | $2,405 | 3,000 × 167 min × $0.0048 |
| Inference COGS — paying LLM | $750 | 3,000 × $0.25 |
| ⇒ per-paying-user COGS | **$1.05** | (2,405+750)/3,000 — under CANON's ≤$1.20 blended target ✓ (at std $0.0077/min it becomes $1.54 → contract matters) |
| Hot-path infra (COGS): gateway EC2 | $130 | 2× c7g.large ≈ $53 + 1 spare (on-demand list, ballpark) |
| NLB + NAT + data transfer | $150 | NLB ~$30 + NAT $35 + egress ~$85 |
| ElastiCache Redis | $50 | 2× cache.t4g.small |
| Supabase (DB+auth, Pro + compute + PITR) | $250 | plan + medium compute add-on |
| **COGS subtotal** | **$3,735** | |
| **Gross margin (CANON check)** | **85.4% ✓** | 1 − 3,735/25,500 |
| Free-tier cloud serving (booked S&M, not COGS) | $1,975 | 27k × 23 min × $0.0048 = $2,981 → routed via Groq batch where latency-tolerant + partial local adoption ⇒ modeled $1,975 (TBD-DECISION I2 tunes this lever; worst case $3.0k) |
| Control plane (ECS Fargate ×7 tasks + staging) | $190 | ~$18/task ×7 + staging ×3 |
| S3 + CloudFront (updates: 30k WAU × 2 upd × 20 MB delta = 1.2 TB) | $130 | 1.2 TB × $0.085 + storage |
| Model weights CDN (Cloudflare R2, zero egress) | $20 | ~1 TB stored variants |
| Sentry (Business) + Grafana Cloud | $290 | $89 + ~$200 usage |
| Better Stack (status + on-call) | $85 | team plan |
| GitHub Team + Actions minutes (mac runners) | $180 | notarization builds are mac-minute hungry |
| Apple ($99/yr) + misc licenses | $30 | amortized |
| WorkOS | $0–250 | $125/connection, passed through to Enterprise deals |
| **Total opex+COGS** | **≈ $6.6k** | 26% of MRR — fine for Y1 |

**Y2 (120k WAU / 25,000 paying):**

| Line | $/mo | Arithmetic |
|---|---|---|
| Paying ASR | $20,040 | 25,000 × 167 × $0.0048 |
| Paying LLM (self-served Llama-3.1-8B, §3) | $2,500 | ~2.5 avg GPUs × ~$1.0/hr × 730 h + Modal fees (INFERRED ballpark; API alternative $6,250) |
| ⇒ per-paying-user COGS | **$0.90** | (20,040+2,500)/25,000 ✓ ≤ $1.20 |
| Hot-path infra: gateway 4× c7g.xlarge | $420 | 4 × ~$105 |
| NLB/NAT/egress | $600 | 3× NAT + higher egress |
| Redis r7g.large ×2 | $360 | |
| Postgres: RDS db.r6g.xlarge Multi-AZ + 500 GB gp3 (post-migration gate) | $1,050 | ~$0.64/hr ×2 ×730 + storage (list ballpark) |
| **COGS subtotal** | **$24,970** | |
| **Gross margin** | **88.2% ✓** | 1 − 24,970/212,500 (≥85% CANON) |
| Free-tier serving (S&M): 95k × 23 min | $6,300 | at blended Groq/Deepgram routing ≈ $0.066/user; worst case all-Deepgram $10.5k |
| Control plane + staging | $600 | ~20 tasks |
| Updates CDN: 120k × 2 × 20 MB = 4.8 TB | $420 | |
| R2 models | $40 | |
| Sentry + Grafana Cloud | $900 | volume tiers |
| Better Stack, GitHub, misc | $400 | |
| WorkOS (20 enterprise connections) | $2,500 | priced into Enterprise $15–18/seat (CANON §3.3) |
| **Total opex+COGS** | **≈ $36.1k** | 17% of MRR |

Sensitivities called out: (a) Deepgram std vs promo/committed pricing swings paying COGS ±47% — the launch contract is a P0 business task; (b) free-tier cloud generosity is the only line that can silently eat margin — the 4,000 words/wk cap + unlimited-local design caps downside at ~$0.11/free user worst case; (c) the Llama fine-tune flips LLM COGS from linear to ~flat above ~12k paying users.

## 7. Incident response (small-team reality)

Severities:

| Sev | Definition | Response |
|---|---|---|
| SEV1 | Cloud dictation down/failing > 25% of sessions, data exposure, billing charging wrongly | Page immediately, all-hands, status page within 10 min, 15-min updates; user impact softened by auto-local-fallback but treated as down |
| SEV2 | SLO hard-breach (latency 2× budget, provider failover stuck, update rollout bricking clients) | Page on-call, status page "degraded", fix or mitigate < 4 h |
| SEV3 | Single-component degradation with working fallback, webhook backlog, staging-blocked deploys | Business hours, ticket + owner |
| SEV4 | Cosmetic/monitoring noise | Backlog |

On-call: 4-engineer rotation, 1 week primary + 1 secondary (founders in rotation until eng ≥ 6); pager budget: if > 2 pages/week for 3 weeks, reliability work preempts roadmap (that's the actual lesson of Wispr's Jun 2026 stretch — https://wisprflow.ai/whats-new). Every SEV1/2 gets a public postmortem on the status page within 5 business days (differentiator #2/#4 credibility: contrast Wispr's Mar 2026 fake-SOC-2/Delve episode and re-audit — https://wisprflow.ai/post/new-independent-audit).

Runbooks (repo `sotto/runbooks`, drilled quarterly in staging):
1. Deepgram degradation → verify signal #4, confirm hedge/Groq engaged, flip provider weight via control-plane flag, status post.
2. Groq fallback saturated → raise rung-4 threshold (clients go local sooner), watch complaint rate.
3. Gateway node memory/leak → drain via NLB deregister (300 s), instance refresh, heap profile artifact.
4. Redis failover → ElastiCache auto; verify rate-limit keys repopulate; quota checks fail-open ≤ 60 s (documented product decision).
5. Supabase/Postgres outage → control plane read-only mode; dictation hot path unaffected (entitlements cached 60 s in Redis; then fail-open for paying-flagged clients).
6. Stripe webhook backlog → replay from `billing.stripe_events` (03 §7), reconcile entitlements job.
7. Bad desktop release → halt `stagingPercentage`, re-point feed N−1 (§4.1), Sentry release-health confirm, postmortem.
8. Cert/secret expiry (ACM, Apple Developer ID, Artifact Signing, Deepgram key rotation) → calendar + Secrets Manager rotation lambdas; break-glass doc.
9. Model CDN outage → clients keep cached weights; new installs fall back to cloud-only with banner.
10. Security incident / suspected key leak → revoke via `api_keys.revoked_at`, rotate signing secrets (dual-secret window, 02 §5), notify per DPA timelines (doc 06).

## 8. TBD-DECISIONs

- **I1**: Modal vs Baseten for Phase-2 Llama serving (gate at fine-tune time; §3).
- **I2**: Free-tier cloud routing policy — all-Deepgram (best UX) vs Groq-batch-on-release (≈3× cheaper, +300 ms, no partials); ship A/B behind a flag, decide on retention data.
- **I3**: RDS migration trigger — the four-condition gate in §2 needs an owner and a quarterly review.
- **I4**: NAT egress optimization (VPC endpoints cover S3/ECR; Deepgram/Groq/OpenAI traffic rides NAT — revisit if NAT line exceeds $500/mo).
- **I5**: Multi-region gateway (us-east-1 + eu-central-1) timing — Phase 4 by latency telemetry, not calendar.
- **I6**: GPU $/hr and AWS list prices used above are ballpark (INFERRED where marked); re-quote all vendor lines at contract time and refresh this table.
