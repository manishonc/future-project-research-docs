# 03 — Postgres Schema

PostgreSQL 16+. Design principles: interval events (not point events), heartbeat-merged before insert, normalized high-cardinality strings, partitioned raw events, rollup tables for dashboards, RLS for team privacy.

Volume planning: ~2,000–5,000 merged events/user/day (~0.5–2 MB/user/day). At 10k users: 20–50M events/day → partitioning required. Under ~50M total rows, plain Postgres with good indexes is fine — don't over-build at launch. If not on RDS, TimescaleDB hypertables + continuous aggregates + compression are the upgrade path.

---

## 1. Identity & Tenancy

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE TABLE users (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  email          citext UNIQUE NOT NULL,
  name           text,
  job_title      text,                          -- seeds AI onboarding rules
  auth_provider  text NOT NULL DEFAULT 'email', -- email|google|saml
  timezone       text NOT NULL DEFAULT 'UTC',
  onboarded_at   timestamptz,
  created_at     timestamptz NOT NULL DEFAULT now(),
  deleted_at     timestamptz
);

CREATE TABLE workspaces (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL,
  logo_url    text,
  plan        text NOT NULL DEFAULT 'trial',    -- trial|basic|pro|business|team|enterprise
  settings    jsonb NOT NULL DEFAULT '{}',      -- feature toggles: tasks/clients/billable/profitability
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE memberships (
  workspace_id uuid NOT NULL REFERENCES workspaces,
  user_id      uuid NOT NULL REFERENCES users,
  role         text NOT NULL DEFAULT 'member',  -- owner|admin|member
  cost_rate_cents  int,                         -- for profitability
  bill_rate_cents  int,                         -- default billable rate
  invited_by   uuid REFERENCES users,
  joined_at    timestamptz,
  PRIMARY KEY (workspace_id, user_id)
);

CREATE TABLE devices (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid NOT NULL REFERENCES users,
  platform     text NOT NULL,                   -- macos|windows|linux|android|extension
  name         text,
  app_version  text,
  token_hash   text NOT NULL,                   -- device auth token (hashed)
  last_seen_at timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE api_keys (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     uuid NOT NULL REFERENCES users,
  name        text NOT NULL,
  key_prefix  text NOT NULL,                    -- "tmp_live_abc1" shown in UI
  key_hash    text NOT NULL,
  scopes      text[] NOT NULL DEFAULT '{read,write}',
  last_used_at timestamptz,
  revoked_at  timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

## 2. Dimension Tables (dedupe repeated strings)

```sql
CREATE TABLE apps (            -- "Figma", com.figma.Desktop
  id        serial PRIMARY KEY,
  name      text NOT NULL,
  bundle_id text,
  platform  text,
  UNIQUE (name, bundle_id, platform)
);

CREATE TABLE window_titles (   -- titles dominate storage otherwise
  id    bigserial PRIMARY KEY,
  hash  bytea UNIQUE NOT NULL, -- sha256(title)
  title text NOT NULL
);

CREATE TABLE url_hosts (
  id   serial PRIMARY KEY,
  host text UNIQUE NOT NULL    -- "docs.google.com"
);
```

## 3. Raw Activity Events (hot table, partitioned)

```sql
CREATE TABLE activity_events (
  user_id         uuid        NOT NULL,
  device_id       uuid        NOT NULL,
  client_event_id uuid        NOT NULL,          -- idempotency
  kind            smallint    NOT NULL,          -- 1 window, 2 browser_tab, 3 afk, 4 meeting, 5 android_app
  started_at      timestamptz NOT NULL,
  duration_ms     int         NOT NULL,
  app_id          int  REFERENCES apps,
  title_id        bigint REFERENCES window_titles,
  url_host_id     int  REFERENCES url_hosts,
  url_path        text,                          -- optional, plan-gated retention
  category_id     uuid,                          -- resolved category (mutable; re-categorization updates)
  project_id      uuid,
  meta            jsonb,
  PRIMARY KEY (user_id, started_at, device_id, client_event_id)
) PARTITION BY RANGE (started_at);
-- weekly partitions via pg_partman; detach+drop past retention window

CREATE INDEX ON activity_events (user_id, started_at DESC);
CREATE INDEX activity_events_brin ON activity_events USING brin (started_at);
```

Ingest is `INSERT ... ON CONFLICT (user_id, started_at, device_id, client_event_id) DO UPDATE SET duration_ms = GREATEST(...)` — heartbeat-extension updates in place.

## 4. Organization: Clients, Projects, Tasks, Categories, Rules

```sql
CREATE TABLE clients (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id uuid NOT NULL REFERENCES workspaces,
  name         text NOT NULL,
  color        text,
  bill_rate_cents int,                 -- default rate
  archived_at  timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE projects (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id uuid NOT NULL REFERENCES workspaces,
  client_id    uuid REFERENCES clients,
  name         text NOT NULL,
  color        text,
  billable_default boolean NOT NULL DEFAULT false,
  bill_rate_cents  int,
  budget_cents     int,                -- or budget_hours
  budget_hours     numeric,
  contract_value_cents int,            -- for P&L
  archived_at  timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE tasks (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id   uuid NOT NULL REFERENCES projects,
  name         text NOT NULL,
  external_source text,                -- linear|clickup|asana|jira|notion
  external_id  text,
  assignee_id  uuid REFERENCES users,
  completed_at timestamptz,
  UNIQUE (external_source, external_id)
);

CREATE TABLE categories (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id uuid REFERENCES workspaces,   -- NULL = personal
  user_id      uuid REFERENCES users,
  name         text NOT NULL,
  color        text,
  kind         text NOT NULL DEFAULT 'work', -- work|break|meeting|distraction|misc
  is_system    boolean NOT NULL DEFAULT false
);

CREATE TABLE tracking_rules (               -- most-specific match wins (Rize semantics)
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid REFERENCES users,
  workspace_id uuid REFERENCES workspaces,  -- admin rules
  matcher      text NOT NULL,               -- app_name|url|title_keyword
  pattern      text NOT NULL,               -- "docs.google.com" beats "google.com"
  specificity  int  GENERATED ALWAYS AS (length(pattern)) STORED,
  category_id  uuid REFERENCES categories,
  client_id    uuid REFERENCES clients,
  project_id   uuid REFERENCES projects,
  source       text NOT NULL DEFAULT 'user', -- user|ai_onboarding|ai_learned|admin
  created_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON tracking_rules (user_id, matcher);
```

## 5. Time Entries (the reviewable unit — what Rize calls entries)

```sql
CREATE TYPE entry_status AS ENUM
  ('active','pending','generating','failed','rejected','approved');

CREATE TABLE time_entries (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid NOT NULL REFERENCES users,
  workspace_id uuid REFERENCES workspaces,
  started_at   timestamptz NOT NULL,
  ended_at     timestamptz NOT NULL,
  description  text,
  status       entry_status NOT NULL DEFAULT 'pending',
  client_id    uuid REFERENCES clients,
  project_id   uuid REFERENCES projects,
  task_id      uuid REFERENCES tasks,
  category_id  uuid REFERENCES categories,
  billable     boolean NOT NULL DEFAULT false,
  bill_rate_cents int,
  source       text NOT NULL DEFAULT 'auto', -- auto|manual|calendar|timer|ai_generated
  ai_confidence numeric,                     -- 0..1
  ai_explanation text,                       -- plain-English reason (Rize parity)
  approved_at  timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON time_entries (user_id, started_at DESC);
CREATE INDEX ON time_entries (workspace_id, project_id, started_at) WHERE status = 'approved';

CREATE TABLE entry_evidence (   -- review panel: which events built this entry
  entry_id  uuid NOT NULL REFERENCES time_entries ON DELETE CASCADE,
  user_id   uuid NOT NULL,
  started_at timestamptz NOT NULL,
  device_id uuid NOT NULL,
  client_event_id uuid NOT NULL,
  PRIMARY KEY (entry_id, client_event_id)
);

CREATE TABLE tag_suggestions (  -- AI suggestions awaiting approval
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  entry_id   uuid NOT NULL REFERENCES time_entries ON DELETE CASCADE,
  kind       text NOT NULL,     -- client|project|task|category
  target_id  uuid NOT NULL,
  confidence numeric NOT NULL,
  explanation text,
  status     text NOT NULL DEFAULT 'pending'  -- pending|approved|rejected
);
```

## 6. Sessions (focus/break/meeting) & Wellness

```sql
CREATE TABLE sessions (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    uuid NOT NULL REFERENCES users,
  kind       text NOT NULL,              -- focus|break|meeting
  source     text NOT NULL DEFAULT 'auto', -- auto|manual|planned
  started_at timestamptz NOT NULL,
  ended_at   timestamptz,
  planned_duration_ms int,
  focus_score numeric,                   -- 0..100, algorithmic
  meta       jsonb
);

CREATE TABLE daily_metrics (             -- one row per user per day (report cache)
  user_id     uuid NOT NULL,
  day         date NOT NULL,
  work_ms     bigint NOT NULL DEFAULT 0,
  focus_ms    bigint NOT NULL DEFAULT 0,
  meeting_ms  bigint NOT NULL DEFAULT 0,
  break_ms    bigint NOT NULL DEFAULT 0,
  distraction_ms bigint NOT NULL DEFAULT 0,
  context_switches int,
  focus_quality_score numeric,
  PRIMARY KEY (user_id, day)
);
```

## 7. Rollups (dashboards read these, never raw events)

```sql
CREATE TABLE rollup_hourly (
  user_id     uuid NOT NULL,
  hour        timestamptz NOT NULL,     -- date_trunc('hour')
  app_id      int,
  category_id uuid,
  project_id  uuid,
  duration_ms bigint NOT NULL,
  PRIMARY KEY (user_id, hour, app_id, category_id, project_id)
) PARTITION BY RANGE (hour);

CREATE TABLE rollup_daily_project (      -- team/profitability queries
  workspace_id uuid NOT NULL,
  user_id      uuid NOT NULL,
  day          date NOT NULL,
  project_id   uuid,
  billable_ms  bigint NOT NULL DEFAULT 0,
  nonbillable_ms bigint NOT NULL DEFAULT 0,
  billable_amount_cents bigint NOT NULL DEFAULT 0,
  cost_amount_cents     bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (workspace_id, user_id, day, project_id)
);
```

Incremental rollup job advances a per-user watermark every 5 min (`ON CONFLICT ... DO UPDATE SET duration_ms = excluded.duration_ms`). Rule edits trigger retroactive re-rollup for affected range.

## 8. Billing, Invoicing, Integrations, Webhooks

```sql
CREATE TABLE subscriptions (
  workspace_id uuid PRIMARY KEY REFERENCES workspaces,
  stripe_customer_id text NOT NULL,
  stripe_subscription_id text,
  plan        text NOT NULL,
  seats       int NOT NULL DEFAULT 1,
  status      text NOT NULL,             -- trialing|active|past_due|canceled
  trial_ends_at timestamptz,
  current_period_end timestamptz
);

CREATE TABLE invoices (                  -- our invoicing feature (Rize's is "coming soon")
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id uuid NOT NULL REFERENCES workspaces,
  client_id    uuid NOT NULL REFERENCES clients,
  number       text NOT NULL,
  currency     text NOT NULL DEFAULT 'USD',
  period_start date, period_end date,
  subtotal_cents bigint, tax_cents bigint, total_cents bigint,
  status       text NOT NULL DEFAULT 'draft',  -- draft|sent|paid|void
  pdf_url      text,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE invoice_lines (
  invoice_id uuid NOT NULL REFERENCES invoices ON DELETE CASCADE,
  position   int NOT NULL,
  project_id uuid,
  description text,
  quantity_hours numeric NOT NULL,
  rate_cents int NOT NULL,
  amount_cents bigint NOT NULL,
  PRIMARY KEY (invoice_id, position)
);

CREATE TABLE integration_connections (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      uuid REFERENCES users,
  workspace_id uuid REFERENCES workspaces,
  provider     text NOT NULL,            -- google_calendar|outlook|linear|clickup|asana|jira|notion|slack
  access_token_enc bytea NOT NULL,       -- envelope-encrypted (KMS)
  refresh_token_enc bytea,
  scopes       text[],
  sync_cursor  text,                     -- delta token / watermark
  status       text NOT NULL DEFAULT 'active',
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE webhooks (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     uuid NOT NULL REFERENCES users,
  url         text NOT NULL,
  secret_enc  bytea NOT NULL,
  events      text[] NOT NULL,           -- time_entry.created, session.updated, ...
  disabled_at timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE webhook_deliveries (
  id         bigserial PRIMARY KEY,
  webhook_id uuid NOT NULL REFERENCES webhooks,
  event_type text NOT NULL,
  payload    jsonb NOT NULL,
  status_code int,
  attempts   int NOT NULL DEFAULT 0,
  delivered_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

## 9. AI Job Tables

```sql
CREATE TABLE ai_jobs (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    uuid NOT NULL,
  kind       text NOT NULL,              -- categorize|generate_entries|regenerate|insight|coach
  status     text NOT NULL DEFAULT 'queued', -- queued|running|done|failed
  input      jsonb,
  output     jsonb,
  model      text,
  tokens_in  int, tokens_out int, cost_usd numeric,
  created_at timestamptz NOT NULL DEFAULT now(),
  finished_at timestamptz
);
```

## 10. Row-Level Security (privacy invariant)

```sql
ALTER TABLE activity_events ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_events ON activity_events
  USING (user_id = current_setting('app.user_id')::uuid);
-- Admins get NO policy on activity_events: raw events are never team-visible.

ALTER TABLE time_entries ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_entries ON time_entries
  USING (user_id = current_setting('app.user_id')::uuid);
CREATE POLICY team_approved ON time_entries
  USING (
    status = 'approved'
    AND workspace_id IS NOT NULL
    AND EXISTS (SELECT 1 FROM memberships m
                WHERE m.workspace_id = time_entries.workspace_id
                  AND m.user_id = current_setting('app.user_id')::uuid
                  AND m.role IN ('owner','admin'))
  );
```

## 11. Retention & Maintenance

- `activity_events`: weekly partitions; drop after 90 days (Basic) / 400 days (Pro+) / configurable (Enterprise).
- `window_titles`: garbage-collect orphans monthly.
- `webhook_deliveries`: 30 days.
- Rollups + `daily_metrics` + `time_entries`: kept forever (they're small).
- Autovacuum tuned on hot tables; `pg_partman` for partition lifecycle; PITR backups.
