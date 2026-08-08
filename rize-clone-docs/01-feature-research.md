# 01 — Feature Research: Complete Rize.io Inventory

Research date: July 2026. Sources: rize.io feature pages, pricing, integrations, enterprise pages, docs.rize.io, changelog, third-party reviews. This is the parity checklist for the clone.

---

## 1. Core: Automatic Time Tracking

| Feature | Description | Priority |
|---|---|---|
| Intelligent activity tracking | Tracks foreground app, website, document automatically; no timers | P0 |
| Live time entries | Entries created in real time as you work, not batch-processed | P0 |
| Time entry review panel | Side panel: see contributing apps/sites/calendar events per entry, approve/edit/reassign, AI tag suggestions with confidence scores | P0 |
| AI-powered tagging | Auto-tags entries to clients/projects/tasks using keywords, past entries, calendar, linked tasks — with plain-English explanations | P0 |
| Automatic meeting sessions | Google/Outlook calendar sync; meetings logged even when video-call window isn't focused; keyword-tags meetings from event titles | P0 |
| Second-level precision | Captures sessions as short as a few seconds; sub-5-min tasks and context switches | P0 |
| Idle detection | Detects AFK; excludes idle time from entries | P0 |
| Pause tracking / Do Not Track | User pauses tracking; entries stay pending and private until approved | P0 |
| Browser URL tracking | Chrome, Safari, Brave, Edge, Arc + extension for others; unsupported browsers tracked without URL categorization | P0 |
| Performance | <1% CPU, negligible battery, Apple Silicon native | P0 |

## 2. Productivity & Focus

| Feature | Description | Priority |
|---|---|---|
| Session timer | Manual focus/meeting/break sessions | P1 |
| Planned sessions | Schedule deep-work blocks in advance | P1 |
| Focus metrics | Auto-grouped focus sessions; focus time totals | P0 |
| Focus quality score | Composite score from 20+ work attributes (algorithmic, not LLM: 75% threshold in 15-min windows) | P1 |
| Deep work detection | Sustained single-context activity, no app-switching/idle gaps | P1 |
| Distraction blocker | Configurable app/site blocklists during focus; popup or notification mode; triggered by rapid app-switching | P1 |
| AI break suggestions | Proactive break timing to prevent burnout | P1 |
| Focus music | Built-in focus music library | P2 |
| Daily work pattern analysis | Day broken into blocks: focus peaks, breaks, distractions | P1 |
| Daily/weekly reports | Focus time, distraction frequency, top apps/sites, WoW trends, daily scores | P0 |

## 3. Projects, Clients & Categorization

| Feature | Description | Priority |
|---|---|---|
| Automatic project attribution | AI assigns time to projects from apps/sites/documents | P0 |
| Unlimited clients & projects | First-class Client, Project, Task entities | P0 |
| Custom categories & rules | Keyword rules matching app name, URL, window title → client/project/category; most-specific rule wins | P0 |
| Client-level breakdowns | Hours by client across team, real time; per-project budgets | P0 |
| Window-title file attribution | Project/file names from window titles (works with CAD, Adobe, IDEs) | P1 |

## 4. Billable Time & Reporting

| Feature | Description | Priority |
|---|---|---|
| Billable toggle | Per-entry billable status; per-project defaults | P0 |
| Billing rates | Per-member rates, or defaults per client/project | P0 |
| Billable reports | Filter by date/client/project/member; totals, amounts, rates, histograms | P0 |
| CSV + PDF export | Also CSV import path into FreshBooks/QuickBooks/Xero | P0 |
| Scheduled reports | Recurring PDF/CSV delivery | P1 |
| Client-ready reports | Polished exportable reports for billing transparency | P1 |
| Invoicing (Rize: "coming soon") | One-click invoice from tracked time; line items, rates, taxes, PDF/email, multi-currency — **we ship it at launch = differentiator** | P1 |

## 5. Team Features

| Feature | Description | Priority |
|---|---|---|
| Real-time team dashboard | Who's working on what, by project/client | P0 (team phase) |
| Utilization tracking | Billable vs non-billable per member; 70–80% benchmark | P0 |
| Workload balance | Capacity view; spot overload/burnout | P1 |
| Project profitability / P&L | Tracked time × cost rates vs contract value; margin, budget burn, effective hourly rate | P1 |
| Privacy-first approval flow | Members approve entries before managers see them; only team-tagged entries visible; personal browsing never shared | P0 |
| Admin controls | Enable/disable Tasks/Projects/Clients/Categories/Billable org-wide; admin keyword rules | P1 |
| Automated weekly team reports | Scheduled team summaries | P1 |
| Work hours calculation | Two methods: category-rules-based or time-entry-based | P2 |

## 6. AI Features (full list)

