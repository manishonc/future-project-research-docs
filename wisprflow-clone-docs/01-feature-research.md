# 01 — Feature Research

Purpose: the complete Wispr Flow feature inventory (verified July 5, 2026) with a parity decision per feature, Wispr's exact pricing/gating, Sotto's beyond-parity features, per-app integration targets, the competitor matrix, the ranked complaint list we exploit, and the free-tier comparison that anchors CANON §3.3.

## §0 Legend, naming, and doc map

- **Parity codes:** **P0** = ships at macOS GA and Windows GA (+6 weeks, CANON §3.6). **P1** = fast-follow, ≤2 quarters post-GA (includes the iOS wave). **P2** = later roadmap (Android/Linux/Enterprise waves). **SKIP** = deliberate non-goal, reason given.
- **Sotto surface names (CANON §1):** recording HUD = **"Pill"** (their "Flow Bar"), desktop hub app = **"Sotto Studio"** (their "Flow Hub"), voice editing = **"Edit Mode"** (their "Command Mode"), whisper feature = **"Quiet Mode"**, iOS mic-window = **"Live Sessions"** (their "Flow Sessions"). "Sotto" is a working title; trademark/domain search required before launch (CANON §1).
- **Doc-suite map for cross-references.** Confirmed: `03-database-schema.md` (named in CANON §4), `05-design-doc.md` and `06-client-app-specs.md` (published siblings — client capture/insertion/platform APIs live in `06`), `07-marketing-gtm.md`, `00` README + `10-roadmap.md`. INFERRED numbering pending `00`: `02-architecture.md` + `04-transcription-pipeline.md` (CANON §3.5 places latency budgets "in 02/04"), `08-security-privacy.md`, `09-api-developer-platform.md`.
- Source discrepancy resolved here once: Sacra described a 6-minute desktop session cap (https://sacra.com/c/wispr/); Wispr's own changelog raised the cap to **20 minutes on Mar 31, 2026** (https://wisprflow.ai/whats-new). We treat 20 min as current everywhere.

## §1 Wispr Flow feature inventory (July 2026) + Sotto parity decisions

### §1.1 Capture & activation

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| C1 | Dictate everywhere | Works in any text field of any app (Notion, Gmail, Docs, WhatsApp, Cursor…) on Mac/Win/iOS/Android | https://wisprflow.ai/features | **P0.** Core promise. Insertion design in `06-client-app-specs.md` |
| C2 | Push-to-talk (hold) | Hold hotkey; defaults Fn (Mac; Ctrl+Opt if no Apple Fn), Ctrl+Win (Windows) | https://docs.wisprflow.ai/articles/2612050838-supported-unsupported-keyboard-hotkey-shortcuts | **P0.** Same defaults; Fn/Globe via Swift native addon (CANON §3.4) |
| C3 | Hands-free toggle | Double-tap PTT key or Fn+Space / Ctrl+Win+Space; stop via shortcut or bar icon | https://docs.wisprflow.ai/articles/6391241694-use-flow-hands-free | **P0.** Toggle + stop affordance on the Pill |
| C4 | Custom shortcuts | Up to 4 bindings/action, ≤3 keys, modifier required; Caps Lock banned; long reserved-key lists per OS; rebindable Cancel (Esc) and Enter | hotkeys article (C2 source) | **P0** for 2 bindings/action + rebindable Esc/Enter; 4-binding parity **P1**. Mirror their constraint set (§1.8) |
| C5 | Mouse Flow | Middle click / Mouse 4–10 as PTT or toggle; mouse-button "Enter"; Magic Mouse/trackpads unsupported | https://docs.wisprflow.ai/articles/7890049085-set-up-mouse-flow-for-faster-dictation-workflows | **P1.** Niche but cheap; reuse binding engine |
| C6 | Session limits | Desktop 20 min/dictation (warn at 19; was 5 min pre-Mar-2026); Android 5 min auto-save; iOS ~5 min outside keyboard | https://wisprflow.ai/whats-new (Mar 31, 2026) | **P0** match 20 min cloud path. Local path cap: TBD-DECISION 1 (propose 60 min — no per-minute COGS) |
| C7 | Whisper-volume dictation | Recognizes whispered speech, no special toggle; discreet-use mic guide | https://wisprflow.ai/features; https://docs.wisprflow.ai/articles/9192039587-using-wispr-flow-discreetly-microphone-guide | **P0** as **Quiet Mode** — see §3 (we add an explicit low-volume acoustic profile, not just tolerance) |
| C8 | 100+ languages | Auto-detect option; 1-click language picker in Flow Bar; Hinglish model (Feb 2026). "104" not on current site | https://docs.wisprflow.ai/articles/3191899797-use-flow-with-multiple-languages; https://techcrunch.com/2026/02/23/wispr-flow-launches-an-android-app-for-ai-powered-dictation/ | **P0** cloud (Deepgram Nova-3) + local multilingual via whisper.cpp large-v3-turbo; English-first local fast path via Parakeet (CANON §3.4). Hinglish/code-switch: **P1** |
| C9 | Web demo | Try-in-browser before download | https://wisprflow.ai/demo | **P1.** GTM asset — see `07-marketing-gtm.md` §4 |
| C10 | Offline behavior | **None** — cloud-only; on connection loss audio preserved, retryable from History | https://wisprflow.ai/data-controls; https://docs.wisprflow.ai/articles/3834764683-why-vpns-or-security-tools-can-block-wispr-flow | **P0 and then some:** full local mode is differentiator D1 (§3). We also keep their preserve-and-retry pattern for cloud mode |
| C11 | Microphone management | Rank mics once → auto-select; mid-dictation fallback on unplug; clamshell auto-switch to external mic; specific mic-error notices | https://docs.wisprflow.ai/articles/8884408990-connect-and-set-up-external-audio-devices; whats-new Jun 24, 2026 | **P0** default-device + unplug fallback; ranking UI + clamshell logic **P1** |
| C12 | Recording HUD ("Flow Bar") | On-screen bar: status, stop, 1-click language picker | whats-new Mar 31, 2026 | **P0** as the **Pill** (NSPanel-class always-on-top window, CANON §3.4; visual spec `05-design-doc.md`) |
| C13 | Browser sign-in | Auth via browser for SSO/firewalled setups | whats-new Mar 31, 2026 | **P0.** Supabase auth is browser-first anyway (CANON §3.4) |
| C14 | VPN/proxy fragility | Security tools can block their cloud → "Connection lost" | https://docs.wisprflow.ai/articles/3834764683 | **P0** structural fix: local fallback (D4) + documented proxy support |
| C15 | Paste-last / copy-last | Re-insert or copy most recent transcript (Cmd+Ctrl+V / Shift+Alt+Z; Cmd+Ctrl+C / Shift+Alt+X) | hotkeys article | **P0.** Cheap insurance against failed inserts; pairs with the G5 retry story |
| C16 | Esc captured during dictation | Escape cancels while recording; captured by the app only during active dictation | hotkeys article | **P0.** Must release Esc when idle (vim users, games); scoped handling per S10 counter-design |

### §1.2 AI editing & formatting

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| A1 | Filler removal | Strips "um/uh", dead pauses | https://wisprflow.ai/features | **P0.** Local rule engine handles most of this offline (CANON §3.4) |
| A2 | Backtrack self-correction | "Meet at 2… actually 3" → corrected text | features page; whats-new Jun 24, 2026 | **P0.** Core zero-edit quality driver — the thing users love most (§6.1) |
| A3 | Auto punctuation | Inferred from pauses/tone; spoken marks ("comma") honored | features page | **P0** |
| A4 | Spoken lists | "1. apples 2. bananas" → formatted list | features page | **P0** |
| A5 | Auto Cleanup (4 levels) | None/Light/Medium/High rewrite intensity; per-transcript "Undo AI edit" | https://docs.wisprflow.ai/articles/4136931124-how-to-use-auto-cleanup-beta | **P0.** Same 4 levels; local tier = rules + small local LLM, labeled lower-quality per CANON §3.4; Undo per transcript P0 |
| A6 | Transforms (beta) | Select text + hotkey → AI rewrite anywhere; built-ins Polish (`Opt+1`) / Prompt Engineer (`Opt+2`); ≤8 custom; optional auto-run; View Diff (`Opt+O`) | https://docs.wisprflow.ai/articles/8068950331-how-to-use-transforms-beta | **P1.** Ships with scriptable profiles (D6) so customs are files, not just UI — `09-api-developer-platform.md` |
| A7 | Command Mode (paid-only) | Hold Fn+Ctrl / Ctrl+Win+Alt, speak: rewrite/translate/expand selection (<1,000 words), generate/ask inline, change settings by voice, recall past dictations, read calendar/reminders | https://docs.wisprflow.ai/articles/4816967992-how-to-use-command-mode | **Split.** **Edit Mode** core verbs (rewrite/translate/expand/tone on selection, generate inline) = **P0**, Pro-gated per CANON §3.3. Recall + calendar read + settings-by-voice = **P2** |
| A8 | "Press enter" command | Say it at end of dictation to submit; words stripped; opt-in with first-use confirmation | Command Mode + hands-free articles | **P1.** Opt-in, per-app allowlist |
| A9 | Context awareness | Uses active app name + surrounding text-box content for tone/caps/continuation; toggleable | https://docs.wisprflow.ai/articles/4678293671-feature-context-awareness | **P0** with a twist: context is redacted on-device before any cloud call; fully local in local mode — `08-security-privacy.md` |
| A10 | Styles (tone per app) | Formal in email/docs, casual in messengers (Instagram/Discord/Signal personal; LinkedIn work); English-only, desktop-only | https://docs.wisprflow.ai/articles/2368263928-how-to-setup-flow-styles | **P0**, Pro-gated (CANON §3.3). Same English-only launch constraint |
| A11 | Wispr/Flow Lens | Ask about what's on screen; Pro-trial feature, no docs article — early-stage | https://wisprflow.ai/lawyers; https://docs.wisprflow.ai/articles/2458545840-faqs-for-flow-pro-team-and-flow-enterprise-plans | **SKIP.** Screen-QA contradicts our provable-privacy wedge (D2), is unproven even at Wispr, and drags scope. Revisit trigger: TBD-DECISION 2 |
| A12 | Model-consistency migration | Jun 24, 2026: all platforms moved to one current formatting model; A/B testing + benchmarks added after complaints of inconsistency | https://wisprflow.ai/whats-new (Jun 24, 2026) | **P0 lesson, not feature:** single model channel for all users from day 1 + published model-version notes per release (feeds D4 trust and G10) |

### §1.3 Personalization & data

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| P1 | Dictionary | Auto-learns corrected spellings (watches post-paste edits); manual add; star/pin priority; usage ranking; cross-device sync | https://docs.wisprflow.ai/articles/4052411709-teach-flow-your-words-with-the-dictionary | **P0** incl. auto-learn; store is local-first SQLite, sync only with opt-in Cloud Sync (D2). No documented Wispr size cap — ours: 5,000 entries soft cap, INFERRED sane default (TBD-DECISION 6) |
| P2 | Snippets | Spoken cue → full formatted text (links, intros, FAQs) | https://docs.wisprflow.ai/articles/5784437944-create-and-use-snippets | **P0.** Free tier includes dictionary/snippets (CANON §3.3) |
| P3 | Scratchpad (beta) | Floating notepad; tabs, version history, images; Desktop↔iPhone sync via Cloud Sync; replaced Flow Notes | https://docs.wisprflow.ai/articles/9618237082-using-the-scratchpad-to-save-and-edit-notes | **P2.** Adjacent product; dictation quality first. Ship a minimal "park this dictation" tray at P1 instead (INFERRED need from their recover/retry patterns) |
| P4 | Insights (personal) | WPM vs others, total words, per-app breakdown, streak heatmap; "Your Voice" archetype/catchphrase at 2,000 words; shareable cards | https://docs.wisprflow.ai/articles/4035125515-voice-profile-your-personalized-dictation-insights | **P1** usage stats (computed locally). Shareable archetype cards **P2** — good referral surface (`07-marketing-gtm.md` §5) |
| P5 | History & storage | Local transcript options keep/24h/never; recover-after-quit; inline retry of failed transcripts | whats-new Apr 24 + May 1, 2026 | **P0 all of it.** Client-side SQLite by default is differentiator D2; recover/retry is differentiator D4 territory |
| P6 | Notifications | Per-category mutes (tips, formatting reminders, milestones); click confirmations | https://docs.wisprflow.ai/articles/2250194357-customize-notification-preferences-by-category | **P1.** Launch with near-zero notifications by design |
| P7 | Hub localization | App UI in EN/DE/ES/IT/PT | whats-new Jun 10, 2026 | **P2.** English UI at GA; dictation languages are P0 (C8) |
| P8 | Accessibility | Keyboard/screen-reader support documented; accessibility discount category; marketing page | https://docs.wisprflow.ai/articles/3941699399-keyboard-and-screen-reader-accessibility-in-wispr-flow | **P0** baseline (VoiceOver/NVDA labels on Pill + Studio, full keyboard nav — WCAG spec in `05-design-doc.md`); program + page **P1** |
| P9 | "Mini mode" | Not a named feature anywhere current (research NOT FOUND) | — | n/a — nothing to match |
| P10 | Trial-end usage recap | Personalized recap at trial end + desktop grace period | https://docs.wisprflow.ai/articles/9559327591-flow-plans-and-what-s-included | **P1.** Strong conversion surface; ours shows words dictated, time saved, UIR — feeds `07-marketing-gtm.md` §6 |

### §1.4 Mobile (whole category gated on platform order: iOS **P1**, Android **P2** — CANON §3.6)

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| M1 | iOS keyboard + companion app | Third-party keyboard, mic-button dictation | https://docs.wisprflow.ai/articles/7453988911-set-up-the-flow-keyboard-on-iphone | **P1** |
| M2 | Action Button / Siri / widgets | Action-Button dictation ("Quick Dictation to Notes"), Siri phrases, home-screen widgets | https://docs.wisprflow.ai/articles/4500510662-set-up-the-action-button-for-flow-on-iphone | **P1** with iOS app |
| M3 | Dynamic Island / Live Activities | Always-on elapsed timer; stop/save from Lock Screen | whats-new Jun 17, 2026 (iOS v1.62) | **P1** |
| M4 | Flow Sessions | Mic-accessible time windows; auto-end 5/15/60 min or never | https://docs.wisprflow.ai/iphone/faq | **P1** as **Live Sessions** (CANON §1 name) |
| M5 | Auto-switchback | Returns to host app post-dictation; native for Claude, ChatGPT, Gemini, Grok, Perplexity, LinkedIn; iOS 27 beta supported | whats-new Jul 2, 2026 (iOS v1.63) | **P1.** AI-chat apps first — that's the wedge audience |
| M6 | Interrupted-dictation safety | Notification + auto-copied transcript on call/Siri/limit interrupts; tap-to-retry; orange failed rows | https://docs.wisprflow.ai/articles/2503460374-retry-failed-transcriptions | **P1.** Directly answers complaint G7 (§6) — lost long dictations |
| M7 | Quick Style Switcher | iOS ≥26.4 killed per-app styles → default style + 15-min override pill | whats-new Mar 31, 2026 (iOS v1.46) | **P1.** Same OS constraint applies to us |
| M8 | Android Flow Bubble | Floating bubble: hold/toggle, auto-shrink to icon/dot, opacity 20–100%, snooze 10 min, 5s copy button; suppressed in password/phone fields | https://docs.wisprflow.ai/articles/3400534884-snooze-the-dictation-bubble | **P2** with Android IME |
| M9 | Banking-app auto-pause | Auto-pauses in 50+ financial apps worldwide | https://docs.wisprflow.ai/articles/4909908692-banking-app-detection-support-in-wispr-flow | **P2** (Android). iOS secure fields already excluded by OS. Desktop secure-field suppression is **P0** (§4) |
| M10 | Android extras | Work profiles, secure sign-out wipe, keep-screen-on, Copy Last in notification shade, Android 16 support | https://docs.wisprflow.ai/articles/1522331174-using-wispr-flow-on-android-work-profiles | **P2** |
| M11 | Wearables/headphone controls | NOT FOUND at Wispr; AirPods work as mics but weak for whispering | mic guide article | **SKIP** for now — no demand evidence on either side; revisit with Quiet Mode learnings |

### §1.5 Developer / coding

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| D1 | File tagging | Spoken filenames auto-tagged into Cursor/Windsurf prompt context | https://docs.wisprflow.ai/articles/9805771321-file-tagging | **P0.** Vibe-coding wedge core |
| D2 | Syntax awareness | camelCase, snake_case, acronyms, CLI commands, exact spacing | https://docs.wisprflow.ai/articles/8554805225-variable-recognition | **P0** |
| D3 | Dev-jargon lexicon | Supabase, Cloudflare, Vercel etc. out of the box | https://wisprflow.ai/features | **P0.** Shipped as an editable lexicon pack (D6 openness) |
| D4 | Terminal / AI-CLI support | Long dictations stay visible (no "[Pasted N lines]") in Claude Code/Codex; Linux/WSL + IDE + Citrix/RDP guides | whats-new May 1, 2026; https://docs.wisprflow.ai/articles/6478598909-using-flow-with-linux-wsl-and-terminal-applications | **P0** terminal insertion correctness; RDP/VDI degrade-to-clipboard **P1**; guides **P2** |
| D5 | Flow API | Gated approval-only REST `POST /api` + WS at platform-api.wisprflow.ai; base64 16kHz WAV ≤25MB/≤6min; context schema; token-billed; **no MCP, no public SDK** | https://api-docs.wisprflow.ai (CANON §2) | **P0 leapfrog:** public API + **MCP server** at launch + BYO-keys (OpenAI/Anthropic/local Ollama) — differentiator D6, spec in `09-api-developer-platform.md` |
| D6 | Vibe-coding/developer pages | Marketing surfaces; Warp terminal partnership (native voice input, Mar 2025) | https://wisprflow.ai/vibe-coding; https://sacra.com/c/wispr/ | GTM — `07-marketing-gtm.md` §4–§5 |

### §1.6 Teams & Enterprise

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| T1 | Team creation | 3-step wizard; **no seat minimum**; domain auto-add; join approval; per-admin invite links; generic/gov/edu domains blocked | https://docs.wisprflow.ai/articles/2458545840-faqs-for-flow-pro-team-and-flow-enterprise-plans | **P1** with Team tier. Note: ours is 3+ seats (CANON §3.3) — mitigate with solo-Pro→Team upgrade path |
| T2 | Domain capture | Verify domain → auto-capture signups; multi-domain | https://docs.wisprflow.ai/articles/9447404531-verifying-your-domain-for-domain-capture | **P1** |
| T3 | Roles | Super admin/Admin/Member; free IT-admin seats (Enterprise, management-only, blocked from dictation) | Enterprise FAQs doc | Admin/Member **P1**; IT-admin free seats **P2** (Enterprise) |
| T4 | Admin portal | admin.wisprflow.ai — billing, seats, usage, MDM assets, org settings, SSO | https://docs.wisprflow.ai/articles/2277907847-how-do-i-use-the-admin-portal-to-manage-users-and-billing | **P1** core (seats/billing/usage); full org settings **P2** |
| T5 | Team Dictionary/Snippets | Marketed on Pro but docs say Enterprise-only (their conflict — §2.4) | same Enterprise FAQs doc | **P1 in our Team tier** — deliberate undercut of their re-gating; CANON §3.3 puts shared dictionary/snippets in Team at $8 |
| T6 | Team insights | Adoption (words, active users, filters) + Impact (time saved); Pro admins see only Words Dictated; Enterprise gets filters/export | https://docs.wisprflow.ai/articles/5936327641-team-insights-measuring-the-impact-of-wispr-flow-rollout-admin-usage-page | **P1** aggregate-only analytics — admins never see audio/transcripts/private usage (matches their stated limit and our D2) |
| T7 | Leaderboard | Enterprise team leaderboard + Monday rank notifications (admin can hide) | whats-new Apr 24, 2026 | **SKIP.** Coworker-surveillance optics contradict the privacy wedge; aggregates suffice |
| T8 | SSO/SAML | Enterprise; browser sign-in flow supports SSO | https://docs.wisprflow.ai/articles/8771213223-configure-sso | **P2** via WorkOS (CANON §3.4) |
| T9 | SCIM | IdP-managed provisioning; disables manual invites | https://docs.wisprflow.ai/articles/6159095582-set-up-scim-user-provisioning-in-wispr-flow | **P2** via WorkOS |
| T10 | IP allowlist | Org CIDR allowlist (IPv4/IPv6), self-lockout protection | Enterprise FAQs doc | **P2** |
| T11 | MDM deployment | PKG (localSystem→/Applications) + WiX MSI (stable upgrade GUID for Intune/SCCM); PPPC .mobileconfig pre-grants Accessibility; policies enforced server-side per launch | https://docs.wisprflow.ai/articles/1444083812-mdm-enterprise-deployment-guide | Signed PKG/MSI artifacts **P1** (any IT rollout needs them); PPPC profile + server-side policy engine **P2** |
| T12 | Enterprise billing | True-up on 30/90/365-day intervals, net-7/14, ACH special cases, invites expire 7 days | Enterprise FAQs doc | **P2** with Enterprise tier |

### §1.7 Privacy & security

| # | Wispr feature | What it is | Source | Sotto decision |
|---|---|---|---|---|
| S1 | Privacy Mode | Training toggle: on = no dictation data (audio/transcript/edits) trains models; all plans; enterprise-enforceable | https://wisprflow.ai/data-controls | **P0, inverted default:** training use is **opt-in** (consent-gated flywheel, `08-security-privacy.md`); org enforcement P2 |
| S2 | Cloud Sync | Storage toggle (split from Privacy Mode Jun 17, 2026): on = encrypted US-hosted storage enabling cross-device sync; off = process-and-discard. Dictionary/snippets/settings always sync | https://wisprflow.ai/data-controls; whats-new Jun 17, 2026 | **P0, opt-in default** — transcripts live in client SQLite unless the user turns sync on (D2, CANON §3.2) |
| S3 | Zero Data Retention | Privacy Mode ON + Cloud Sync OFF; ZDR agreements with all third-party AI providers regardless of settings | https://wisprflow.ai/data-controls | **P0:** ZDR on **all** cloud AI calls for everyone (CANON §3.2), not a mode |
| S4 | SOC 2 / ISO 27001 | SOC 2 Type I+II live (SafeBase trust center, report under NDA); ISO claim conflicts on their own site; Mar 2026 fake-SOC 2 (Delve) scandal → re-audit via Drata + A-LIGN | https://trust.wispr.ai/; https://wisprflow.ai/post/new-independent-audit | **P2:** SOC 2 Type I by ~month 9, Type II Y2, accredited firm from day 1 (their scandal is the cautionary tale). ISO 27001 later |
| S5 | HIPAA BAA all plans | Individual BAA in Settings; org-wide enforcement + in-app PDF on Enterprise | https://docs.wisprflow.ai/articles/4218718535-hipaa-compliance-healthcare-use | **P2.** Do not market health use before controls exist. TBD-DECISION 3 on timing |
| S6 | Subprocessor transparency | Trust center lists Baseten, Vercel, OpenPipe, OpenAI, Supabase; TLS + at-rest encryption; RTO 4h | https://trust.wispr.ai/ | **P0** page at launch (ours: Deepgram, Groq, OpenAI-ZDR, Supabase, Stripe, Sentry, Baseten/Modal — per CANON §3.4) |
| S7 | Data residency | US-hosted; EU option NOT FOUND | https://wisprflow.ai/data-controls | **P2** EU inference region — open gap at Wispr. TBD-DECISION 4 |
| S8 | Bug bounty | Up to $5,000+ critical, safe harbor | https://docs.wisprflow.ai/articles/9186653552-vulnerability-disclosure-bug-bounty-policy | Disclosure policy + safe harbor **P0**; paid bounty **P1** |
| S9 | Status page | statuspage.incident.io/wispr-flow — added only May 2026, mid-crisis | whats-new May 1, 2026 | **P0 day 1** with published SLOs (D4, CANON §3.2) |
| S10 | App hardening | Teardown showed unsandboxed + `disable-library-validation` + global CGEventTap able to suppress keystrokes | https://wensenwu.com/thoughts/wispr-flow-investigation | **P0 counter-design:** hardened runtime, library validation ON, scoped event handling, no global suppression — `06-client-app-specs.md` + `08-security-privacy.md` |

### §1.8 Default shortcut map (parity spec; source: hotkeys article + research help-center gems)

| Action | Wispr macOS | Wispr Windows | Sotto default (proposal) |
|---|---|---|---|
| Push-to-talk | `Fn` (`Ctrl+Opt` fallback) | `Ctrl+Win` | Same both platforms |
| Hands-free toggle | `Fn+Space` | `Ctrl+Win+Space` | Same |
| Command/Edit Mode | `Fn+Ctrl` | `Ctrl+Win+Alt` | Same (Edit Mode) |
| Cancel dictation | `Esc` (rebindable) | `Esc` | Same; captured only while recording (C16) |
| Paste last transcript | `Cmd+Ctrl+V` | `Shift+Alt+Z` | Same |
| Copy last transcript | `Cmd+Ctrl+C` | `Shift+Alt+X` | Same |
| Transform: Polish | `Opt+1` | `Win+Alt+1` | P1, same slots |
| Transform: Prompt Engineer | `Opt+2` | `Win+Alt+2` | P1; ours named "Prompt Tidy" (original naming, CANON §1) |
| View diff | `Opt+O` | `Win+Alt+O` | P1, same |
| Scratchpad | none (suggests `Opt+S`) | suggests `Win+Alt+S` | n/a until P2 (P3 decision) |
| **Sotto-only:** engine toggle local↔cloud | — | — | `Opt+L` / `Alt+Win+L` (visible on Pill; D1/D4 affordance) |
| **Sotto-only:** style override picker | — | — | `Opt+M` / `Alt+Win+M` (Pro) |

Constraint parity: ≤3 keys, modifier required, Caps Lock banned, per-OS reserved lists, ≤4 bindings/action (C4). Their Command-Mode selection ceiling: <1,000 words ("too long to polish" error) — ours TBD-DECISION 5.

## §2 Wispr pricing — exact tiers and gating

### §2.1 Plans (verified 2026-07-05)

| Plan | Price | Notes |
|---|---|---|
| Flow Basic | Free | Weekly caps below (https://wisprflow.ai/pricing) |
| Flow Pro | **$15/user/mo monthly; $12/user/mo annual** | Same SKU for individuals and multi-seat "Teams" — no separate Team price (https://docs.wisprflow.ai/articles/9559327591-flow-plans-and-what-s-included) |
| Flow Enterprise | Custom, annual billing | Recommended 50+ employees, compliance/SSO (https://wisprflow.ai/business) |

### §2.2 Free-tier limits & trial mechanics

- Desktop: **2,000 words/wk soft, 5,000 hard**, resets Sunday 12:00am PT. iPhone: **1,000/wk soft, 1,500 hard** ("Flow slows down" at cap). Android: **unlimited, "limited time"** promo still live July 2026. One-time +8,000-word bonus week offered at first cap hit. (https://wisprflow.ai/pricing; flow-plans article above)
- **14-day Pro trial, no card**, every new account; each invited teammate gets a fresh 14-day trial; 30-day referral trials survive joining a team; team-trial expiry → 3-day grace then team disbanded; removed members get a 24h rejoin-with-billing window (https://docs.wisprflow.ai/articles/2458545840-faqs-for-flow-pro-team-and-flow-enterprise-plans).
- Students: **3 months free + 50% off Pro**; student accounts exempt from the free-tier word cap. Discount categories: student, educator, non-profit, accessibility, military, senior — manual verification, image ≤10MB via desktop app (https://docs.wisprflow.ai/articles/1128761434-flow-discounts).
- Referral: friend gets 30-day Pro trial; referrer earns 1 free Pro month once friend dictates 2,000 words or upgrades; App Store/Enterprise subscribers can't earn (https://docs.wisprflow.ai/articles/6580281350-refer-and-earn-a-free-month-of-pro). Affiliates on Dub Partners (https://partners.dub.co/flow).

### §2.3 Tier × feature gating (condensed from pricing page + docs)

| Feature | Basic | Pro | Enterprise |
|---|---|---|---|
| Weekly words | 2,000 desktop / 1,000 iPhone / Android promo | Unlimited | Unlimited |
| 100+ languages, dictionary, snippets | ✓ | ✓ | ✓ |
| AI edits, Auto Cleanup, Styles | ✓ (no gate found) | ✓ | ✓ |
| **Command Mode** | ✗ (paid or trial only) | ✓ | ✓ |
| Early access to new features | ✗ | ✓ | ✓ |
| Support | Standard | Prioritized | Dedicated |
| Centralized billing/admin/invites/domain capture | ✗ | ✓ (multi-seat Pro) | ✓ |
| Team Dictionary/Snippets | ✗ | Marketed, but docs say **Enterprise-only** (conflict, §2.4) | ✓ |
| Team dashboards | ✗ | Words-dictated card only (rest blurred) | Full (filters, export, ROI) + Leaderboard |
| Privacy Mode / Cloud Sync off | ✓ | ✓ | ✓ + org-enforced |
| HIPAA BAA | ✓ individual | ✓ | ✓ org-wide, PDF in-app |
| SOC 2/ISO package, SSO/SAML, SCIM, IP allowlist, MSA/DPA, free IT-admin seats, bulk discounts | ✗ | ✗ | ✓ |

Source: https://wisprflow.ai/pricing; https://docs.wisprflow.ai/articles/9559327591; https://docs.wisprflow.ai/articles/2458545840.

### §2.4 Conflicts in their own materials (exploitable in comparison content)

1. **Team Dictionary/Snippets:** pricing page markets it on Pro; help center (updated ~Jul 1, 2026) says Enterprise-only. Docs are newer → quiet re-gating. Our Team tier includes it at $8 (§3, CANON §3.3).
2. **ISO 27001:** pricing/privacy pages say compliant; business page says "working toward certification" (https://wisprflow.ai/business). We never claim certifications before they exist (see their Delve scandal, §1.7 S4).
3. **Language count:** "104" circulates in press; site says "100+".

### §2.5 Billing mechanics worth copying — or deliberately avoiding

- **Copy:** upgrades apply immediately, downgrades at end of cycle; monthly↔annual switch in settings (flow-plans article). One-active-promo-code rule with partner attribution badges (e.g. "Gift from TechCrunch") — badge idea is a nice affiliate surface (flow-discounts article).
- **Copy:** Android = no in-app purchase, web-managed billing (flow-plans article) — keeps 30% margin; do the same, and steer iOS users to web where policy allows (INFERRED: avoids their App-Store-discount incompatibility, flow-discounts article).
- **Avoid:** account deletion cancels immediately with no prorated refund — a cited Trustpilot grievance (https://www.trustpilot.com/review/wisprflow.ai). Ours: pro-rated refund on annual within 30 days, keep-local-data always.
- **Avoid:** referral rewards reported unhonored (https://filipkonecny.com/2026/03/25/wispr-flow-ratings/). Rewards must be self-serve visible (`07-marketing-gtm.md` §2.5).
- **Phase in (P2):** enterprise true-up intervals, net terms, ACH — mirror their mechanics (T12) when Enterprise lands.

## §3 Sotto beyond parity — differentiators (CANON §3.2, locked)

| # | Differentiator (CANON wording) | What ships | Priority | Complaint answered (§6) | Implementing doc |
|---|---|---|---|---|---|
| D1 | **True local/offline mode** — on-device ASR+formatting; works on a plane; unlimited & free | Parakeet TDT 0.6b v3 + whisper.cpp local ASR; rule engine + Qwen2.5-3B-class local formatting (CANON §3.4) | **P0** | G1 (cloud-only; HN "freeflow" 277 pts) | `02-architecture.md`, `04-transcription-pipeline.md` |
| D2 | **Provable privacy** — client-side transcripts by default (SQLite), **opt-in** cloud sync, ZDR on all cloud AI calls, **open-source capture layer**, published data-flow diagram | Local store P0; OSS repo of keystroke/screen/mic code P0; diagram on site P0 | **P0** | G2, G3 (Apr 2026 teardown) | `08-security-privacy.md`, `06-client-app-specs.md` |
| D3 | **Fair pricing** — cheaper Pro, annual $96, **$199 lifetime "Believer" tier**, generous free local | CANON §3.3 table; Believer capped 5,000 seats | **P0** | G4, G6 ($144–180/yr fatigue) | this doc §7 + `07-marketing-gtm.md` §2 |
| D4 | **Reliability by architecture** — automatic local fallback when cloud degrades; public status page + SLOs from day 1 | Health-probe → silent local failover; statuspage pre-launch; model-version notes (A12) | **P0** | G5 (Jun 2026 outages; Trustpilot 2.7) | `02-architecture.md`; ops in `10-roadmap.md` |
| D5 | **Windows as first-class citizen** — same features, same quality bar, same release day post-launch | C++/C# native addon (WH_KEYBOARD_LL, SendInput, UIA); public parity checklist | **P0** (+6 wks GA, then same-day) | G9 (their Windows lags) | `06-client-app-specs.md` |
| D6 | **Developer/openness wedge** — public API + **MCP server** at launch, BYO-keys (OpenAI/Anthropic/local Ollama), scriptable profiles | API+MCP P0; BYO-keys P0 (Believer depends on it); profiles P1 | **P0/P1** | Their API gated, no MCP (§1.5 D5) | `09-api-developer-platform.md` |

Named-surface extras riding on these: **Quiet Mode** (C7 — dedicated whispered-speech acoustic profile + mic-gain hinting; INFERRED extension beyond Wispr's tolerance-only approach; P0 baseline, tuned profile P1) and **Live Sessions** (M4, P1). Every differentiator claim in marketing must cite its complaint — enforced in `07-marketing-gtm.md` §1.

## §4 Integrations & per-app handling

Insertion baseline (see `06-client-app-specs.md`): macOS AX-insertion primary with pasteboard + synthesized Cmd-V fallback — Wispr ships the pasteboard+Cmd-V method, layout-aware (https://docs.wisprflow.ai/articles/1621472516); Windows UIA TextPattern primary, SendInput fallback (CANON §3.4). Per-app profiles are data, not code:

```yaml
# ~/.sotto/profiles/cursor.yaml — scriptable per-app profile (D6)
app: { bundle_id: com.todesktop.230313mzl4w4u92, name: Cursor }
style: dev            # style class, Pro-gated
formatting: { code_terms: true, file_tagging: true, lists: markdown }
insertion: { method: ax_insert, fallback: paste_cmd_v }
models: { local_asr: parakeet-tdt-0.6b-v3, cloud_asr: deepgram/nova-3, llm: byo:ollama/qwen2.5-3b-instruct }
```

| App / class | Special handling | Style class | Priority |
|---|---|---|---|
| **Cursor, Windsurf** | File tagging from spoken filenames (§1.5 D1); prompt-context mode; markdown lists | dev | P0 |
| **VS Code** | Syntax/code-term bias; integrated-terminal detection | dev | P0 |
| **Terminals: Terminal.app, iTerm2, Warp, Windows Terminal** | Bracketed-paste correctness; never auto-submit newlines; Warp native-input precedent (Wispr partnership, https://sacra.com/c/wispr/) | dev-terse | P0 |
| **AI CLIs in terminal: Claude Code, Codex CLI, aider** | Keep long dictations visible — avoid "[Pasted N lines]" collapse (their fix: whats-new May 1, 2026) | dev-prompt | P0 |
| **AI chat apps: ChatGPT, Claude, Gemini (desktop + web)** | Prompt style: light cleanup, preserve rambling structure; no over-formalization | prompt | P0 |
| **Slack, Discord, iMessage, WhatsApp, Signal, Telegram** | Casual class (Wispr classes Instagram/Discord/Signal as personal — styles article A10); emoji passthrough; short-line splitting | casual | P0 (Slack), P1 rest |
| **Email: Gmail web, Outlook, Apple Mail, Superhuman** | Formal class; greeting/sign-off spacing; subject-field detection | formal | P0 (Gmail/Outlook), P1 rest |
| **Docs: Google Docs, Notion, Word, Obsidian** | Heading/list structure; continuation from surrounding text (A9) | doc | P0 (Docs/Notion), P1 (Word/Obsidian) |
| **LinkedIn (web)** | Work-voice class (their precedent) | formal | P1 |
| **Browsers generally (Chrome, Safari, Edge, Arc, Firefox)** | Field-type detection via AX; URL never logged (anti-teardown stance, G2) | contextual | P0 |
| **JetBrains IDEs, Xcode** | UIA/AX quirks; code-term bias; Xcode editor AX is nonstandard → clipboard fallback | dev | P1 |
| **Spreadsheets: Excel, Google Sheets** | Cell edit-mode detection (typing into a cell vs. formula bar); no stray Enter | doc-terse | P1 |
| **MS Teams, Zoom chat** | Casual-professional class; Teams webview quirks | casual | P1 (Teams), P2 (Zoom) |
| **Figma comments, Linear** | Short-form product voice; Linear issue-body markdown | doc-terse | P2 (Figma), P1 (Linear) |
| **Generic Electron apps** | AX tree often shallow → prefer paste fallback; per-app overrides via profiles | contextual | P0 (fallback path) |
| **Java/Swing, legacy Win32** | Weak AX/UIA → clipboard fallback + caret heuristics | contextual | P2 |
| **Password/secure fields (all OS)** | Hard suppression — never capture, never insert, Pill shows lock state | — | P0 |
| **Fullscreen games/video** | Pill hidden by default; PTT still works for overlay chats (opt-in) | — | P1 |
| **RDP/Citrix/VDI** | Degrade to clipboard + notify (their guide: https://docs.wisprflow.ai/articles/7336156466) | — | P1 |
| **Linux apps (wtype/ydotool paths)** | With Linux client | — | P2/P3 |

## §5 Competitor matrix (mid-2026)

| Product | Pricing (exact) | Platforms | Local vs cloud | AI editing depth | Ratings / traction | Source |
|---|---|---|---|---|---|---|
| **Wispr Flow** (reference) | Free 2k wk; Pro $15/$12 ann.; Ent. custom | Mac/Win/iOS/Android | Cloud-only | Deepest: Auto Cleanup, Styles, Command Mode, Transforms, 100+ langs | iOS 4.8 (8.5k+) but recent-500 avg ~4.14; G2 4.5 (6 reviews); **Trustpilot 2.7**; 2.5M downloads, 270 F500 | https://wisprflow.ai/pricing; https://www.trustpilot.com/review/wisprflow.ai; https://filipkonecny.com/2026/03/25/wispr-flow-ratings/ |
| **superwhisper** | Free (unlimited small local models); Pro ~$8.49/mo, $84.99/yr; **lifetime $249.99 → ~$849 (2026 hike)**; 40% student | macOS, Windows (new), iOS | **Local-first** + optional cloud (Deepgram, ElevenLabs); BYO keys on Pro | Deep: per-app Modes, choose LLM (GPT-5, Claude Haiku 4.5, Llama 4…), custom prompts, Super Mode screen context | "Hundreds of thousands" users (own claim); Karpathy/Rauch/Levels endorsements; SOC 2 Type II enterprise | https://superwhisper.com; https://weesperneonflow.ai/en/blog/2026-06-02-superwhisper-pricing-plans-lifetime-2026/ |
| **Willow Voice** (YC X25) | Free 2k wk; $15/mo or $144/yr; Team $12/$10, 3-seat min | Mac; iOS keyboard (Nov 2025) | Cloud | Context-aware cleanup; voice-editing on iOS keyboard | $4.2M (BoxGroup, Dharmesh Shah, Ohanian); ratings NOT FOUND | https://willowvoice.com/pricing; https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said/ |
| **Aqua Voice** (YC W24) | Free 1,000 words **lifetime**; Pro $8/mo or $96/yr; iOS $119/yr; students 70% off annual | Mac, Win, iOS | Cloud-only (own "Avalon" model) | Strong technical vocab; 800-term dictionary; sub-second streaming | Ratings NOT FOUND; TechCrunch-named rival | https://aquavoice.com/; https://spokenly.app/blog/aqua-voice-pricing (SEO source) |
| **VoiceInk** | **$25 one-time** (1 Mac) / $39 (2) / $49 (3); free if built from source (GPLv3); 7-day trial | macOS | **100% local** (whisper.cpp) + BYO cloud | AI modes via local/BYO LLMs; custom prompts | r/macapps favorite; GitHub growth (INFERRED from roundups) | https://tryvoiceink.com/pricing; https://github.com/beingpax/VoiceInk |
| **MacWhisper** | Free tier; Pro **€59 one-time** (~$69); Pro Max $149 commercial; App Store sibling $6.99/mo–$99.99 lifetime | macOS | **100% local** Whisper | Transcription-first (files/meetings/subtitles/speaker ID); dictation secondary; BYO-key cleanup | Long-standing indie hit (Jordi Bruin); sales figures NOT FOUND | https://goodsnooze.gumroad.com/l/macwhisper |
| **Monologue** (Every) | Free 1,000 words one-time + 10 notes; $15/mo (early-bird $10; $100/yr); Every bundle $30/mo | macOS, iOS | Cloud (Whisper + LLM post-processing) | Notes+dictation hybrid; style learning | Ratings NOT FOUND; media-company distribution | https://www.monologue.to/ |
| **Handy** | **Free, MIT OSS**, donations; no accounts, no limits | Win/Mac/Linux (Tauri/Rust) | **100% offline** (Whisper GPU / Parakeet V3 CPU) | Raw transcription; "most forkable, not best" | **23,000+ GitHub stars** — largest OSS signal in category | https://github.com/cjpais/Handy; https://handy.computer |
| **Typeless** | Free **8,000 words/wk**; Pro $12/mo | Mac, Windows (INFERRED) | Cloud | LLM cleanup/formatting | Ratings NOT FOUND; TechCrunch-named rival | https://www.typeless.com/pricing |
| **Dragon (Microsoft/Nuance)** | Professional v16 **$699 one-time**; Dragon Professional Anywhere ~$55/mo (~$660/yr); mobile $15/mo | Windows-centric; no modern Mac | Local (v16) / cloud (DPA) | Legacy commands, deep vertical vocab (medical/legal) | Dominant in verticals; no new desktop since 2023 | https://shop.nuance.com/dragon-professional; https://www.startstop.com/nuance-dragon-professional-anywhere/ |
| **Apple Dictation / Voice Control** | Free | Apple platforms | On-device | Basic; improving with Apple Intelligence (WWDC Jun 2026 push) | Wispr's launch claim: built-ins "<5% zero-edit" | https://news.ycombinator.com/item?id=41696153 |
| **Windows Voice Typing / Voice Access** | Free | Windows | On-device ("Fluid Dictation" cleanup on Copilot+ PCs) | Basic + grammar/filler cleanup | Biggest Windows commoditization threat | https://sacra.com/c/wispr/ |
| **Talon Voice** | Free public; $25/mo Patreon beta (tiers from $5) | Mac/Win/Linux | Local engine | Hands-free computing/coding (Cursorless), not prose dictation | Accessibility power-user niche; active Dec 2025 beta | https://talonvoice.com/ |
| **BetterDictation / Voibe** | $39 lifetime (1 device) / $7.50 mo, $59 yr, $149 lifetime | macOS | Local Whisper | Light; Voibe has VS Code/Cursor dev mode | Long tail of one-time local apps | https://betterdictation.com/; https://www.getvoibe.com/pricing/ |

### §5.1 One lesson per competitor (drives our choices)

- **superwhisper:** local-first + BYO keys is viable at $8.49/mo; a 240% lifetime repricing burns trust — bound lifetime liability by design (`07` §2.4); their public Discord works — copy it.
- **Willow:** mirroring Wispr's exact pricing with fewer features is a no-wedge strategy; don't be a me-too.
- **Aqua:** $8/$96 is the prosumer anchor (we match it); a 1,000-word-lifetime free tier kills word-of-mouth — ours is unlimited local.
- **VoiceInk:** $25 one-time + GPL builds durable goodwill; ceiling is no cloud-grade formatting — exactly the gap Believer fills.
- **MacWhisper:** indie trust + one-time pricing sells; transcription-first focus keeps it adjacent, not rival.
- **Monologue:** bundle distribution (Every) is a channel, not a moat; avoid sponsoring competitor-owned media (`07` §5).
- **Handy:** free+MIT owns the OSS rally point and proves Linux demand (CANON §3.6); it deliberately stops at raw transcription — polish is the paid layer.
- **Typeless:** a generous meter (8k/wk) is still a meter; our free story must be "no meter locally," not "bigger meter."
- **Dragon:** verticals pay $699 for accuracy + command grammar; that budget exists for us post-HIPAA/SOC 2 (S4/S5).
- **Built-ins:** the free floor rises every OS cycle — never sell raw ASR; sell formatting, insertion craft, cross-platform sameness (`07` §7 R4).
- **Talon:** deep accessibility/coding-by-voice niche; partner via scriptable profiles rather than compete.

## §6 Gaps we exploit — ranked complaints → Sotto answer → implementing doc

| Rank | Complaint | Evidence (quote ≤25 words + URL) | Sotto answer | Doc |
|---|---|---|---|---|
| G1 | Cloud-only, no offline at any price | "I was an avid Wispr Flow user… didn't like how it was cloud only." — Freestyle author, https://news.ycombinator.com/item?id=48653077; OSS clone wave incl. FreeFlow 277 pts, https://news.ycombinator.com/item?id=47040375 | D1 local mode, free + unlimited | `02`, `04` |
| G2 | Telemetry overreach / uploads despite opt-out | "Wispr Flow silently captures every URL you visit, reads your screen content, stores hundreds of megabytes of audio." — Wensen Wu, https://wensenwu.com/thoughts/wispr-flow-investigation | D2 provable privacy: local store, opt-in sync, OSS capture layer, data-flow diagram | `08`, `06` |
| G3 | Security architecture (global keystroke tap, unsandboxed) | "Any malware on the system can piggyback on Wispr Flow's privileged access." — same teardown, https://news.ycombinator.com/item?id=47781148 | D2: hardened runtime, library validation on, scoped event handling | `06`, `08` |
| G4 | Subscription fatigue at $144–180/yr | "They want to stop paying a subscription forever." — getvoibe roundup (competitor source), https://www.getvoibe.com/blog/wispr-flow-alternatives/; also https://medium.com/@ryanshrott/why-i-cancelled-my-wispr-flow-subscription-and-what-im-using-instead-d783433f4411 | D3: $10/$96 Pro, $199 Believer lifetime | this doc §7; `07` §2 |
| G5 | Reliability decay + refund friction | Recurring Trustpilot theme: "works well during the 14-day trial, then performance degrades after payment" (2.7/5), https://www.trustpilot.com/review/wisprflow.ai; outage thread https://old.reddit.com/r/WisprFlow/comments/1thejf4/wisprflow_what_is_going_on/ | D4: local fallback, status page + SLOs day 1, honest refunds (§2.5) | `02`, `10` |
| G6 | Free tier too small (2k words/wk ≈ one long email/day) | Typeless gives 8,000/wk free, https://www.typeless.com/pricing; superwhisper unlimited local free, https://superwhisper.com | D3: unlimited local free + 4,000 cloud words/wk | `07` §2 |
| G7 | Mobile rough edges: noise, lost long dictations, AirPods drops | "Lost transcriptions when using AirPods for longer dictation sessions" — 500-review analysis (avg 4.14), https://filipkonecny.com/2026/03/25/wispr-flow-ratings/ | Parity+ retry/interrupt safety (M6) + on-device capture buffer | `06` |
| G8 | Resource usage / intrusive behavior | Forced login items — "the company called it a bug, but it definitely felt sneaky," https://www.eesel.ai/blog/wispr-flow-review; 694MB local DB observed (teardown) | Perf budgets: idle CPU <1%, RAM <300MB, DB <100MB (INFERRED targets) | `06` |
| G9 | Windows app second-class | Windows-specific crash/reset docs, https://docs.wisprflow.ai/articles/2999006910-reset-and-restart-the-wispr-flow-app; rivals market "best Wispr Flow alternative for Windows," https://dictaflow.io/blog/wispr-flow-alternative-windows-2026.html | D5: same features/quality/release day | `06` |
| G10 | Review trust gap (G2 4.5 vs Trustpilot 2.7 vs App Store 4.8) | Delta itself flagged by reviewers, https://filipkonecny.com/2026/03/25/wispr-flow-ratings/ | Never gate/curate reviews; public benchmark + status history | `07` §5 |

### §6.1 What users love — must not regress (research §B.2)

- **Zero-edit output quality** — the LLM formatting layer, not raw ASR, is the moat: "Flow today is 50–70% of messages being zero-edit" vs "<5%" built-ins (Show HN, https://news.ycombinator.com/item?id=41696153).
- **One hotkey, every app**, with per-app tone (https://www.eesel.ai/blog/wispr-flow-review).
- **Speed** — sub-700ms feel (https://sacra.com/c/wispr/). Our budgets exist to protect this: cloud p50 ≤700ms / p95 ≤1.2s / p99 ≤1.8s; local p50 ≤500ms (CANON §3.5).
- **Habit formation** — >50% of characters by voice after 3 months; ~100 dictations/day among early users (https://techcrunch.com/2025/11/20/as-its-voice-dectation-app-takes-off-wispr-secures-25m-from-notable-capital/; https://www.producthunt.com/p/wisprflow/how-wispr-flow-found-pmf-through-a-pivot).
- **Vibe-coding workflow** — Karpathy: "I just talk to Composer with @superwhisperapp so I barely even touch the keyboard" (https://superwhisper.com).
- **Multilingual + code-switching** — 60% of Wispr dictation non-English (https://weesperneonflow.ai/en/blog/2026-05-19-wispr-flow-2-billion-valuation-voice-ai-market-2026/).
- **Dictionary/snippets that sync** (https://sacra.com/c/wispr/).
- **Operator social proof** — Vohra: "the best AI product I've used since ChatGPT" (Show HN above); replicate the mechanism, never the copy (`07` §5).

## §7 Free-tier & limits comparison (anchors CANON §3.3)

| Product | Free tier | Hard limits / notes | Source |
|---|---|---|---|
| **Sotto (ours)** | **Unlimited local-mode dictation** (on-device ASR + on-device formatting), **4,000 cloud words/wk**, dictionary/snippets, all languages local model supports | Cloud words reset weekly; local never metered (CANON §3.3) | CANON §3.3 |
| Wispr Flow | 2,000 words/wk desktop; 1,000/wk iPhone; Android unlimited "limited time" | 5,000 desktop / 1,500 iPhone hard caps; resets Sun 12am PT; one-time +8k bonus week | https://wisprflow.ai/pricing |
| Typeless | 8,000 words/wk | Most generous cloud free tier | https://www.typeless.com/pricing |
| Willow Voice | 2,000 words/wk | Mirrors Wispr | https://willowvoice.com/pricing |
| Aqua Voice | 1,000 words **lifetime** | Effectively a demo | https://aquavoice.com/ |
| Monologue | 1,000 words one-time + 10 notes | Demo-scale | https://www.monologue.to/ |
| superwhisper | Unlimited on small local models | Cloud/large models paid | https://superwhisper.com |
| Handy | Unlimited, free forever (MIT) | No accounts at all | https://handy.computer |
| VoiceInk | 7-day trial; free if self-compiled (GPLv3) | $25 one-time otherwise | https://tryvoiceink.com/pricing |
| MacWhisper | Free tier (basic local) | €59 Pro unlock | https://goodsnooze.gumroad.com/l/macwhisper |
| Apple / Windows built-ins | Free, unlimited, on-device | Quality floor rising (Copilot+ Fluid Dictation, Apple Intelligence) | https://sacra.com/c/wispr/ |
| Dragon | No free tier (trial only) | $699 one-time desktop | https://shop.nuance.com/dragon-professional |

Positioning consequences:
- Sotto's free tier strictly dominates every cloud competitor's (unlimited local beats any weekly meter) and matches the OSS/local camp while adding cloud words they don't offer.
- Our 4,000 cloud words/wk is deliberately **2× Wispr's desktop cap** — enough to feel the cloud-quality delta, small enough to preserve Pro conversion (rationale in `07-marketing-gtm.md` §2).
- Session/other limits to match or beat: Wispr 20 min desktop / 5 min Android / ~5 min iOS-outside-keyboard; Command-Mode selection <1,000 words; ≤8 custom Transforms; weekly reset Sunday 12am PT; student accounts cap-exempt (research help-center gems). Sotto: 20 min cloud sessions at P0; local cap TBD-DECISION 1; Edit Mode ceiling TBD-DECISION 5.

## §8 Parity scorecard (rollup)

- Inventory: **77 rows cataloged (75 decidable) → P0 = 39, P1 = 21, P2 = 12, SKIP = 3** (A11 Lens, M11 wearables, T7 Leaderboard) + 2 n/a (P9 "mini mode" doesn't exist; D6 is GTM).
- Every SKIP has a stated reason tied to positioning or absent demand; every P0 traces to a love-item to preserve (§6.1) or a differentiator (§3).
- Gating deltas vs Wispr worth advertising: Edit Mode Pro-gated (same as their Command Mode), shared Team dictionary/snippets at **$8 Team** vs their Enterprise-only re-gating (§2.4), unlimited local free vs their 2k/wk meter, ZDR always-on vs their mode.

### §8.1 Wave cutlines (feeds `10-roadmap.md`)

| Wave | Contents (IDs from §1) |
|---|---|
| **P0 — macOS GA, Windows +6wk (identical set, D5)** | C1–C4, C6–C8, C10–C16; A1–A5, A7-core, A9, A10, A12-practice; P1, P2, P5, P8-baseline; D1–D5 (dev); S1–S3, S6, S8-policy, S9, S10; secure-field suppression (§4) |
| **P1 — ≤2 quarters (iOS wave)** | C5, C9, C11-full; A6, A8; P4-usage, P6, P8-program, P10; M1–M7; T1–T6, T11-artifacts; S8-paid-bounty; scriptable profiles (D6); RDP fallback |
| **P2 — Android/Linux/Enterprise waves** | A7-extended; P3, P7, P4-cards; M8–M10; T3-IT-admin, T4-full, T8–T10, T11-policy, T12; S4, S5, S7; Linux client (CANON §3.6) |
| **SKIP register** | A11 Lens (privacy tension, unproven), T7 Leaderboard (surveillance optics), M11 wearables (no demand evidence) |

## §9 NOT FOUND register (verified absent; affects decisions)

| Item | Status | Impact on Sotto |
|---|---|---|
| Wispr SOC 2 auditor name | Gated behind trust-center NDA | We name our auditor publicly (S4 counter-positioning) |
| Exact language count ("104") | Site says "100+" only | Marketing says "100+ languages" with our own counted list |
| Teams / Privacy Mode launch dates | Pre-Mar-2026 changelog gone; Wayback blocked | None material; timeline in `07` §3 uses verified dates only |
| Dictionary/snippet entry caps | No documented limits | We set an explicit soft cap (P1 row; TBD-DECISION 6) |
| Enterprise per-seat list price | Custom-only | We publish a target band ($15–18, CANON §3.3) as a transparency wedge |
| Wispr true ARR | Estimates $10M–$50M conflict (getlatka vs Tracxn) | Don't cite ARR in marketing; use their public metrics only |
| $260M/$2B Series B close | Bloomberg "talks" (May 12, 2026); trackers say closed | Treat as unconfirmed in all copy (`07` §7 R2) |
| superwhisper lifetime price at checkout | $849 shown; stale $249.99 pages persist | Verify before every comparison-page publish |
| Willow/Aqua traction numbers | NOT FOUND | Comparison pages compare features/price only |
| Windows complaint volume (primary quotes) | Thin; INFERRED moderate from help docs + rival positioning | D5 stands on architecture evidence, not quote volume |
| Wispr paid-ads spend | No evidence either way | Assume organic-led rival; plan accordingly (`07` §5) |

## TBD-DECISIONs (this doc)

1. **Local-mode session cap** — parity 20 min vs 60 min (no COGS reason to cap; UX/memory reasons might). Owner: `06-client-app-specs.md`.
2. **Screen-QA (Lens-class) revisit trigger** — define the adoption evidence that would reopen the A11 SKIP.
3. **HIPAA BAA timing** — quarter in which we stand up BAA + controls; blocks doctor-persona marketing (`07` §4).
4. **EU data residency** — phase for an EU inference region; Wispr has none (gap).
5. **Edit Mode selection ceiling** — match their <1,000-word limit or raise; depends on LLM context cost in `04-transcription-pipeline.md`.
6. **Dictionary soft cap** — 5,000 entries proposed (INFERRED; Wispr publishes no cap).
7. **Believer feature envelope check** — confirm Edit-Mode-over-BYO-keys works fully offline post-year-1 so the lifetime promise is honest (`09-api-developer-platform.md`).
