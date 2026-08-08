# Project Tempo — Rize.io Clone: Documentation Suite

> Working codename: **Tempo** (rename later — see naming options in 07-marketing-gtm.md).
> Goal: full-parity clone of Rize.io (automatic time tracking + AI categorization + team visibility) with four deliberate improvements: **Android app, web dashboard, modern Linear-grade design, and offline-first sync**.

## Docs in this suite

| # | Doc | Contents |
|---|-----|----------|
| 01 | [Feature Research](01-feature-research.md) | Complete Rize feature inventory, pricing, integrations, gaps we exploit |
| 02 | [Backend Architecture & API](02-backend-architecture-api.md) | Services, GraphQL API design, webhooks, MCP server, sync protocol |
| 03 | [Postgres Schema](03-postgres-schema.md) | Full DDL: users, events, entries, projects, billing, rollups, partitioning |
| 04 | [AI Categorization & Insights Spec](04-ai-spec.md) | Rules-first + LLM pipeline (what Rize actually does), prompts, cost model |
| 05 | [Design Doc](05-design-doc.md) | Modern design system: tokens, typography, colors, key screens, components |
| 06 | [Client App Specs](06-client-apps-spec.md) | macOS, Windows, Android: tech stack, OS APIs, permissions, tracking engine |
| 07 | [Marketing & GTM](07-marketing-gtm.md) | Positioning, pricing, launch plan, SEO/content playbook, channels |
| 08 | [Security, Privacy & Compliance](08-security-privacy.md) | Privacy model, encryption, GDPR/CCPA, SOC2 path |
| 09 | [Infrastructure & DevOps](09-infra-devops.md) | Hosting, CI/CD, releases/auto-update, code signing, monitoring |
| 10 | [Roadmap & Build Plan](10-roadmap.md) | Phased build to full product, team, timeline, risks |

## Key verified facts about Rize (what we're cloning)

- **Desktop:** Electron + React (electron-forge, webpack, styled-components) with a C++ native module for window capture (`rize-io/get-windows`, fork of `sindresorhus/get-windows`). macOS + Windows; Linux .deb/.rpm builds started shipping mid-2026.
- **Backend:** GraphQL API at `api.rize.io/api/v1/graphql`, Bearer API keys, Relay pagination (strong signals of Rails + graphql-ruby; Postgres inferred). Webhooks for sessions/tasks/time entries.
- **AI:** metadata only (app name, window title, URL) → tracking rules first, then **GPT-5-powered LLM fallback** after 2 min uncategorized; AI time-entry generation with confidence scores + explanations; MCP server (OAuth + PKCE, 24 tools).
- **Vendors:** Stripe, AWS (us-west-1), Postmark, Mailchimp, New Relic, Rollbar, Amplitude.
- **Pricing:** Individual $12.99–49.99/mo; Teams $20–29.99/seat; Enterprise from $3,500/mo. 7-day trial, no free tier.
- **Company:** bootstrapped 2-person start (ex-Twitter founders), #1 Product Hunt May 2021, profitable 2022, repositioned 2025-26 toward agencies/billable teams.

## Our four differentiators (from market-gap research)

1. **Android + web dashboard** — #1 complaint about Rize is no mobile/web.
2. **Offline-first with sync** — Rize degrades offline.
3. **Privacy options** — local-only mode / BYO-key AI; contrast with Rize's cloud-only storage.
4. **Design a generation newer** — Linear-grade dark-first UI vs Rize's conventional business-app chrome.
