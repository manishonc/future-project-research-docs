# 04 — AI Categorization & Insights Spec

How Rize verifiably does it (from docs.rize.io): **rules first, LLM fallback**. Metadata only — app name, window title, URL, timestamps. No screenshots, no keystrokes. Their LLM layer is "GPT-5-powered"; focus scoring is algorithmic, not LLM. We replicate this hybrid and add BYO-keys + local-mode options.

---

## 1. Categorization Pipeline (Rize-parity)

```
event (app, title, url, time)
   │
   ▼
1. TRACKING RULES (deterministic, instant, free)
   most-specific pattern wins: "docs.google.com" beats "google.com"
   sources: user rules, admin rules, AI-learned rules, onboarding rules
   │  no match
   ▼
2. "Miscellaneous" bucket (provisional)
   │  after 2 minutes still unmatched
   ▼
3. LLM CATEGORIZATION (async worker)
   input: {app, title, url_host} + user's categories/clients/projects + recent history
   output: {category, confidence, explanation} → applied + optionally persisted as learned rule
   │  AI disabled by user
   ▼
4. "Uncategorized" after 10 min (Rize behavior)
```

Key implementation points:

- **Onboarding bootstrap:** at signup, ask job title → single LLM call generates starter categories + tracking rules (Rize does exactly this).
- **Rule learning:** when the LLM classifies with confidence ≥ 0.9 and the user doesn't correct it within N days, persist as an `ai_learned` tracking rule → future events hit step 1 and cost nothing. Target: >90% of events resolved by rules after week 2.
- **Batching:** classify uncategorized events in per-user batches (e.g., every 2 min, up to 50 events/call). Dedupe by (app, title-hash, host) so 40 events on the same doc = 1 classification.
- **User corrections are ground truth:** correction immediately creates/updates a rule; retroactive re-categorization job fixes history (a known Rize weakness — slow category updates — that we make instant).

## 2. AI Time-Entry Generation

Clusters raw events into human-shaped entries (Rize: async `generate_time_entries`, statuses `generating|pending|failed`, confidence + explanation per entry, custom instructions, user-tunable confidence threshold).

Algorithm:
1. **Segmentation (deterministic pre-pass):** split day at AFK gaps > 5 min, calendar-meeting boundaries, and category shifts sustained > 3 min. Merge micro-switches (< 30s) into surrounding block.
2. **LLM labeling pass:** for each segment, prompt with evidence (top apps/titles/hosts by duration, calendar overlap, matching tasks from integrations) → returns `{description, client, project, task, billable, confidence, explanation}`.
3. Entries below the user's confidence threshold → `pending` for review panel; above → auto-suggest; user approves in bulk.
4. `regenerate_time_entry` with user instructions (max 3 regens — Rize's limit; keeps cost bounded).

### Prompt sketch (labeling pass)

```
System: You generate timesheet entries. Respond in JSON only.
User context: clients=[...], projects=[...], open tasks=[...], 
  past 30d examples of (evidence→entry) pairs (few-shot from user history),
  custom instructions: "{user_instructions}"
Segment evidence:
  window: 09:12–10:48 (96 min)
  apps: Figma 61m ("Homepage v3 – Acme"), Chrome 22m (hosts: acme.slack.com, notion.so),
        Zoom 13m (calendar: "Acme design review", attendees...)
Return: {description, client_id|null, project_id|null, task_id|null,
         billable: bool, confidence: 0-1, explanation: "<1 sentence, plain English>"}
```

## 3. Model Strategy & Cost

| Job | Model tier | Est. cost |
|---|---|---|
| Event categorization (step 3) | Small/fast (GPT-5 mini-class / Claude Haiku-class) | ~$0.02–0.10/user/mo after rule-learning kicks in |
| Entry generation + descriptions | Mid (GPT-5-class / Sonnet-class) | ~$0.30–0.80/user/mo |
| Weekly insights / coach | Mid, 1 call/week | ~$0.05/user/mo |
| Embeddings (similar-entry retrieval) | text-embedding-small-class, pgvector | negligible |

Budget ceiling: **< $1/user/mo AI COGS** at Basic-tier price $9.99 → healthy margin. Controls: rule-first architecture, dedupe, batch, cache by (app,title-hash,host), per-user daily token budget, degrade to rules-only when exceeded.

**Provider abstraction:** single `LLMClient` interface; providers OpenAI + Anthropic + Gemini. Tiers:
- Default: our keys (pooled).
- **BYO API keys** (Rize Custom/Enterprise parity) — user supplies Claude/OpenAI/Gemini key.
- **Local mode (differentiator):** Ollama endpoint (e.g., Qwen/Llama-class 8B) for categorization only; ship rules-heavy defaults so quality stays acceptable; label as privacy mode.

## 4. Productivity Insights & "Coach"

- **Daily/weekly report generation (algorithmic):** work/focus/meeting/break/distraction totals, top apps & sites, context-switch counts, WoW deltas — pure SQL over rollups.
- **Focus Quality Score (algorithmic, Rize-style):** inputs — session length distribution, context switches/hr, distraction ratio, idle fragmentation, meeting overlap, time-of-day consistency (20+ attributes). Deterministic 0–100; explainable component breakdown in UI.
- **LLM insight layer (Pro+):** weekly narrative — 1 call over the aggregated week JSON: "what changed, one habit to try, one anomaly." Never sees raw titles unless user opts in; works from aggregates.
- **AI break suggestions:** heuristic triggers (90+ min continuous focus, post-meeting cluster, late-evening work) + optional LLM phrasing.
- **AI session planner:** suggests tomorrow's focus blocks from calendar gaps + historical peak-focus hours.
- **ATT (AI tool tracking):** maintain a registry of AI tools (ChatGPT, Claude, Copilot, Cursor, Gemini, Perplexity + IDE plugins by title patterns); dashboard: AI time share, tool mix, adoption trend. Enterprise: per-team adoption, dormant license detection (seat with 0 AI-tool minutes in 30d), migration signals (tool A ↓ while tool B ↑).

## 5. MCP Server AI Tools

Expose the same jobs via MCP (parity with Rize's 24 tools): `generate_time_entries`, `regenerate_time_entry`, `approve/reject_time_entries`, `approve_tag_suggestion`, plus read tools (`get_my_time_allocation`, `list_my_apps_used`). Rate limits: 15/min generation, 100/min overall.

## 6. Privacy Rules for AI

- Send to LLM: app names, window titles, URL hosts, durations, calendar titles. Never: full URLs with query strings, email/message bodies, keystrokes, screenshots (never captured).
- Strip obvious PII patterns from titles before prompting (emails, phone numbers) — regex pass.
- Per-user toggle: "AI categorization" off → rules-only (Rize parity: uncategorized after 10 min).
- No training on customer data by third parties (contractual, API no-train flags); aggregated de-identified stats only for our own model tuning, opt-out available.
- Enterprise/local mode: BYO keys or on-prem Ollama → data never touches our AI vendors.

## 7. Evaluation

- Golden set: 2k hand-labeled (evidence → entry) pairs from beta users (consented).
- Metrics: categorization accuracy vs user corrections (target: <5% correction rate by week 4), entry-boundary F1, description quality (LLM-judge), cost/user/day.
- Regression-test prompts on every model/prompt change; shadow-mode new models before switching.
