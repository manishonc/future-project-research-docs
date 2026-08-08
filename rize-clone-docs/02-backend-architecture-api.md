# 02 — Backend Architecture & API Design

Modeled on Rize's verified architecture (GraphQL at `/api/v1/graphql`, Bearer API keys, Relay pagination, webhooks, MCP server), modernized where sensible.

---

## 1. Stack Choice

Rize's backend is almost certainly Rails + graphql-ruby + Postgres. For a 2026 build, industry-standard equivalent:

| Layer | Choice | Rationale |
|---|---|---|
| Language/framework | **TypeScript + Node.js (NestJS)** or Rails 8 | TS shares types with Electron/React/Android(KMP via codegen); NestJS has first-class GraphQL. Rails if team prefers Ruby — either works. |
| API | **GraphQL** (Apollo Server / Pothos) + REST ingest endpoint | GraphQL for dashboard/client CRUD (matches Rize); plain REST for the high-volume event ingest path (cheaper, cacheable, retryable) |
| DB | **PostgreSQL 16+** (see 03-postgres-schema.md) | Partitioned events, JSONB, row-level security for teams |
| Cache/queue | **Redis** + **BullMQ** (or Sidekiq) | AI categorization jobs, report generation, webhook delivery, rollups |
| AI service | Separate worker service (see 04-ai-spec.md) | Isolates LLM latency/cost from request path |
| Auth | **Email magic link + Google OAuth** (like Rize) + optional password; **WorkOS** for enterprise SSO/SAML/SCIM | Matches Rize exactly (they use WorkOS) |
| Payments | **Stripe** (subscriptions + metered seats) | What Rize uses |
| Email | **Postmark** (transactional) + **Mailchimp/Loops** (marketing) | What Rize uses |
| Observability | Sentry (errors) + OpenTelemetry + Grafana/New Relic; Amplitude/PostHog (product analytics) | Rize: Rollbar + New Relic + Amplitude |
| Hosting | AWS (RDS Postgres, ECS/Fargate, S3, CloudFront) — see 09-infra doc | Matches Rize (AWS us-west-1) |

## 2. Service Topology

```
                    ┌─────────────────────────────────────────────┐
 Desktop clients ──▶│  Ingest API (REST)  /v1/ingest/heartbeats   │──▶ events (Postgres, partitioned)
 Android client  ──▶│  batched, idempotent, offline-replayable    │
 Browser ext     ──▶└─────────────────────────────────────────────┘
                    ┌─────────────────────────────────────────────┐
 Web dashboard  ───▶│  GraphQL API  /api/v1/graphql               │◀── API keys / session / OAuth
 Desktop UI     ───▶│  (queries, mutations, subscriptions)        │
 MCP server     ───▶└─────────────────────────────────────────────┘
                    ┌──────────────┐ ┌──────────────┐ ┌───────────┐
                    │ AI worker    │ │ Rollup worker│ │ Webhook   │
                    │ (categorize, │ │ (hourly/daily│ │ dispatcher│
                    │ entry-gen,   │ │ aggregates)  │ │ (retries) │
                    │ insights)    │ └──────────────┘ └───────────┘
                    └──────────────┘
                    ┌──────────────┐ ┌──────────────┐ ┌───────────┐
                    │ Report/PDF   │ │ Integration  │ │ Billing   │
                    │ service      │ │ sync workers │ │ (Stripe)  │
                    └──────────────┘ └──────────────┘ └───────────┘
```

Start as a **modular monolith** (one deployable + workers); split services only when scale demands. Two-person-team-friendly, like Rize was.

## 3. Ingest API (the hot path)

ActivityWatch-style **heartbeat model** — the single highest-leverage design decision. Clients poll the focused window locally (~1s) but only ship **state changes**, merged client-side.

```
POST /v1/ingest/batch
Authorization: Bearer <device_token>
{
  "device_id": "uuid",
  "events": [
    {
      "client_event_id": "uuid",        // idempotency key
      "kind": "window|browser_tab|afk|meeting|android_app",
      "started_at": "2026-07-05T09:12:03.000Z",
      "duration_ms": 184000,            // grows on heartbeat-extension
      "app": "Figma", "bundle_id": "com.figma.Desktop",
      "title": "Homepage v3 – Tempo",
      "url": "https://...",             // browser events only
      "meta": { }
    }
  ]
}
→ 207 multi-status per event (accepted / duplicate / invalid)
```

Rules:
- **Idempotent upsert** on `(user_id, device_id, client_event_id)`; same-start growing-duration events update in place (heartbeat semantics server-side).
- Clients queue offline in local SQLite and replay in order; server accepts up to 30 days of backfill.
- Rate limit per device; payloads gzipped; batch ≤ 500 events.
- Titles/URLs are sensitive: TLS only, encrypted at rest, never logged.

## 4. GraphQL API (public, Rize-parity)

- Endpoint: `POST /api/v1/graphql`; GraphiQL playground at `/api/v1/graphiql`.
- Auth: `Authorization: Bearer <api_key>` (user-generated in Settings → API), or session cookie for first-party apps.
- Relay-style cursor pagination: `edges { node cursor } pageInfo { hasNextPage endCursor }`, `first/after`.
- Errors: `extensions.code` — `AUTHENTICATION_ERROR`, `AUTHORIZATION_ERROR`, `VALIDATION_ERROR`, `NOT_FOUND`, `RATE_LIMITED` (+`retry_after_seconds`), `SUBSCRIPTION_ERROR`. (Mirrors Rize/MCP error codes.)

### Core schema sketch

