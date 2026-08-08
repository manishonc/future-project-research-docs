# 03 — Database Schema (Postgres 16)

Purpose: full DDL for Sotto's control-plane database — identity, dictation metadata, usage metering, personalization, billing, RLS multi-tenancy, retention, and volume math. Runs on **Supabase Postgres 16** day 1 with a clean RDS migration path (CANON §3.4). API surface consuming these tables is in `02-backend-architecture-and-api.md`; infra sizing in `09-infra-devops.md`.

Governing privacy invariant (CANON §3.2 #2): **transcript text is never stored server-side by default.** The only server-side transcript bytes are opt-in, client-side-encrypted `sync_blobs` (§6). Everything else is metadata: counts, durations, timestamps.

## 1. Extensions, schemas, conventions

```sql
-- Supabase: pgcrypto/vector/pg_cron pre-packaged; pg_partman available on RDS &
-- self-host (on Supabase, fall back to the pg_cron partition-maintenance job in §9).
CREATE EXTENSION IF NOT EXISTS pgcrypto;          -- gen_random_bytes, digest
CREATE EXTENSION IF NOT EXISTS vector;            -- pgvector (HNSW) — https://github.com/pgvector/pgvector
CREATE SCHEMA IF NOT EXISTS partman;
CREATE EXTENSION IF NOT EXISTS pg_partman SCHEMA partman;  -- https://pgxn.org/dist/pg_partman/doc/pg_partman.html
CREATE EXTENSION IF NOT EXISTS pg_cron;           -- scheduled maintenance

CREATE SCHEMA IF NOT EXISTS app;      -- tenant/domain data (RLS everywhere)
CREATE SCHEMA IF NOT EXISTS billing;  -- Stripe mirror + entitlements (service-only)
-- Supabase owns schema auth (auth.users); app.users references it 1:1.
```

Conventions:
- snake_case; singular column names; `timestamptz` only (never `timestamp`); all times UTC, PT conversions done explicitly for quota weeks.
- Every mutable table: `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at` maintained by trigger `app.tg_touch()`.
- Soft caps enforced in app code; hard invariants enforced here (FKs, CHECKs, RLS).
- Public API IDs (`de_...`, `tr_...`) are prefix-encoded forms of these UUIDs, generated at the API layer — the DB stores plain `uuid`.

**PK choice — UUIDv7, app-generated (rationale):** random UUIDv4 PKs shred B-tree locality (random inserts touch every page); ULID and UUIDv7 both fix this with a time-ordered prefix. We pick **UUIDv7 over ULID** because it stays native `uuid` (16 bytes, no 26-char text columns, no custom collation), sorts by creation time, and Postgres 18 adds native `uuidv7()` so the SQL fallback below is temporary. IDs are minted in Go/Python (client of record), with a DB default for ad-hoc inserts:

```sql
CREATE OR REPLACE FUNCTION app.uuid_v7() RETURNS uuid AS $$
DECLARE
  unix_ms bigint := floor(extract(epoch FROM clock_timestamp()) * 1000);
  buf bytea := gen_random_bytes(16);
BEGIN
  buf := overlay(buf PLACING substring(int8send(unix_ms) FROM 3 FOR 6) FROM 1 FOR 6);
  buf := set_byte(buf, 6, (get_byte(buf, 6) & 15) | 112);  -- version 7
  buf := set_byte(buf, 8, (get_byte(buf, 8) & 63) | 128);  -- IETF variant
  RETURN encode(buf, 'hex')::uuid;
END $$ LANGUAGE plpgsql VOLATILE;

CREATE OR REPLACE FUNCTION app.tg_touch() RETURNS trigger AS $$
BEGIN NEW.updated_at := now(); RETURN NEW; END $$ LANGUAGE plpgsql;
```

## 2. Identity & tenancy

```sql
CREATE TABLE app.users (
  id            uuid PRIMARY KEY,                -- = auth.users.id (Supabase Auth)
  email         citext NOT NULL UNIQUE,
  display_name  text,
  locale        text NOT NULL DEFAULT 'en',
  tz            text NOT NULL DEFAULT 'America/Los_Angeles',
  referral_code text UNIQUE DEFAULT encode(gen_random_bytes(6), 'hex'),
  referred_by   uuid REFERENCES app.users(id),
  deleted_at    timestamptz,                     -- GDPR tombstone (§10)
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);
CREATE EXTENSION IF NOT EXISTS citext;

CREATE TABLE app.orgs (
  id             uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  name           text NOT NULL,
  slug           citext NOT NULL UNIQUE,
  kind           text NOT NULL DEFAULT 'team' CHECK (kind IN ('team','enterprise')),
  sso_required   boolean NOT NULL DEFAULT false,
  policies       jsonb NOT NULL DEFAULT '{}'::jsonb,
    -- {"privacy_mode":"enforced","cloud_sync":"disabled","local_only":false,
    --  "ip_allowlist":["203.0.113.0/24"], "webhook_payloads":false}
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE app.org_memberships (
  org_id            uuid NOT NULL REFERENCES app.orgs(id) ON DELETE CASCADE,
  user_id           uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  role              text NOT NULL DEFAULT 'member'
                      CHECK (role IN ('owner','admin','member','it_admin')),
    -- it_admin = free non-dictating seat (parity: Wispr Enterprise free IT-admin
    -- seats — https://wisprflow.ai/pricing)
  status            text NOT NULL DEFAULT 'active'
                      CHECK (status IN ('invited','active','suspended')),
  scim_directory_user_id text,                   -- WorkOS Directory Sync external id
  invited_by        uuid REFERENCES app.users(id),
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (org_id, user_id)
);
CREATE INDEX org_memberships_user_idx ON app.org_memberships (user_id);

CREATE TABLE app.devices (
  id           uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id      uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  platform     text NOT NULL CHECK (platform IN ('macos','windows','linux','ios','android')),
  app_version  text NOT NULL,
  os_version   text,
  device_name  text,                             -- user-editable label only
  local_models jsonb NOT NULL DEFAULT '[]',      -- ["parakeet-tdt-0.6b-v3","whisper-large-v3-turbo-q5"]
  last_seen_at timestamptz NOT NULL DEFAULT now(),
  revoked_at   timestamptz,
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX devices_user_idx ON app.devices (user_id, last_seen_at DESC);

CREATE TABLE app.api_keys (
  id          uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id     uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  org_id      uuid REFERENCES app.orgs(id) ON DELETE CASCADE,  -- NULL = personal key
  name        text NOT NULL,
  key_hash    bytea NOT NULL UNIQUE,             -- sha256(secret); secret shown once
  key_prefix  text NOT NULL,                     -- 'sk_live_3f9a' (prefix+last4 for UI)
  scopes      text[] NOT NULL DEFAULT '{dictation:transcribe,usage:read}',
  expires_at  timestamptz,
  last_used_at timestamptz,
  revoked_at  timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX api_keys_user_idx ON app.api_keys (user_id) WHERE revoked_at IS NULL;

CREATE TABLE app.sso_connections (                -- WorkOS SAML/OIDC
  id                  uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  org_id              uuid NOT NULL REFERENCES app.orgs(id) ON DELETE CASCADE,
  workos_org_id       text NOT NULL,
  workos_connection_id text NOT NULL UNIQUE,
  connection_type     text NOT NULL CHECK (connection_type IN ('saml','oidc')),
  domains             citext[] NOT NULL DEFAULT '{}',   -- domain-capture for JIT provisioning
  state               text NOT NULL DEFAULT 'active' CHECK (state IN ('active','inactive')),
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE app.scim_directories (               -- WorkOS Directory Sync state
  id                  uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  org_id              uuid NOT NULL REFERENCES app.orgs(id) ON DELETE CASCADE,
  workos_directory_id text NOT NULL UNIQUE,
  state               text NOT NULL DEFAULT 'linked'
                        CHECK (state IN ('linked','validating','deleting')),
  last_sync_at        timestamptz,
  sync_cursor         text,                      -- WorkOS event cursor (resume point)
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now()
);
```

## 3. Core domain (metadata only)

```sql
-- One row per dictation utterance. NO transcript text, NO audio, NO app/window
-- titles (the Apr 2026 Wispr teardown showed app/URL telemetry logging —
-- https://wensenwu.com/thoughts/wispr-flow-investigation — we structurally avoid it:
-- app context is an enum category, never an identifier).
CREATE TABLE app.dictation_sessions (
  id            uuid NOT NULL DEFAULT app.uuid_v7(),
  user_id       uuid NOT NULL,                   -- FK omitted: partitioned, high-churn
  device_id     uuid,
  started_at    timestamptz NOT NULL DEFAULT now(),
  origin        text NOT NULL CHECK (origin IN ('cloud','local','hybrid')),
  mode          text NOT NULL DEFAULT 'dictation'
                  CHECK (mode IN ('dictation','edit','command','api','mcp')),
  app_category  text CHECK (app_category IN
                  ('email','chat','code','docs','browser','notes','other')),
  language      text,                            -- detected, ISO 639-1
  words         int  NOT NULL DEFAULT 0,
  audio_ms      int  NOT NULL DEFAULT 0,
  asr_provider  text,                            -- 'deepgram.nova-3'|'groq.wlv3t'|'local.parakeet-v3'
  asr_ms        int, format_ms int, total_ms int,
  fallback_rung smallint NOT NULL DEFAULT 0,     -- 0=primary .. 5=client-local (02 §3.5)
  error_code    text,
  PRIMARY KEY (id, started_at)
) PARTITION BY RANGE (started_at);

CREATE TABLE app.template_dictation_sessions (LIKE app.dictation_sessions);
CREATE INDEX ON app.template_dictation_sessions (user_id, started_at DESC);

-- Append-only metering stream; the billing/quota source of truth.
-- Row target ≈ 200 B (CANON §3.7).
CREATE TABLE app.usage_events (
  id           uuid NOT NULL DEFAULT app.uuid_v7(),
  user_id      uuid NOT NULL,
  org_id       uuid,
  occurred_at  timestamptz NOT NULL DEFAULT now(),
  kind         text NOT NULL CHECK (kind IN
                 ('dictation','format_only','api_batch','mcp_tool')),
  origin       text NOT NULL CHECK (origin IN ('cloud','local')),
  words        int NOT NULL DEFAULT 0,
  audio_ms     int NOT NULL DEFAULT 0,
  llm_tokens   int NOT NULL DEFAULT 0,
  provider     text,
  api_key_id   uuid,
  PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE app.template_usage_events (LIKE app.usage_events);
CREATE INDEX ON app.template_usage_events (user_id, occurred_at DESC);
CREATE INDEX ON app.template_usage_events (org_id, occurred_at DESC) WHERE org_id IS NOT NULL;

-- pg_partman v5 registration: monthly partitions, 4 premade, 13-month retention
-- (13 months = full year-over-year comparisons + 1; drop = instant DETACH/DROP
-- instead of multi-hour DELETEs — https://www.postgresql.org/docs/current/ddl-partitioning.html)
SELECT partman.create_parent(
  p_parent_table    := 'app.usage_events',
  p_control         := 'occurred_at',
  p_interval        := '1 month',
  p_template_table  := 'app.template_usage_events',
  p_premake         := 4
);
UPDATE partman.part_config
   SET retention = '13 months', retention_keep_table = false,
       infinite_time_partitions = true
 WHERE parent_table = 'app.usage_events';

SELECT partman.create_parent(
  p_parent_table    := 'app.dictation_sessions',
  p_control         := 'started_at',
  p_interval        := '1 month',
  p_template_table  := 'app.template_dictation_sessions',
  p_premake         := 4
);
UPDATE partman.part_config
   SET retention = '3 months', retention_keep_table = false,
       infinite_time_partitions = true
 WHERE parent_table = 'app.dictation_sessions';

-- pg_cron drives partman maintenance (pre-create + retention drops)
SELECT cron.schedule('partman-maintenance', '15 3 * * *',
                     $$CALL partman.run_maintenance_proc()$$);
```

## 4. Personalization

```sql
CREATE TABLE app.dictionary_entries (
  id          uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id     uuid REFERENCES app.users(id) ON DELETE CASCADE,
  org_id      uuid REFERENCES app.orgs(id) ON DELETE CASCADE,  -- team dictionary
  term        text NOT NULL CHECK (length(term) <= 120),
  sounds_like text[] NOT NULL DEFAULT '{}',
  replacement text,                               -- NULL = spelling-only entry
  pinned      boolean NOT NULL DEFAULT false,     -- parity: Wispr starred words —
                                                  -- https://docs.wisprflow.ai/articles/4052411709-teach-flow-your-words-with-the-dictionary
  use_count   int NOT NULL DEFAULT 0,             -- usage-based ranking signal
  source      text NOT NULL DEFAULT 'manual' CHECK (source IN ('manual','auto_learned','import')),
  embedding   vector(384),                        -- gte-small class; utterance-context ranking
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now(),
  CHECK (num_nonnulls(user_id, org_id) = 1)       -- personal XOR team
);
CREATE UNIQUE INDEX dict_user_term_uniq ON app.dictionary_entries (user_id, lower(term))
  WHERE user_id IS NOT NULL;
CREATE UNIQUE INDEX dict_org_term_uniq ON app.dictionary_entries (org_id, lower(term))
  WHERE org_id IS NOT NULL;
-- HNSW: <20 ms ANN at 1M vectors, >95% recall; tune hnsw.ef_search 40–100
-- (https://supabase.com/docs/guides/database/extensions/pgvector)
CREATE INDEX dict_embedding_hnsw ON app.dictionary_entries
  USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);

CREATE TABLE app.snippets (
  id         uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id    uuid REFERENCES app.users(id) ON DELETE CASCADE,
  org_id     uuid REFERENCES app.orgs(id) ON DELETE CASCADE,
  trigger    text NOT NULL CHECK (length(trigger) <= 64),   -- spoken cue
  body       text NOT NULL CHECK (length(body) <= 8192),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CHECK (num_nonnulls(user_id, org_id) = 1)
);
CREATE UNIQUE INDEX snippets_user_trigger_uniq ON app.snippets (user_id, lower(trigger))
  WHERE user_id IS NOT NULL;

CREATE TABLE app.styles (                         -- per-app tone profiles ("Styles")
  id          uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id     uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  name        text NOT NULL,
  matchers    jsonb NOT NULL DEFAULT '[]',        -- [{"bundle_id":"com.apple.mail"},{"category":"email"}]
  tone        jsonb NOT NULL DEFAULT '{}',        -- {"formality":"formal","emoji":false,"cleanup":"medium"}
  is_default  boolean NOT NULL DEFAULT false,
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX styles_one_default ON app.styles (user_id) WHERE is_default;

CREATE TABLE app.transforms (                     -- highlight-text AI rewrites
  id          uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id     uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  name        text NOT NULL,
  prompt      text NOT NULL CHECK (length(prompt) <= 4000),
  shortcut    text,                               -- client-registered accelerator
  auto_run    boolean NOT NULL DEFAULT false,
  position    smallint NOT NULL DEFAULT 0 CHECK (position BETWEEN 0 AND 7),  -- 8 slots
  created_at  timestamptz NOT NULL DEFAULT now(),
  updated_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE app.user_settings (                  -- cross-device synced prefs (LWW)
  user_id    uuid PRIMARY KEY REFERENCES app.users(id) ON DELETE CASCADE,
  settings   jsonb NOT NULL DEFAULT '{}',         -- hotkeys, cleanup level, mic ranking…
  version    bigint NOT NULL DEFAULT 1,           -- optimistic concurrency (If-Match)
  updated_at timestamptz NOT NULL DEFAULT now()
);
```

## 5. Opt-in encrypted transcript sync

```sql
-- E2E-encrypted client blobs. Server stores ciphertext it CANNOT decrypt:
-- clients hold keys (OS keychain / recovery-phrase wrapped). Cloud sync is
-- opt-in (Wispr's was opt-out until the Jun 17 2026 Privacy Mode / Cloud Sync
-- split — https://docs.wisprflow.ai/articles/6274675613-privacy-mode-data-retention).
CREATE TABLE app.sync_blobs (
  id          uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id     uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  device_id   uuid,
  kind        text NOT NULL CHECK (kind IN ('transcript','scratchpad','history_page')),
  ciphertext  bytea NOT NULL CHECK (octet_length(ciphertext) <= 262144),  -- 256 KiB cap
  nonce       bytea NOT NULL CHECK (octet_length(nonce) = 24),            -- XChaCha20-Poly1305
  key_epoch   int  NOT NULL DEFAULT 1,            -- client key rotation marker
  cipher      text NOT NULL DEFAULT 'xchacha20poly1305',
  size_bytes  int  GENERATED ALWAYS AS (octet_length(ciphertext)) STORED,
  created_at  timestamptz NOT NULL DEFAULT now(),
  expires_at  timestamptz                          -- user retention pref: 24h/90d/NULL=keep
);
CREATE INDEX sync_blobs_user_idx ON app.sync_blobs (user_id, created_at DESC);
CREATE INDEX sync_blobs_expiry_idx ON app.sync_blobs (expires_at) WHERE expires_at IS NOT NULL;
```

## 6. Usage rollups & quota (free tier: 4,000 cloud words/wk — CANON §3.3)

```sql
CREATE TABLE app.usage_daily (
  user_id       uuid NOT NULL,
  day           date NOT NULL,                    -- PT-local day (quota timezone)
  words_cloud   bigint NOT NULL DEFAULT 0,
  words_local   bigint NOT NULL DEFAULT 0,
  audio_seconds bigint NOT NULL DEFAULT 0,
  sessions      int    NOT NULL DEFAULT 0,
  llm_tokens    bigint NOT NULL DEFAULT 0,
  updated_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, day)
);

-- Quota weeks reset Sunday 00:00 America/Los_Angeles (same reset semantics
-- users already know from Wispr — https://wisprflow.ai/pricing — but our limit
-- is 4,000 and overflow degrades to unlimited LOCAL mode, not a hard stop).
CREATE OR REPLACE FUNCTION app.week_start_pt(ts timestamptz) RETURNS date
LANGUAGE sql STABLE AS $$
  SELECT (date_trunc('week', (ts AT TIME ZONE 'America/Los_Angeles') + interval '1 day')
          - interval '1 day')::date
$$;

-- Idempotent rollup: recompute FULL PT-days touched in the window, then upsert.
-- Scheduled every 5 minutes; Redis carries the live intra-minute counter and
-- Postgres reconciles it (02 §4.4).
CREATE OR REPLACE PROCEDURE app.rollup_usage_daily(p_since timestamptz DEFAULT now() - interval '26 hours')
LANGUAGE sql AS $$
  INSERT INTO app.usage_daily (user_id, day, words_cloud, words_local,
                               audio_seconds, sessions, llm_tokens, updated_at)
  SELECT user_id,
         (occurred_at AT TIME ZONE 'America/Los_Angeles')::date AS day,
         sum(words)    FILTER (WHERE origin = 'cloud'),
         sum(words)    FILTER (WHERE origin = 'local'),
         sum(audio_ms) / 1000,
         count(*),
         sum(llm_tokens)
    FROM app.usage_events
   WHERE occurred_at >= date_trunc('day', p_since AT TIME ZONE 'America/Los_Angeles')
                        AT TIME ZONE 'America/Los_Angeles'
   GROUP BY 1, 2
  ON CONFLICT (user_id, day) DO UPDATE
     SET words_cloud   = EXCLUDED.words_cloud,
         words_local   = EXCLUDED.words_local,
         audio_seconds = EXCLUDED.audio_seconds,
         sessions      = EXCLUDED.sessions,
         llm_tokens    = EXCLUDED.llm_tokens,
         updated_at    = now();
$$;
SELECT cron.schedule('usage-rollup', '*/5 * * * *', $$CALL app.rollup_usage_daily()$$);

CREATE OR REPLACE VIEW app.v_usage_week_current AS
  SELECT user_id,
         app.week_start_pt(now())          AS week_start,
         sum(words_cloud)                  AS words_cloud,
         sum(words_local)                  AS words_local,
         sum(audio_seconds)                AS audio_seconds,
         sum(sessions)                     AS sessions
    FROM app.usage_daily
   WHERE day >= app.week_start_pt(now())
   GROUP BY user_id;

CREATE OR REPLACE FUNCTION app.check_cloud_quota(p_user uuid)
RETURNS TABLE (allowed boolean, words_used bigint, soft_limit int, resets_at timestamptz)
LANGUAGE sql STABLE AS $$
  WITH ent AS (SELECT * FROM billing.resolve_entitlements(p_user)),
       used AS (SELECT coalesce(sum(words_cloud), 0) AS w
                  FROM app.usage_daily
                 WHERE user_id = p_user AND day >= app.week_start_pt(now()))
  SELECT (ent.cloud_words_weekly IS NULL OR used.w < ent.cloud_words_weekly),
         used.w,
         ent.cloud_words_weekly,
         ((app.week_start_pt(now()) + 7)::timestamp AT TIME ZONE 'America/Los_Angeles')
    FROM ent, used;
$$;
```

## 7. Billing (Stripe mirror + entitlements)

```sql
CREATE TABLE billing.customers (
  id                 uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id            uuid REFERENCES app.users(id) ON DELETE SET NULL,
  org_id             uuid REFERENCES app.orgs(id) ON DELETE SET NULL,
  stripe_customer_id text NOT NULL UNIQUE,        -- cus_...
  created_at         timestamptz NOT NULL DEFAULT now(),
  updated_at         timestamptz NOT NULL DEFAULT now(),
  CHECK (num_nonnulls(user_id, org_id) = 1)
);

CREATE TABLE billing.products (                    -- mirror of Stripe Products
  stripe_product_id text PRIMARY KEY,              -- prod_...
  tier       text NOT NULL CHECK (tier IN ('pro','believer','team','enterprise')),
  active     boolean NOT NULL DEFAULT true,
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE billing.prices (                      -- mirror of Stripe Prices (CANON §3.3)
  stripe_price_id   text PRIMARY KEY,              -- price_...
  stripe_product_id text NOT NULL REFERENCES billing.products(stripe_product_id),
  unit_amount       int  NOT NULL,                 -- cents: 1000, 9600, 19900, 800/1000-per-seat
  currency          text NOT NULL DEFAULT 'usd',
  recurring_interval text CHECK (recurring_interval IN ('month','year')),  -- NULL = one-time (Believer)
  per_seat          boolean NOT NULL DEFAULT false,
  active            boolean NOT NULL DEFAULT true,
  updated_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE billing.subscriptions (
  id                     uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  customer_id            uuid NOT NULL REFERENCES billing.customers(id),
  stripe_subscription_id text NOT NULL UNIQUE,     -- sub_...
  stripe_price_id        text NOT NULL REFERENCES billing.prices(stripe_price_id),
  tier                   text NOT NULL CHECK (tier IN ('pro','team','enterprise')),
  status                 text NOT NULL CHECK (status IN
                           ('trialing','active','past_due','canceled','incomplete','paused')),
  seats                  int NOT NULL DEFAULT 1,
  trial_end              timestamptz,
  current_period_end     timestamptz NOT NULL,
  cancel_at_period_end   boolean NOT NULL DEFAULT false,
  created_at             timestamptz NOT NULL DEFAULT now(),
  updated_at             timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX subs_customer_idx ON billing.subscriptions (customer_id, status);

CREATE TABLE billing.lifetime_purchases (          -- Believer $199, cap 5,000 seats (CANON §3.3)
  id                       uuid PRIMARY KEY DEFAULT app.uuid_v7(),
  user_id                  uuid NOT NULL UNIQUE REFERENCES app.users(id),
  stripe_payment_intent_id text NOT NULL UNIQUE,   -- pi_...
  amount                   int NOT NULL DEFAULT 19900,
  cloud_pro_until          timestamptz NOT NULL,   -- purchase + 1 year of Pro cloud
  seat_number              int NOT NULL UNIQUE CHECK (seat_number BETWEEN 1 AND 5000),
  created_at               timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE billing.invoices (                    -- audit mirror (Stripe is source of truth)
  stripe_invoice_id text PRIMARY KEY,              -- in_...
  customer_id       uuid NOT NULL REFERENCES billing.customers(id),
  status            text NOT NULL,
  amount_due        int NOT NULL,
  amount_paid       int NOT NULL DEFAULT 0,
  hosted_invoice_url text,
  period_start      timestamptz, period_end timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE billing.stripe_events (               -- webhook idempotency + audit
  stripe_event_id text PRIMARY KEY,                -- evt_...
  type            text NOT NULL,
  payload         jsonb NOT NULL,
  received_at     timestamptz NOT NULL DEFAULT now(),
  processed_at    timestamptz,
  error           text
);

CREATE TABLE billing.entitlements (                -- tier → limits (02 §4.4 reads this)
  tier               text PRIMARY KEY,             -- free|pro|believer|believer_expired|team|enterprise
  cloud_words_weekly int,                          -- NULL = unlimited; free = 4000
  rest_rpm           int NOT NULL,
  ws_concurrent      int NOT NULL,
  api_audio_min_daily int NOT NULL,
  features           jsonb NOT NULL DEFAULT '{}'   -- {"edit_mode":true,"styles":true,"byo_keys":true,...}
);
INSERT INTO billing.entitlements VALUES
  ('free',             4000, 30, 2, 30,
   '{"edit_mode":false,"styles":false,"local_unlimited":true}'),
  ('pro',              NULL, 120, 4, 240,
   '{"edit_mode":true,"styles":true,"priority_models":true,"sync":true}'),
  ('believer',         NULL, 120, 4, 240,
   '{"edit_mode":true,"styles":true,"byo_keys":true,"sync":true}'),
  ('believer_expired', 4000, 120, 4, 240,
   '{"edit_mode":true,"styles":true,"byo_keys":true,"local_unlimited":true}'),
  ('team',             NULL, 120, 4, 240,
   '{"edit_mode":true,"styles":true,"team_dictionary":true,"admin_console":true}'),
  ('enterprise',       NULL, 120, 4, 240,
   '{"sso":true,"scim":true,"audit_log":true,"dedicated_inference":true,"policy_enforcement":true}');

-- Resolution: best tier wins across personal sub, Believer purchase, org membership.
CREATE OR REPLACE FUNCTION billing.resolve_entitlements(p_user uuid)
RETURNS billing.entitlements LANGUAGE sql STABLE AS $$
  WITH tiers AS (
    SELECT 'free'::text AS tier, 0 AS rank
    UNION ALL
    SELECT CASE WHEN lp.cloud_pro_until >= now() THEN 'believer' ELSE 'believer_expired' END,
           CASE WHEN lp.cloud_pro_until >= now() THEN 2 ELSE 1 END
      FROM billing.lifetime_purchases lp WHERE lp.user_id = p_user
    UNION ALL
    SELECT s.tier, CASE s.tier WHEN 'pro' THEN 3 WHEN 'team' THEN 4 WHEN 'enterprise' THEN 5 END
      FROM billing.subscriptions s
      JOIN billing.customers c ON c.id = s.customer_id
     WHERE s.status IN ('trialing','active')
       AND (c.user_id = p_user
            OR c.org_id IN (SELECT m.org_id FROM app.org_memberships m
                             WHERE m.user_id = p_user AND m.status = 'active'
                               AND m.role <> 'it_admin'))
  )
  SELECT e.* FROM billing.entitlements e
   JOIN tiers t ON t.tier = e.tier
   ORDER BY t.rank DESC LIMIT 1;
$$;
```

## 8. Row-Level Security

Pattern per https://www.postgresql.org/docs/current/ddl-rowsecurity.html and the AWS multi-tenant RLS guide (https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/). The control plane opens transactions as role `sotto_app` and sets the caller identity with `SET LOCAL` (auto-resets at commit — safe with PgBouncer/Supavisor transaction pooling):

```sql
-- per request, inside the transaction:
--   SET LOCAL app.current_user_id = '018f3a5e-...';

CREATE OR REPLACE FUNCTION app.current_user_id() RETURNS uuid
LANGUAGE sql STABLE AS
$$ SELECT nullif(current_setting('app.current_user_id', true), '')::uuid $$;

-- SECURITY DEFINER so membership checks don't recurse into org_memberships RLS.
CREATE OR REPLACE FUNCTION app.is_org_member(p_org uuid) RETURNS boolean
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = app AS $$
  SELECT EXISTS (SELECT 1 FROM app.org_memberships m
                  WHERE m.org_id = p_org AND m.user_id = app.current_user_id()
                    AND m.status = 'active');
$$;
CREATE OR REPLACE FUNCTION app.is_org_admin(p_org uuid) RETURNS boolean
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = app AS $$
  SELECT EXISTS (SELECT 1 FROM app.org_memberships m
                  WHERE m.org_id = p_org AND m.user_id = app.current_user_id()
                    AND m.status = 'active' AND m.role IN ('owner','admin','it_admin'));
$$;

-- Enable on ALL tenant tables (billing.* is service-role-only, no RLS needed,
-- but locked by schema grants).
ALTER TABLE app.users              ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.orgs               ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.org_memberships    ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.devices            ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.api_keys           ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.sso_connections    ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.scim_directories   ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.dictation_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.usage_events       ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.usage_daily        ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.dictionary_entries ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.snippets           ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.styles             ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.transforms         ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.user_settings      ENABLE ROW LEVEL SECURITY;
ALTER TABLE app.sync_blobs         ENABLE ROW LEVEL SECURITY;

-- Example: user-owned rows (repeat shape for snippets/styles/transforms/devices/…)
CREATE POLICY dict_owner_all ON app.dictionary_entries
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());
CREATE POLICY dict_team_read ON app.dictionary_entries FOR SELECT
  USING (org_id IS NOT NULL AND app.is_org_member(org_id));
CREATE POLICY dict_team_write ON app.dictionary_entries FOR ALL
  USING (org_id IS NOT NULL AND app.is_org_admin(org_id))
  WITH CHECK (org_id IS NOT NULL AND app.is_org_admin(org_id));

-- Example: org-admin read of member usage (team analytics), self-read always.
CREATE POLICY usage_daily_self ON app.usage_daily FOR SELECT
  USING (user_id = app.current_user_id());
CREATE POLICY usage_daily_org_admin ON app.usage_daily FOR SELECT
  USING (EXISTS (SELECT 1 FROM app.org_memberships m
                  WHERE m.user_id = app.usage_daily.user_id AND m.status = 'active'
                    AND app.is_org_admin(m.org_id)));

CREATE POLICY sync_blobs_owner ON app.sync_blobs
  USING (user_id = app.current_user_id())
  WITH CHECK (user_id = app.current_user_id());   -- NEVER org-readable, even ciphertext
```

**Service role / BYPASSRLS:** the gateway's usage-event writer and Stripe webhook worker connect as `sotto_service` (`ALTER ROLE sotto_service BYPASSRLS`) — on Supabase this is the built-in `service_role`. Rules: service role is used only by (a) the usage ingest path, (b) billing sync, (c) partman/cron jobs; it never serves a user-originated read; every service-role query must filter tenant explicitly in SQL (reviewed in PR). RLS perf: keep composite indexes leading with the tenant column — benchmarks show 0.8 ms → 120 ms without them, 1.2 ms with (https://oneuptime.com/blog/post/2026-01-25-row-level-security-postgresql/view).

## 9. Retention, TTL, GDPR

```sql
-- (a) usage_events: pg_partman retention '13 months' (§3) — automatic DROP.
-- (b) dictation_sessions: retention '3 months' (§3).
-- (c) sync_blobs TTL (user-chosen 24h/90d retention), batched to bound WAL:
CREATE OR REPLACE PROCEDURE app.expire_sync_blobs(p_batch int DEFAULT 10000)
LANGUAGE plpgsql AS $$
DECLARE deleted int;
BEGIN
  LOOP
    DELETE FROM app.sync_blobs
     WHERE id IN (SELECT id FROM app.sync_blobs
                   WHERE expires_at < now() LIMIT p_batch);
    GET DIAGNOSTICS deleted = ROW_COUNT;
    EXIT WHEN deleted < p_batch;
    COMMIT;
  END LOOP;
END $$;
SELECT cron.schedule('sync-blob-ttl', '25 * * * *', $$CALL app.expire_sync_blobs()$$);

-- (d) GDPR Art.17 erasure (sketch; invoked by support tooling after identity check;
--     Supabase auth.users deletion via Admin API happens after this commits):
CREATE OR REPLACE PROCEDURE app.gdpr_delete_user(p_user uuid)
LANGUAGE plpgsql AS $$
BEGIN
  DELETE FROM app.sync_blobs          WHERE user_id = p_user;
  DELETE FROM app.dictionary_entries  WHERE user_id = p_user;
  DELETE FROM app.snippets            WHERE user_id = p_user;
  DELETE FROM app.styles              WHERE user_id = p_user;
  DELETE FROM app.transforms          WHERE user_id = p_user;
  DELETE FROM app.user_settings       WHERE user_id = p_user;
  DELETE FROM app.devices             WHERE user_id = p_user;
  UPDATE app.api_keys SET revoked_at = now() WHERE user_id = p_user AND revoked_at IS NULL;
  -- metering rows carry no content but are identity-linked → erase them too
  DELETE FROM app.usage_daily         WHERE user_id = p_user;
  DELETE FROM app.usage_events        WHERE user_id = p_user;   -- partition-pruned per month
  DELETE FROM app.dictation_sessions  WHERE user_id = p_user;
  DELETE FROM app.org_memberships     WHERE user_id = p_user;
  UPDATE app.users
     SET email = 'deleted+' || p_user || '@erased.invalid',
         display_name = NULL, referral_code = NULL, referred_by = NULL,
         deleted_at = now()
   WHERE id = p_user;
  -- billing rows are retained (legitimate interest: tax/audit), unlinked from PII.
END $$;
```

30-day completion SLA; deletion propagates to backups by backup-expiry (35-day PITR window, documented in the privacy policy — standard practice).

## 10. Volume & size estimates (CANON §3.7 constants; arithmetic shown)

Assumption (INFERRED): DAU ≈ 40% of WAU. CANON: median active user ~35 sessions/day; usage-event row ≈ 200 B; Y1 = 30k WAU, Y2 = 120k WAU.

| Table | Y1 rows/day | Y1 size (13/3 mo ret.) | Y2 rows/day | Y2 size | Arithmetic |
|---|---|---|---|---|---|
| usage_events | 12,000 DAU × 35 = **420k** | 420k×200B = 84 MB/d → 2.5 GB/mo × 13 = **33 GB** (+~13 GB idx @40%) | 48,000 × 35 = **1.68M** | 336 MB/d → 10.1 GB/mo × 13 = **131 GB** (+52 GB idx) | row 200 B; idx ratio 40% (PK 16B×2 + user/org composite) |
| dictation_sessions | 420k | 420k×150B×90d = **5.7 GB** (+2.3 GB idx) | 1.68M | 151M rows × 150 B = **22.7 GB** (+9 GB idx) | 3-month retention |
| usage_daily | 12k upserts/d | 12k×365×120B = **0.53 GB/yr** | 48k | **2.1 GB/yr** | 1 row/user/day |
| dictionary_entries | growth ≈ 3k/d | 100k installs × 40% × 30 entries = 1.2M rows × ~1.7 KB (vector 384×4B=1.5KB) = **2.0 GB** + HNSW ≈ 1.5 GB | ≈ 12k/d | 500k × 40% × 40 = 8M rows = **13.6 GB** + HNSW ≈ 10 GB | 40% of installs use dictionary (INFERRED) |
| sync_blobs (20% opt-in, 90d default) | 84k/d | 84k × 2 KB × 90 = **15 GB steady** | 336k/d | **60 GB steady** | consider S3 offload at Y2 (TBD-DECISION D4) |
| billing.* + identity | — | < 1 GB | — | < 3 GB | small cardinality |
| **Total (heap+idx)** | | **≈ 75 GB** | | **≈ 300 GB** | fits db.r6g.xlarge / Supabase XL comfortably |

Write load: Y1 420k events/day ≈ 5 rows/s mean, ~50/s evening peak (10x factor) — trivial. Y2 peak ~200/s — still single-writer territory; gateway batches inserts (COPY every 500 ms) to keep WAL churn low.

## 11. Migrations & zero-downtime rules

**Tool: Alembic** (autogenerate off; hand-written, reviewed migrations). Rationale: the control plane owns the schema and is FastAPI/SQLAlchemy 2 (CANON §3.4) — one language, one repo, CI-testable against ephemeral Postgres; sqitch rejected (extra toolchain, no team Perl/SQL-only appetite), Go gateway deliberately owns zero schema. pg_partman/pg_cron registration lives in ordinary Alembic revisions.

Zero-downtime rules (enforced by PR checklist + `squawk` lint in CI):
1. Expand → migrate → contract. New columns nullable or cheap-default only; never rename in place (add new, dual-write, backfill, drop old ≥1 release later).
2. `SET lock_timeout = '2s'; SET statement_timeout = '5min'` at the top of every migration; retry loop in the runner.
3. Indexes: `CREATE INDEX CONCURRENTLY` (runner executes outside the transaction); never plain `CREATE INDEX` on hot tables.
4. FKs on big tables: `NOT VALID` then `VALIDATE CONSTRAINT` in a follow-up.
5. Backfills in batched jobs (10k rows/commit), never in the migration itself.
6. No `VACUUM FULL`, no table rewrites (`ALTER TYPE`, volatile `DEFAULT` on existing columns) on partitioned parents during business hours.
7. Partition DDL only via pg_partman; hand-created partitions forbidden (removes the "forgot next month's partition" failure — https://pgxn.org/dist/pg_partman/doc/pg_partman.html).
8. Supabase→RDS migration rehearsed quarterly: logical replication (pglogical/native), cutover < 5 min, documented in 09 §2.

## 12. TBD-DECISIONs

- **D1**: Embedding model/dimension for `dictionary_entries.embedding` (384-dim gte-small class assumed; 256-dim would halve HNSW footprint).
- **D2**: pg_partman availability on Supabase plan at signing — if unavailable, ship the §9-style pg_cron partition-maintenance procedure until RDS migration.
- **D3**: Believer seat-cap enforcement location (DB CHECK `seat_number ≤ 5000` as written vs Stripe-side inventory).
- **D4**: `sync_blobs` S3 offload threshold (keep bytea ≤ Y1 scale; revisit at 60 GB Y2 projection).
- **D5**: Whether `dictation_sessions` ships at all in v1 or merges into `usage_events` (kept separate for latency/fallback analytics; costs 5.7 GB Y1).
