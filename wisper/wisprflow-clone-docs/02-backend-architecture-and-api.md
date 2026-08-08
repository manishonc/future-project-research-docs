# 02 — Backend Architecture & Public API

Purpose: defines Sotto's server-side topology, the real-time dictation hot path, the **public** REST/WS API (differentiator #6 vs Wispr's approval-gated Flow API — https://api-docs.wisprflow.ai), webhooks, the MCP server, auth, and multi-tenancy. Database DDL lives in `03-database-schema.md`; deploy/infra in `09-infra-devops.md`.

## 1. Stack choice & rationale (vs Wispr's verified stack)

Per CANON §3.4. Every row states what Wispr verifiably runs (with evidence URL) and why we match or diverge.

| Layer | Wispr Flow (verified) | Sotto (locked) | Why we match/diverge |
|---|---|---|---|
| Hot-path ingest | INFERRED: Python behind `platform-api.wisprflow.ai` — FastAPI-style `{detail}` error bodies + Python-heavy hiring (https://api-docs.wisprflow.ai, Ashby JDs "Typescript, React, and Python") | **Go WebSocket gateway** (goroutine-per-conn, `gorilla/websocket`/`nhooyr` class) | Python WS at 10k+ concurrent conns needs uvloop tuning + GIL workarounds; Go gives cheap concurrency, predictable p99, static binary on EC2/NLB. Industry-standard upgrade over their Python DNA. |
| Control plane | INFERRED FastAPI (same evidence) | **Python FastAPI** (Pydantic v2, SQLAlchemy 2 async) | Matches original's Python DNA; fastest CRUD/billing/admin iteration; ML team shares the language. |
| ASR | **Own cloud models, Whisper-lineage, context-conditioned** — https://wisprflow.ai/post/technical-challenges, Whisper fork at https://github.com/Wispr-AI/whisper_attention_mask | **Deepgram Nova-3 streaming** primary ($0.0077/min std, $0.0048 promo — https://deepgram.com/pricing) + **Groq whisper-large-v3-turbo** batch fallback ($0.04/hr — https://console.groq.com/docs/model/whisper-large-v3-turbo) + **local Parakeet TDT 0.6b v3 / whisper.cpp** on-device | Owning ASR is Wispr's $81M moat; we rent best-of-breed behind a provider interface and win on *availability* (local fallback) not model ownership. Own fine-tuned ASR = Phase 5. |
| Formatting LLM | **Fine-tuned Llama on Baseten** (TensorRT-LLM, Chains, 100+ tok/s in <250ms) — https://www.baseten.co/resources/customers/wispr-flow/; OpenAI + OpenPipe subprocessors — https://trust.wispr.ai | Day-1 `gpt-4o-mini` class under ZDR; Phase-2 **fine-tuned Llama-3.1-8B** on **Modal or Baseten** (vLLM/TensorRT-LLM), 100+ tok/s, <250ms | Same endgame as Wispr (they proved the architecture); we defer fine-tune spend until the correction-data flywheel exists. |
| DB + auth | **Supabase** (auth host `dodjkfqhwrzqjwkfnthl.supabase.co` in their MDM allowlist — https://docs.wisprflow.ai/articles/1444083812) | **Postgres 16 on Supabase** (auth + DB), partitioned + RLS, RDS migration path | Match. Supabase auth is proven in this exact product category; RLS doubles as tenant isolation (03 §8). |
| Cache/session | Not publicly known | **Redis** (ElastiCache): rate limits, WS session state, idempotency keys, provider health | Standard; nothing exotic. |
| Billing | **Stripe** — https://wisprflow.ai/privacy-policy | **Stripe** (Checkout + Billing + Customer Portal) | Match. |
| Enterprise SSO | SSO/SAML + SCIM, Enterprise-only — https://wisprflow.ai/business | **WorkOS** (SAML + SCIM + Directory Sync) | Buying SSO glue beats building; WorkOS is the default for seed-stage B2B. |
| Cloud | **AWS us-west-2** (`wispr-packages`, `wispr-flow-cdn` S3 buckets; Baseten "AWS workload planes") — https://formulae.brew.sh/api/cask/wispr-flow.json, https://www.baseten.co/resources/customers/wispr-flow/ | **AWS us-west-2**: ECS Fargate (control plane), EC2+NLB (gateway), ElastiCache, S3, CloudFront | Parity keeps our provider RTTs comparable to theirs; details in 09 §2. |
| GPU serving | **Baseten** | **Modal or Baseten** (decision gate in 09 §3) | Modal's scale-to-zero suits our lower Phase-1 volume; Baseten if we replicate their TensorRT-LLM path. |
| Observability | **Sentry** (ingest host `o4506267787395072.ingest.sentry.io` in allowlist) — https://docs.wisprflow.ai/articles/1444083812 | **Sentry** + Grafana Cloud (Prometheus/Loki/Tempo) + public status page day 1 | They had a Jun 2026 outage/reliability crisis (changelog: https://wisprflow.ai/whats-new) and no public status page; we ship one at launch (differentiator #4). |

Key architectural divergence, stated once: **Wispr is cloud-only by explicit choice** ("massive cloud models over edge models" — https://www.notablecap.com/blog/a-keyboard-less-future-reinventing-a-150-year-old-interface-with-wispr-flow). Sotto's backend is therefore designed to be *optional*: every hot-path feature has a local degradation mode, and the server never sees transcript text unless the user opts into sync (CANON §3.2 #2).

## 2. Service topology

```mermaid
flowchart LR
  subgraph Clients
    D[Desktop macOS/Win<br/>Electron + native addons]
    M[iOS / Android]
    A3[3rd-party API & MCP clients]
  end
  subgraph Edge["Edge (EC2 + NLB, us-west-2)"]
    GW[Go WS Gateway<br/>rt.sotto.app]
  end
  subgraph Inference
    DG[Deepgram Nova-3<br/>streaming ASR]
    GQ[Groq whisper-v3-turbo<br/>batch fallback]
    FMT[Format service<br/>gpt-4o-mini ZDR → Llama-3.1-8B<br/>on Modal/Baseten]
  end
  subgraph ControlPlane["Control plane (ECS Fargate)"]
    API[FastAPI<br/>api.sotto.app]
    WH[Webhook dispatcher]
    MCP[MCP server<br/>mcp.sotto.app]
  end
  PG[(Postgres 16<br/>Supabase: auth+DB, RLS)]
  RD[(Redis<br/>ElastiCache)]
  ST[Stripe]
  WO[WorkOS SSO/SCIM]
  OBS[Sentry + Grafana Cloud<br/>status.sotto.app]

  D -- "WSS audio (Opus/PCM)" --> GW
  M -- WSS --> GW
  A3 -- REST/WSS/MCP --> API & GW & MCP
  D & M -- "REST (CRUD, sync)" --> API
  GW --> DG
  GW -- "fallback replay" --> GQ
  GW --> FMT
  GW <--> RD
  GW -- "usage events (async)" --> API
  API <--> PG
  API <--> RD
  API <--> ST
  API <--> WO
  ST -- webhooks --> API
  WO -- webhooks --> API
  WH -- "signed events" --> A3
  GW & API & FMT -.-> OBS
```

Notes:
- The gateway is stateless except for in-flight session buffers; a killed node loses at most the current utterance, which the client retries or finishes locally.
- Control plane never touches audio. Gateway never touches billing. The only shared state is Postgres + Redis.
- Local mode bypasses this diagram entirely (client-only); the gateway is also the *degradation signal* source that tells clients to switch (§3.5).

## 3. Hot path: WebSocket dictation protocol

### 3.1 Transport & audio format

- Endpoint: `wss://rt.sotto.app/v1/stream` (TLS 1.3, HTTP/1.1 upgrade; permessage-deflate disabled — audio is incompressible, JSON frames are tiny).
- Audio: **16 kHz mono**. Desktop on broadband sends **PCM s16le** (256 kbps raw); mobile sends **Opus** 24 kbps (~10x smaller for equivalent speech quality — https://github.com/GoogleCloudPlatform/generative-ai/issues/2480). Contrast: Wispr's WS API takes base64 int16 PCM 16 kHz `append` packets with an optional MessagePack binary mode (https://api-docs.wisprflow.ai/websocket_api.md); we use native **binary WS frames** — no base64 tax on the hot path.
- Frame cadence: **100 ms chunks** (3,200 bytes PCM; latency/overhead sweet spot per streaming-ASR practice — https://voicewriter.io/blog/a-streaming-proxy-for-real-time-asr-abstracting-speech-providers).
- Client runs **Silero VAD** (v5 ONNX, 32 ms windows, <1 ms/chunk CPU — https://github.com/snakers4/silero-vad) and only streams speech; leading/trailing silence is trimmed client-side, saving ~20–30% ASR minutes (INFERRED from typical dictation silence ratios).

### 3.2 Wire protocol

Binary frames = audio. Text frames = JSON control messages, `{"t": <type>, ...}`.

Client → server:

```jsonc
// 1. after WS open (auth also accepted as `Authorization: Bearer` header at upgrade)
{"t":"session.start","session_id":"01J9ZK3W...","auth":"<jwt|sk_live_...>",
 "codec":"pcm_s16le","sample_rate":16000,"language":["en"],  // [] = auto-detect
 "mode":"dictation",              // dictation | edit | command
 "context":{                       // all optional; never persisted (CANON privacy)
   "app":{"bundle_id":"com.tinyspeck.slackmacgap","category":"chat"},
   "textbox":{"before":"Hey team,","selected":"","after":""},
   "dictionary_terms":["Kubecon","Sotto","OKR"],   // client-ranked, ≤200 terms
   "style_id":"sty_01J9..."}}
// 2. binary frames: [4-byte LE seq][payload]  (100 ms each)
// 3. hotkey released → force finalization (maps to Deepgram `Finalize` — https://developers.deepgram.com/docs/finalize)
{"t":"session.commit","last_seq":47}
{"t":"session.cancel"}            // user hit Esc; discard everything
{"t":"ping","ts":1751712000000}   // every 15 s; server echoes "pong"
```

Server → client:

```jsonc
{"t":"session.ready","session_id":"01J9ZK3W...","provider":"deepgram.nova-3","warm":true}
{"t":"transcript.partial","seq":31,"text":"hey can we move the stand up","stable_prefix":21}
{"t":"transcript.final","text":"Hey, can we move the standup to 3pm?","words":9,
 "audio_ms":4200,"asr_ms":180,"detected_language":"en"}
{"t":"format.delta","text_delta":"Hey, can we move"}      // streamed LLM output
{"t":"format.final","text":"Hey, can we move the standup to 3pm?","format_ms":230,
 "usage":{"words_this_week":1873,"soft_limit":4000}}
{"t":"warning.degraded","reason":"asr_latency","suggest":"local","retry_after_s":120}
{"t":"error","code":"provider_unavailable","message":"...","recoverable":true}
{"t":"flow.credit","max_buffered_ms":5000}                 // backpressure window
```

Partials render in the client's Pill as ghost text; only `format.final` is inserted (matches CANON latency definition: hotkey-release → inserted text).

### 3.3 Session state machine (server side)

```
            auth ok                 first audio            session.commit
  CONNECTED ───────► READY ────────► STREAMING ───────────► FINALIZING
      │                │  provider attach │ partials loop        │ ASR final
      │ auth fail      │                  │                      ▼
      ▼                │                  │                 FORMATTING ──► DELIVERED ──► READY (reuse conn)
   CLOSED(4401)        │                  │ stall>1.2s           │ LLM timeout            (next utterance)
                       │                  ▼                      ▼
                       └────────────► DEGRADED ──► (Groq replay │ tell client local) ──► DELIVERED|FAILED
```

- One WS connection serves many utterances (READY ⇆ STREAMING loop); desktop keeps it warm with pings + Deepgram `KeepAlive` (https://developers.deepgram.com/docs/interim-results) so hotkey-press pays zero connection setup. Wispr ships a separate "warm-up API" for the same reason (https://api-docs.wisprflow.ai/warm_up_rest_api.md).
- Per-session gateway state: ring buffer of the utterance audio (cap **6 min / ~12 MB PCM**, mirroring Wispr's 6-min REST cap — https://api-docs.wisprflow.ai/rest_api_transcribe.md), seq counter, provider handle, deadline timers. Nothing written to disk; buffer freed at DELIVERED (ZDR-by-architecture).

### 3.4 Provider fan-out & hedging

- **Warm pool**: gateway maintains N pre-opened Deepgram WS conns per node (`interim_results=true`, `endpointing=10ms`, keyterm prompting from `dictionary_terms`). Session attach = pop from pool (~0 ms) instead of TLS+WS handshake (~150–250 ms).
- **Hedged finalize**: on `session.commit` the gateway sends Deepgram `Finalize`. If the final transcript hasn't arrived **800 ms** after commit, it *concurrently* POSTs the buffered utterance to Groq whisper-large-v3-turbo (batch, ~216x realtime — https://console.groq.com/docs/model/whisper-large-v3-turbo); first usable result wins, loser is cancelled. Hedge fires on <2% of requests at healthy steady state (INFERRED target).
- **Mid-stream stall**: no partial for 1.2 s while audio is flowing → detach, attach to second warm Deepgram conn (different edge), replay ring buffer at 4x realtime. Invisible to user except delayed partials.
- **Formatting hedge**: none day-1 (single LLM call, 1.5 s timeout); if it times out we deliver `transcript.final` text unformatted with `"formatted":false` — raw ASR beats nothing.

### 3.5 Timeout / fallback ladder

| Rung | Trigger | Action | User-visible |
|---|---|---|---|
| 1 | Deepgram attach fails or >250 ms | Retry once on second warm conn | none |
| 2 | Partial stall >1.2 s mid-stream | Provider re-attach + buffer replay | partials pause |
| 3 | No ASR final 800 ms post-commit | Hedge to Groq batch (buffered audio) | +300–600 ms |
| 4 | Groq also fails / total >2.5 s post-commit | `warning.degraded {suggest:"local"}`; client transcribes the *same buffered audio* with local Parakeet | "Finished locally" toast |
| 5 | Gateway unreachable / WS won't open | Client-side circuit breaker → **local mode** for `retry_after` (default 120 s, exp backoff), probe in background | Pill shows local badge |

Rung 4–5 is differentiator #4 ("reliability by architecture") — Wispr's cloud-only design turns provider incidents into total outages (Jun 2026 reliability crisis — https://wisprflow.ai/whats-new); our worst case is local-quality output, never zero output. Client keeps the raw audio until *some* transcript is delivered (parity with Wispr's Recover feature — https://wisprflow.ai/data-controls).

### 3.6 Backpressure

- Server grants a rolling **5,000 ms audio credit window** (`flow.credit`); client pauses streaming (buffers locally) when exhausted. Prevents slow-provider sessions from ballooning gateway memory.
- Per-connection upload ceiling 64 KB/s (2x PCM realtime) enforced with a token bucket; violations → `error {code:"flow_violation"}` + close 1008. Protects against replay-abuse of the ASR budget.
- Gateway node sheds load at >85% memory: stops accepting new sessions (NLB health check flips), in-flight sessions finish. Clients failing to connect go to rung 5 (local).

### 3.7 Latency budget (must sum within CANON §3.5: p50 ≤ 700 ms, p95 ≤ 1.2 s, p99 ≤ 1.8 s)

Measured hotkey-release → formatted text inserted. Partials already ran *during* speech (~150–300 ms behind audio), so the budget only covers the tail:

| Stage | p50 | p95 | Notes |
|---|---|---|---|
| Client: VAD flush + last frame encode | 15 ms | 30 ms | 100 ms framing means ≤1 frame residual |
| Uplink last frames + commit (us-west-2) | 40 ms | 120 ms | RTT 20–60 ms US; mobile worse |
| ASR finalize flush (Deepgram `Finalize`) | 180 ms | 350 ms | https://developers.deepgram.com/docs/finalize |
| Gateway orchestration | 10 ms | 20 ms | Go hot path, zero alloc targets |
| LLM format (4o-mini class, streamed, ~60 out-tokens) | 260 ms | 500 ms | Phase-2 Llama-3.1-8B target <250 ms p95 (CANON §3.4) |
| Downlink final + client dedup | 30 ms | 80 ms | |
| Insertion (paste/AX/SendInput) | 35 ms | 80 ms | client doc; Wispr's method for comparison: https://docs.wisprflow.ai/articles/1621472516 |
| **Total** | **570 ms** | **1,180 ms** | p50 headroom 130 ms; p99 ≤1.8 s absorbed by one hedge rung |

Local path (Parakeet TDT, RTFx 3386) has no network stages: p50 ≤ 500 ms per CANON §3.5.

## 4. Public REST API

Style benchmark: Wispr's gated Flow API — REST `POST /api` + WS `/ws` at `platform-api.wisprflow.ai/api/v1/dash`, API-key or client-JWT auth, base64 16 kHz WAV ≤25 MB/≤6 min, context schema, token-billed, approval-only, no SDKs, no list endpoints, no pagination (https://api-docs.wisprflow.ai). Ours is **self-serve from day 1**, resource-oriented, paginated, idempotent, with published OpenAPI + generated TS/Python SDKs.

- Base URL: `https://api.sotto.app/v1` (TBD-DECISION T1: domain pending trademark/name search, CANON §1).
- Content type `application/json`; audio as base64 in JSON *or* `multipart/form-data` (no base64 tax for big files).
- Versioning: path major (`/v1`) + `Sotto-Version: 2026-09-01` date header for opt-in breaking sub-revisions (Stripe pattern). Deprecations announced ≥12 months out; `Deprecation` + `Sunset` headers on affected routes.
- Pagination: cursor-based everywhere — request `?limit=50&cursor=...`, response `{"data":[...],"has_more":true,"next_cursor":"..."}`. Max `limit` 200.
- Idempotency: `Idempotency-Key: <uuid>` honored on all POSTs; key+route+body-hash cached 24 h in Redis; replay returns the original response with `Idempotent-Replayed: true`; same key + different body → `409 idempotency_conflict`.
- Request IDs: every response carries `X-Request-Id` (ULID), logged end-to-end (Tempo trace ID linked).

### 4.1 Endpoint table

| Method & path | Auth (scope) | Purpose |
|---|---|---|
| `POST /v1/transcriptions` | key/JWT (`dictation:transcribe`) | Batch audio → transcript (+ optional formatting) |
| `GET /v1/transcriptions/{id}` | same | Poll async job (large files) |
| `POST /v1/format` | key/JWT (`dictation:format`) | Text → formatted text (LLM layer alone) |
| `WSS rt.sotto.app/v1/stream` | key/JWT (`dictation:transcribe`) | Streaming dictation (§3) |
| `GET/POST /v1/dictionary/entries` · `PATCH/DELETE /v1/dictionary/entries/{id}` | `dictionary:read` / `dictionary:write` | Personal or team dictionary CRUD |
| `GET/POST /v1/snippets` · `PATCH/DELETE /v1/snippets/{id}` | `snippets:*` | Voice-triggered snippets |
| `GET/POST /v1/styles` · `PATCH/DELETE /v1/styles/{id}` | `styles:*` | Per-app tone profiles |
| `GET /v1/usage` · `GET /v1/usage/daily` | `usage:read` | Word/minute counters, quota state |
| `GET /v1/me` · `PATCH /v1/me/settings` | JWT only | Profile + synced settings blob |
| `GET/POST /v1/orgs` · `GET/PATCH /v1/orgs/{id}` | JWT (`org:admin` for writes) | Org lifecycle |
| `GET/POST/DELETE /v1/orgs/{id}/members` · `POST /v1/orgs/{id}/invites` | `org:admin` | Seats & invites |
| `GET /v1/orgs/{id}/usage` · `GET /v1/orgs/{id}/audit-log` | `org:admin` | Team analytics, audit trail |
| `PUT /v1/orgs/{id}/policies` | `org:admin` (Enterprise) | Enforced privacy/local-only/ZDR, IP allowlist |
| `GET/POST/DELETE /v1/api-keys` | JWT (`keys:manage`) | Self-serve key issuance |
| `GET/POST/DELETE /v1/webhook-endpoints` · `POST /v1/webhook-endpoints/{id}/test` | `webhooks:manage` | Webhook subscriptions |
| `POST /v1/billing/portal` · `POST /v1/billing/checkout` | JWT | Stripe portal/checkout session links |

### 4.2 Core examples

`POST /v1/transcriptions` — request:

```json
{
  "audio": {"format": "wav", "data_base64": "<16kHz mono WAV, ≤25MB / ≤20min>"},
  "language": ["en"],
  "format": {"enabled": true, "style_id": "sty_01J9ZKQ8...", "cleanup": "medium"},
  "context": {
    "app": {"bundle_id": "com.microsoft.VSCode", "category": "code"},
    "textbox": {"before": "// TODO: ", "selected": "", "after": ""},
    "dictionary_terms": ["pgvector", "Sotto"]
  }
}
```

Response `200` (sync path, audio ≤60 s; longer audio → `202` + job polling):

```json
{
  "id": "tr_01J9ZKT5Q2...",
  "object": "transcription",
  "text": "// TODO: add HNSW index on dictionary embeddings",
  "raw_text": "add um an HNSW index on the dictionary embeddings",
  "detected_language": "en",
  "audio_ms": 4180, "words": 8,
  "timings_ms": {"asr": 210, "format": 240, "total": 470},
  "quota": {"cloud_words_used_week": 2311, "cloud_words_soft_limit": 4000}
}
```

Deliberate contrast with Wispr's `POST /api` response `{id, text, detected_language, total_time, generated_tokens}` (https://api-docs.wisprflow.ai/rest_api_transcribe.md): we expose `raw_text` (pre-LLM), per-stage timings, and quota state — the observability their API hides.

`POST /v1/dictionary/entries`:

```json
{"term": "Sotto", "sounds_like": ["sotto", "soto"], "replacement": null,
 "pinned": true, "org_id": null}
```

→ `201 {"id":"de_01J9ZKXH...","object":"dictionary_entry","term":"Sotto","pinned":true,...}`

`GET /v1/usage?period=week` →

```json
{"period_start": "2026-06-28T07:00:00Z", "words_cloud": 2311, "words_local": 9840,
 "audio_seconds": 5065, "sessions": 214, "tier": "free",
 "cloud_soft_limit": 4000, "resets_at": "2026-07-05T07:00:00Z"}
```

### 4.3 Error model

Wispr returns FastAPI-default `{detail: "..."}` on 400/401/413/500 (https://api-docs.wisprflow.ai/rest_api_transcribe.md). We use a typed envelope:

```json
{"error": {"type": "rate_limit_error", "code": "quota_exceeded",
  "message": "Weekly cloud word quota reached; local mode remains unlimited.",
  "param": null, "request_id": "req_01J9ZM0...",
  "doc_url": "https://docs.sotto.app/errors#quota_exceeded"}}
```

| HTTP | `code` values |
|---|---|
| 400 | `invalid_request`, `audio_decode_error`, `unsupported_language` |
| 401 | `invalid_api_key`, `token_expired` |
| 403 | `permission_denied`, `scope_missing`, `org_policy_blocked`, `ip_not_allowed` |
| 404 | `not_found` |
| 409 | `idempotency_conflict` |
| 413 | `payload_too_large` (25 MB, matching Wispr's documented cap for familiarity) |
| 429 | `rate_limit_exceeded`, `quota_exceeded` (+ `Retry-After`) |
| 5xx | `internal`, `provider_unavailable` (503, retryable) |

### 4.4 Rate limits & quotas (per CANON §3.3 tiers)

Enforced in Redis (sliding window + token bucket), keyed `(subject, route_class)`; headers `X-RateLimit-Limit/Remaining/Reset` always present.

| Tier | Cloud words | REST rpm | Concurrent WS | Batch audio/day via API key |
|---|---|---|---|---|
| Free | 4,000/wk soft — at limit the client auto-switches to **unlimited local mode** (no hard-cap cliff; contrast Wispr's 2,000 soft / 5,000 hard — https://wisprflow.ai/pricing) | 30 | 2 | 30 min |
| Pro ($10/mo, $96/yr) | Unlimited (fair use 500k words/mo, then per-request review) | 120 | 4 | 240 min |
| Believer ($199 lifetime) | Pro-equivalent yr 1, then BYO-keys/local (CANON §3.3) | 120 | 4 | 240 min |
| Team ($8/user/mo annual) | Unlimited per seat | 120/user + 600/org pool | 4/user | 240 min/user |
| Enterprise | Unlimited; contractual | Custom | Custom | Custom |
| Developer keys (any tier) | Metered: draws from owner's quota; overage billed per audio-minute | 100 default, raisable | 20 | see TBD T2 |

TBD-DECISION T2: API overage price point (straw-man $0.015/audio-min bundled ASR+format ≈ 2.5x blended COGS; must keep gross margin ≥85% per CANON §3.7).

## 5. Webhooks

- Register via `POST /v1/webhook-endpoints {url, events[], description}` → returns `whsec_...` signing secret (shown once).
- Events (envelope `{id, type, created, api_version, data:{object}}`):
  - `transcription.completed` (async/batch jobs only — **never** contains transcript text unless the endpoint owner set `include_payload:true` AND the user's org policy allows it; default payload is metadata: id, words, audio_ms, timings)
  - `usage.threshold` (50/80/100% of weekly cloud quota)
  - `subscription.created` / `subscription.updated` / `subscription.canceled` / `subscription.past_due` (mirrored post-Stripe-reconciliation)
  - `org.member.added` / `org.member.removed`
  - `dictionary.sync` (team dictionary version bumped)
- Signing: `Sotto-Signature: t=1751712345,v1=<hex HMAC-SHA256(whsec, "{t}.{raw_body}")>`. Receivers must reject if `|now − t| > 300 s` (replay window) or constant-time compare fails. Rotation: two active secrets per endpoint during rotation, both signatures sent (`v1=`, `v1=`).
- Delivery: at-least-once, POST, 10 s timeout, expect 2xx. Retries with jittered backoff: 5 s, 30 s, 2 m, 10 m, 1 h, 6 h, 24 h (7 attempts) → endpoint auto-disabled after 3 consecutive days of 100% failure + `webhook_endpoint.disabled` email. Event log queryable 30 days: `GET /v1/webhook-endpoints/{id}/deliveries`.

## 6. MCP server (differentiator #6)

Wispr publishes **no MCP server and no SDKs** as of 2026-07-05 (NOT FOUND in their docs/npm/PyPI; API is approval-gated — https://api-docs.wisprflow.ai). Sotto ships an MCP server at launch so agents (Claude, IDE agents, internal bots) can use dictation infrastructure as tools.

- Endpoint: `https://mcp.sotto.app/mcp` — **Streamable HTTP** transport (MCP spec 2025-03-26+), stateless JSON-RPC over POST + optional SSE stream for progress.
- Auth: `Authorization: Bearer sk_live_...` (same API keys/scopes as REST). TBD-DECISION T3: add OAuth 2.1 dynamic client registration for consumer MCP clients in Phase 2.
- Rate limits: inherit key's REST budget; `transcribe_audio` counts against audio-minute quota identically to REST.

| Tool | Scope | Effect |
|---|---|---|
| `transcribe_audio` | `dictation:transcribe` | Base64/URL audio → `{text, raw_text, detected_language, words}` |
| `format_text` | `dictation:format` | Rewrite text with a style/cleanup level (no audio needed) |
| `search_dictionary` | `dictionary:read` | pgvector-backed semantic search over the caller's dictionary (03 §5) |
| `add_dictionary_entry` | `dictionary:write` | Add term/sounds-like/replacement |
| `list_snippets` | `snippets:read` | Enumerate snippets (paginated) |
| `get_usage` | `usage:read` | Quota + usage counters for the key's owner |

Example tool schema (as served by `tools/list`):

```json
{
  "name": "transcribe_audio",
  "description": "Transcribe 16kHz mono audio (wav/opus) to text, optionally formatted with the user's Sotto styles and dictionary.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "audio_base64": {"type": "string", "description": "Base64 audio, <=25MB"},
      "audio_url": {"type": "string", "format": "uri"},
      "language": {"type": "array", "items": {"type": "string"}, "description": "ISO 639-1; empty = auto"},
      "format": {"type": "boolean", "default": true},
      "style_id": {"type": "string"}
    },
    "oneOf": [{"required": ["audio_base64"]}, {"required": ["audio_url"]}]
  }
}
```

```json
{
  "name": "add_dictionary_entry",
  "description": "Teach Sotto a proper noun or replacement so future dictation spells it correctly.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "term": {"type": "string", "maxLength": 120},
      "sounds_like": {"type": "array", "items": {"type": "string"}, "maxItems": 8},
      "replacement": {"type": ["string", "null"]},
      "pinned": {"type": "boolean", "default": false}
    },
    "required": ["term"]
  }
}
```

Server behavior: tool errors map 1:1 to §4.3 codes inside MCP `isError` results; `get_usage` is safe for agent polling (cached 10 s). The MCP server is a thin FastAPI sub-app sharing the control plane's service layer — no duplicated business logic.

## 7. Auth matrix

| Principal | Credential | Issued by | Lifetime | Used for |
|---|---|---|---|---|
| End user (apps) | Supabase session JWT (`aud=authenticated`, custom claims `org_ids`, `tier`) | Supabase Auth (email OTP, Apple, Google) | 1 h access / 30 d refresh | REST `/v1/me`, sync, WS stream from our clients |
| Developer / agent | API key `sk_live_...` / `sk_test_...` (256-bit, SHA-256 hash stored, prefix + last4 shown — 03 §3) | Control plane, self-serve | Until revoked; auto-expire option | Public REST/WS/MCP |
| Team admin | Same user JWT + `role=admin\|owner` membership row | org_memberships | — | `/v1/orgs/*` writes |
| Enterprise IdP user | WorkOS SAML → Supabase session (JIT-provisioned) | WorkOS `sso_connections` | per IdP | Same as end user + org policies applied |
| SCIM provisioner | WorkOS Directory Sync bearer | WorkOS | rotated | Webhooks → membership sync (no direct API access) |
| Service (internal) | mTLS + short-lived JWT (`iss=sotto-internal`) | gateway↔control-plane | 5 min | Usage-event ingest, entitlement lookups; **BYPASSRLS role**, see 03 §8 |

Scopes (keys carry a subset; JWTs implicitly hold user-level scopes): `dictation:transcribe`, `dictation:format`, `dictionary:read|write`, `snippets:read|write`, `styles:read|write`, `usage:read`, `org:admin`, `keys:manage`, `webhooks:manage`. Enterprise org policies can *cap* delegated key scopes org-wide (e.g., forbid `include_payload` webhooks, enforce `local_only`).

WS auth: `Authorization` header at upgrade for native clients; browsers use a 60 s single-use ticket from `POST /v1/stream/tickets` (JWT can't ride WS headers in browsers). Wispr's equivalent is `?api_key=Bearer%20<KEY>` in the query string (https://api-docs.wisprflow.ai/websocket_api.md) — we refuse credentials in URLs (they leak into logs).

## 8. Multi-tenancy

- **Model**: `users` ⟂ `orgs` via `org_memberships (role: owner|admin|member|it_admin)`. Personal resources have `user_id` set and `org_id NULL`; team resources (`team dictionary`, shared snippets, policies) have `org_id` set. A user can belong to multiple orgs; the active org rides a JWT claim. `it_admin` = free non-dictating seat (parity with Wispr Enterprise's free IT-admin seats — https://wisprflow.ai/pricing).
- **Isolation**: Postgres RLS on every tenant table, `current_setting('app.current_user_id')` pattern — full policy DDL in `03-database-schema.md` §8. Control plane sets `SET LOCAL` per transaction; gateway never queries tenant tables directly (it calls the control plane's internal entitlement endpoint, cached 60 s in Redis).
- **Per-tenant rate limits**: Redis token buckets keyed `org:{id}` layered above per-user buckets (§4.4); an org-wide runaway script cannot starve other tenants — gateway also enforces a global per-node session cap.
- **Enterprise isolation options** (priced into the $15–18/user/mo target, CANON §3.3): (a) **dedicated inference pool** — reserved Modal/Baseten deployment, no cross-tenant batching, pinned region (Baseten sells Wispr the same private-deployment shape — https://www.baseten.co/resources/customers/wispr-flow/); (b) dedicated gateway node group + NLB IP set for IP-allowlist regimes; (c) **self-host inference** — customer-VPC vLLM/Parakeet containers, our control plane, audio never leaves their network; (d) enforced `local_only` org policy: clients never open the WS at all.
- **Data-plane tenancy invariant** (restated from CANON §3.2): transcript text is not stored server-side by default; opt-in sync stores **client-side-encrypted blobs** (03 §6) so multi-tenancy bugs cannot leak transcript content across tenants even in the worst case.

## 9. TBD-DECISIONs

- **T1**: Final domain/brand (`sotto.app` used throughout; trademark + domain search required per CANON §1).
- **T2**: Developer-API overage pricing (straw-man $0.015/audio-min; must preserve ≥85% GM, CANON §3.7).
- **T3**: MCP OAuth 2.1 support timing (Phase 2 vs launch).
- **T4**: Opus on desktop (PCM chosen for zero encode latency; revisit if gateway egress cost or rural-uplink complaints materialize).
- **T5**: `POST /v1/format` word-quota accounting — free formatting invites LLM-proxy abuse; straw-man: counts at 0.25x words against cloud quota.
- **T6**: MessagePack binary control frames (Wispr offers `Encoding: msgpack` — https://api-docs.wisprflow.ai/websocket_api.md); our binary audio frames already remove the big win — default no.