```graphql
type Query {
  currentUser: User!
  clients(first: Int, after: String): ClientConnection!
  projects(first: Int, after: String, clientId: ID): ProjectConnection!
  tasks(projectId: ID, first: Int, after: String): TaskConnection!
  timeEntries(from: DateTime!, to: DateTime!, status: EntryStatus,
              projectId: ID, clientId: ID, userId: ID,
              first: Int, after: String): TimeEntryConnection!
  timeAllocation(from: DateTime!, to: DateTime!,
                 groupBy: [AllocationGroup!]!): [AllocationBucket!]!   # category/client/project/app/day
  appsUsed(from: DateTime!, to: DateTime!): [AppUsage!]!               # app, titles, urls, duration
  focusMetrics(from: DateTime!, to: DateTime!): FocusMetrics!
  team: Team
  teamTimeEntries(...): TimeEntryConnection!        # admin, approved+team-tagged only
  teamAllocation(...): [AllocationBucket!]!
  reports(...): ReportConnection!
  invoices(...): InvoiceConnection!
}

type Mutation {
  createClient(input: ClientInput!): ClientPayload!
  createProject(input: ProjectInput!): ProjectPayload!   # matches Rize's createProject
  createTask(input: TaskInput!): TaskPayload!
  createTimeEntry(input: TimeEntryInput!): TimeEntryPayload!
  updateTimeEntry(id: ID!, input: TimeEntryInput!): TimeEntryPayload!
  deleteTimeEntry(id: ID!): DeletePayload!
  approveTimeEntries(ids: [ID!]!): BatchPayload!
  rejectTimeEntries(ids: [ID!]!): BatchPayload!
  generateTimeEntries(from: DateTime!, to: DateTime!, instructions: String): GeneratePayload!  # async job
  regenerateTimeEntry(id: ID!, instructions: String): GeneratePayload!
  approveTagSuggestion(entryId: ID!, suggestionId: ID!): TimeEntryPayload!
  upsertTrackingRule(input: RuleInput!): RulePayload!
  setBillableRate(input: RateInput!): RatePayload!
  createInvoice(input: InvoiceInput!): InvoicePayload!
  inviteTeamMember(email: String!, role: TeamRole!): InvitePayload!
  createWebhook(input: WebhookInput!): WebhookPayload!
  createApiKey(name: String!): ApiKeyPayload!
}

enum EntryStatus { ACTIVE PENDING GENERATING FAILED REJECTED APPROVED }  # Rize statuses + APPROVED
```

`Subscription` (WebSocket) for live dashboard: `timeEntryUpdated`, `teamPresenceChanged`.

## 5. Webhooks

Events (Rize parity): `time_entry.created|updated`, `session.created|updated`, `task.created|updated`; add `invoice.created`, `report.generated`.

- Configured in-app with event viewer (delivery log + payload inspector + redelivery).
- HMAC-SHA256 signature header (`X-Tempo-Signature`), 5 retries with exponential backoff, auto-disable after 7 days of failures.

## 6. MCP Server (Rize parity — theirs is public on GitHub)

- Streamable HTTP at `mcp.tempo.app/mcp`. OAuth 2.0 authorization-code + **PKCE**, dynamic client registration (RFC 7591), discovery at `/.well-known/oauth-authorization-server`. 2h access tokens, refresh tokens. Scopes: `read`, `write`.
- **Tools (~24, mirror Rize's):** time entries (list mine/team, get/create/update/delete), AI (generate_time_entries, regenerate_time_entry, approve/reject_time_entries, approve_tag_suggestion), analytics (get_my_time_allocation, get_team_time_allocation, list_my_apps_used), clients/projects/tasks CRUD, invite_team_member.
- Rate limits: 100 req/min/user; 15/min for generate/regenerate; max 3 regens/entry.
- Reference implementation: `github.com/rize-io/mcp-server` (MIT) — study it directly.

## 7. Integration Sync Workers

Per-integration OAuth apps; sync jobs on schedule + webhooks where offered:
- **Calendar (Google/Outlook):** incremental sync API/delta tokens → meeting events into ingest pipeline, keyword-tagging from titles/descriptions.
- **Task tools (Linear, ClickUp, Asana, Jira, Notion):** import tasks assigned to user; map tracked time to tasks; post durations back (two-way where API allows — ClickUp/Linear first).
- **Slack:** report sharing + slash command `/tempo today`.
- **Zapier:** public REST triggers (new time entry, report ready) + actions (create entry/task).
- **Accounting:** CSV export formats for QuickBooks/Xero/FreshBooks first; native later.

## 8. Multi-tenancy & Permissions

- Workspace = tenant. Roles: `owner`, `admin`, `member`.
- **Privacy invariant (core product promise):** raw events are visible **only to their user**. Admins see only `approved` time entries tagged to team clients/projects. Enforce at query layer + Postgres RLS as defense in depth.
- Enterprise: SSO/SAML + SCIM via WorkOS; org policies (retention, tracking rules, feature toggles).

## 9. AuthN/AuthZ Summary

| Client | Method |
|---|---|
| Desktop/Android app | Device token (issued at login, refresh-rotated) for ingest; session JWT for GraphQL |
| Web dashboard | HttpOnly session cookie |
| Public API | Per-user API keys (hashed at rest, prefix-identifiable `tmp_live_...`) |
| MCP | OAuth + PKCE |
| Webhooks (outbound) | HMAC signatures |

## 10. Non-functional Targets

- Ingest p99 < 150ms; GraphQL p95 < 300ms.
- Events retention: raw 400 days (plan-dependent), rollups forever.
- Backups ≥ 2×/day (Rize's stated policy), PITR via WAL.
- Zero-downtime deploys; API versioned at `/api/v1`.
