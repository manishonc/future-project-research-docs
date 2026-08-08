# 10 — Roadmap & Build Plan (Full Product)

User directive: full product, not MVP. Phases below are build order for shipping everything — each phase ships, but scope is the complete Rize-parity + differentiators feature set from doc 01. Reference: Rize built its MVP in 3 months with 2 people; full parity is a much bigger surface — plan for a 4–6 person team over ~12 months, or longer with fewer.

---

## Phase 1 — Core Engine (months 1–3)

**Goal: desktop tracking + timeline + rules working end-to-end.**
- Monorepo, design tokens package, CI/CD skeletons
- Ingest API + Postgres schema (docs 02/03), heartbeat merge, offline queue
- macOS + Windows Electron app: tracker (get-windows fork), AFK, menu bar/tray widget, day timeline, categories + tracking rules (local + server), idle handling
- Auth (magic link + Google), Stripe (trial + Pro plan), basic settings
- Onboarding: job-title → AI-seeded rules; permissions walkthrough
- Exit criteria: dogfooding daily; <1% CPU; timeline accurate vs manual audit ≥95%

## Phase 2 — AI Layer (months 3–5)

- Categorization worker (rules → LLM fallback → learned rules), retroactive re-categorization
- AI time-entry generation + review panel + confidence/explanations + bulk approve
- Calendar sync (Google, Outlook) + meeting sessions + keyword tagging
- Daily/weekly reports, focus metrics, focus quality score, break suggestions
- Distraction blocker, session timer, planned sessions, focus music
- Web dashboard (read + review)
- Exit: <5% AI correction rate by week 4 of use; entry-gen adopted by >60% of beta

## Phase 3 — Money Features (months 5–7)

- Clients/projects/tasks full CRUD, billable rates, budgets
- Billable reports, CSV/PDF export, scheduled reports, client reports
- **Invoicing v1** (differentiator: Rize still lacks it)
- Integrations wave 1: Linear, ClickUp, Zapier, Slack, webhooks
- Public GraphQL API + API keys + docs site
- **Public launch** (Product Hunt + HN + lifetime deal) at end of phase

## Phase 4 — Android + Extension (months 6–9, overlapping)

- Browser extension (MV3): URLs for Firefox/all platforms, incognito flags
- **Android app**: UsageStats tracking, unified cross-device timeline, daily summary notification
- Linux build (X11 + extension for Wayland)
- Second launch moment: "first automatic tracker with real mobile tracking"

## Phase 5 — Teams (months 8–11)

- Workspaces, roles, invites, seat billing
- Approval flow (privacy invariant), team dashboard, utilization, workload
- Profitability/P&L, admin rules, org settings, automated team reports
- Integrations wave 2: Asana, Jira, Notion; QuickBooks/Xero export
- G2/Capterra review push; agency case studies

## Phase 6 — Platform & Enterprise (months 10–14)

- **MCP server** (OAuth+PKCE, ~24 tools — mirror rize-io/mcp-server)
- ATT / AI-tool dashboards; BYO API keys; local AI mode
- SSO/SAML + SCIM (WorkOS), retention policies, audit logs
- SOC 2 Type I; EU residency option; self-hosted/on-prem pilot
- Enterprise pricing + sales motion

## Team

| Role | When |
|---|---|
| Founder-eng (full-stack + Electron) | day 1 |
| Founder/eng #2 (backend + AI) | day 1 |
| Product designer (contract→FT) | month 1 |
| Desktop/native eng (C++/Swift/Win32) | month 2 |
| Android eng | month 5 |
| Growth/content | month 6 |

## Top Risks & Mitigations

1. **AI cost blowout** → rules-first architecture, per-user budgets, cache (doc 04).
2. **macOS permission changes** (Sequoia-style prompts) → AX-only strategy, no Screen Recording dependency; watch WWDC yearly.
3. **Play Store policy** on usage tracking → no AccessibilityService, clean UsageStats justification, policy monitoring (Jan 2026 tightening precedent).
4. **SmartScreen warnings** hurting Windows conversion → Azure Trusted Signing early, steady cadence, MS Store channel.
5. **Rize ships mobile/web first** → speed on Phase 4; privacy/local-mode moat they can't copy quickly (cloud-only architecture).
6. **Trademark/clone perception** → independent brand, original design, no copied copy/assets; "inspired by category, built differently" posture. Legal review of name + no use of Rize marks.
7. **Two-sided cold start (teams)** → individual-first adoption motion (Rize proved it), teams grow out of individual users.

## What "done" looks like (full product checklist)

Every P0/P1 row in doc 01 shipped across macOS, Windows, Linux, Android, web; free + Pro + Business + Team + Enterprise plans live; MCP + API + webhooks public; SOC 2 Type I; 3 launches executed; SEO moat seeded (10 comparison pages, 5 tools); support: docs site + Discord + email SLA.
