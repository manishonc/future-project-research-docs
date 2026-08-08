# Reusable Prompt: Product Clone Documentation Suite

Copy everything below the line, fill in the `{{...}}` placeholders, and paste into a new Claude session.

---

I want to clone this product: **{{PRODUCT_URL}}** (e.g. https://rize.io)

Create a complete documentation suite for building a full clone — all features including {{KEY_FEATURES, e.g. API integration, time tracking, AI auto-categorization}} — saved as numbered markdown files in a folder named `{{PRODUCT_NAME}}-clone-docs/` inside my project folder.

## Step 1 — Research first (before writing any docs)

Run parallel research agents to gather VERIFIED facts (cite source URLs, label anything inferred):

1. **Features & pricing:** crawl every feature page, pricing page (all tiers, exact prices), integrations list, changelog, enterprise page. Build an exhaustive feature inventory.
2. **Actual tech stack:** what is it really built with? Check: their GitHub org and public repos, release artifacts (installer types reveal the framework), developer/API docs (endpoints, auth, pagination), job postings, founder interviews (Indie Hackers, podcasts, HN), privacy policy (reveals vendors: payments, email, analytics, APM, hosting). Document their public API and any MCP server in detail.
3. **Market & competitors:** top 5–8 competitors (pricing, platforms, automation/AI depth, ratings), market size, user complaints about the target product (reviews, Reddit, Product Hunt) = gaps to exploit, and how the target company grew (their marketing playbook).
4. **Design research:** describe the target's current UI, then research what makes 2025–26 best-in-class apps feel modern (Linear, Raycast, etc.) — concrete tokens: fonts, OKLCH colors, spacing, component libraries.
5. **Platform implementation research:** the actual OS/platform APIs needed to build the core functionality on each target platform ({{PLATFORMS, e.g. macOS, Windows, Android, web}}), including permissions, store policies, and open-source reference implementations. Plus database schema patterns for the core data at scale.

## Step 2 — Ask me (via question tool) only if genuinely ambiguous

Defaults I want unless I say otherwise: markdown docs; use whatever stack the original product uses or the industry standard; spec the FULL product (not an MVP — don't cut features); include everything I might be missing.

## Step 3 — Write the doc suite

| # | Doc | Must contain |
|---|-----|--------------|
| 00 | README | Index, verified facts about the original, our differentiators (from complaint/gap research) |
| 01 | Feature research | Complete feature inventory with priorities, pricing tables, integrations, competitor matrix, gaps we exploit |
| 02 | Backend architecture & API | Stack choice with rationale, service topology diagram, hot-path/ingest design, full API schema sketch (match the original's API style), webhooks, MCP server, auth matrix, multi-tenancy |
| 03 | Database schema (Postgres) | Full DDL: identity, core domain tables, partitioning strategy, rollups, billing, RLS/privacy, retention, volume estimates |
| 04 | AI spec | The original's verified AI approach, pipeline design, prompt sketches, model tiers + cost/user/month budget, provider abstraction (cloud/BYO-keys/local), privacy rules, evals |
| 05 | Design doc | Design thesis vs the original, full token spec (typography, OKLCH colors, radius/spacing/elevation), IA, every key screen described, component stack, accessibility |
| 06 | Client app specs | Per-platform: exact OS APIs, permissions, store policies/signing requirements, shared architecture, offline strategy, QA matrix |
| 07 | Marketing & GTM | Positioning + wedge messages, pricing that undercuts intelligently, launch sequence copied from how the original grew, SEO/content moat, channels, KPIs, competitive-response plan |
| 08 | Security, privacy & compliance | Privacy model, encryption/controls table, GDPR/CCPA/SOC2 path, AI privacy, threat model |
| 09 | Infra & DevOps | Hosting, CI/CD, release/auto-update pipelines per platform, observability, monthly cost model |
| 10 | Roadmap | Phased build plan with exit criteria, team plan, top risks with mitigations, "done" checklist |

## Quality bar

- Facts verified with sources; inferences labeled. No speculation presented as fact.
- Dense and specific: real API names, real prices, real DDL, real token values — no filler.
- Differentiators must come from researched user complaints/market gaps, not guesses.
- Cross-check consistency between docs before presenting (pricing, stack, features must match everywhere).
- Legal hygiene: independent brand, no copied assets/copy from the original.