1. AI auto-categorization (core engine — see 04-ai-spec.md)
2. AI tagging with confidence scores + explanations
3. AI time entry generation (clusters raw activity into entries, async)
4. Smart task suggestions
5. AI session planner
6. AI productivity insights (Pro+) / advanced insights (Business+)
7. AI break suggestions
8. Focus quality score
9. ATT — AI tool tracking (time in ChatGPT/Copilot/Claude/Cursor; adoption dashboards)
10. AI efficiency dashboard (Business+; enterprise adds license optimization, dormant seat detection, tool migration signals)
11. MCP server — OAuth+PKCE, 24 tools, read-write time data (see 02-backend doc)
12. BYO API keys (Claude/OpenAI/Gemini) on top tiers
13. Enterprise: anomaly detection, capacity forecasting, benchmark reports

## 7. Integrations

**Native (7):** Linear, ClickUp (two-way task/time sync), Asana, Slack, Google Calendar, Outlook Calendar, Zapier.
**Via Zapier (19):** QuickBooks, Xero, FreshBooks, Trello, Notion, HubSpot, Salesforce, GitHub, GitLab, Figma, Jira, Monday.com, Google Sheets, Airtable, Smartsheet, MS Teams, Wrike, Teamwork, Todoist.
**Coming-soon native (Rize):** Notion, Jira, Monday.com.
**Developer surface:** GraphQL API + API keys (Pro+), webhooks (sessions/tasks/time entries), MCP server (Team/Enterprise; read-only personal on Pro), Zapier.

Clone launch set: Google/Outlook Calendar, Linear, ClickUp, Asana, Jira, Notion, Slack, Zapier, QuickBooks export, webhooks + GraphQL API + MCP.

## 8. Rize Pricing (July 2026)

| Plan | Monthly | Annual | Notes |
|---|---|---|---|
| Basic | $12.99 | $9.99/mo | Tracking, AI categorization, focus, reports, 1 workspace |
| Pro | $28.99 | ~$23/mo | + AI insights, scheduled reports, API/webhooks, Zapier, client reports |
| Business | $49.99 | ~$29.99/mo | + AI efficiency dashboard, advanced AI insights, MCP, priority support |
| Custom | contact | — | + BYO API keys, custom integrations, onboarding |
| Team Startup | $20/seat | — | 2-seat min |
| Team Growth | $29.99/seat | — | + advanced AI models, MCP, custom integrations |
| Enterprise | from $3,500/mo | annual contract | 100+ seats, SSO/SAML, SCIM, on-prem (Managed tier from $5,000/mo) |

7-day free trial, no credit card, **no free tier**. Referral: 1 free month each side. Affiliates: 40% recurring.

## 9. Platforms

- macOS (menu bar app; Accessibility permission) and Windows 10/11 (system tray). Full feature parity.
- Linux: .deb/.rpm builds recently shipping; Chrome extension fallback earlier.
- **No mobile, no web tracking dashboard** (management site at app.rize.io only). "Desktop-only on purpose."

## 10. Weaknesses & Gaps We Exploit

From reviews (Product Hunt, review blogs, Reddit):

1. **No mobile app** — most-cited weakness → we ship Android (usage-stats based).
2. **No web app** for viewing data → we ship web dashboard.
3. **Price** — premium, subscription-only, no free tier → we offer a free tier + optional lifetime deal at launch.
4. **No offline tracking** → offline-first client with sync.
5. **Linux late** → ship Linux earlier (same Electron app).
6. **Cloud-only privacy** — data in their AWS; contrast with Timing/ActivityWatch local-first → we offer local-only mode + BYO AI keys.
7. **Slow category updates, coarse controls, overwhelming settings** → progressive disclosure + instant rule application.
8. **No G2/Capterra presence** — hurts procurement → seed review profiles early.
9. **Invoicing missing** (still "coming soon") → ship invoicing in v1.x.

## 11. Competitive Snapshot

| Product | Entry price | Fully automatic | AI depth | Mobile | Web | Notes |
|---|---|---|---|---|---|---|
| Rize | $9.99/mo, no free | Yes | Deepest (MCP, ATT) | No | No | The target |
| Toggl Track | Free; $9/seat | Semi | Minimal | Yes (manual) | Yes | Timer-first |
| RescueTime | $6.50/mo | Yes | Rule-based | Android | Dashboard | Aging product |
| Clockify | Free; $3.99/seat | Semi | Minimal | Yes (manual) | Yes | Budget king |
| Timely | $9/seat | Yes (Memory) | Strong (AutoSheet) | Deprioritized | Yes | Closest AI rival |
| Timing | $8/mo | Yes (local) | AI summaries | No | No | Mac-only, local-first |
| ActivityWatch | Free OSS | Yes | None | Beta | Local UI | ~20k stars = demand proof for local/free |
| Harvest | Free 1 seat; $11 | No | None | Yes (manual) | Yes | Invoicing king; post-acquisition churn |
| TimeCamp | Free; $3.99 | Yes (keyword) | Light | Yes | Yes | Leans surveillance |

Market: ~$6–8B (2025), mid-to-high-teens CAGR forecasts through 2033.

**Unclaimed position:** Rize-quality automatic + AI tracking, cross-platform including Android + web, offline/local-first option, free tier. That's our lane.
