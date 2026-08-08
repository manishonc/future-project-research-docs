# 07 — Marketing & GTM

Purpose: Sotto's positioning, pricing strategy, launch sequence (modeled on Wispr's verified playbook), SEO/content moat, channel plans, funnel KPIs consistent with CANON §3.7, and the competitive-response plan.

Inputs: complaint evidence and competitor pricing live in `01-feature-research.md` §5–§7; product surface names per CANON §1 (Pill, Sotto Studio, Edit Mode, Quiet Mode, Live Sessions). Cross-references to `02/04/08/09` use INFERRED numbering pending `00` (map in `01-feature-research.md` §0); `05-design-doc.md`, `06-client-app-specs.md`, `10-roadmap.md` are confirmed. "Sotto" is a working title — **trademark/domain search required before any public use** (CANON §1).

## §1 Positioning & wedge messages

### §1.1 Positioning statement

> For people who write all day — developers prompting AI tools, founders, lawyers, anyone with RSI — **Sotto is system-wide AI dictation whose speech recognition and cleanup run on your machine by default**: cloud only when you ask for it, priced like a utility instead of a toll, and engineered to keep working when the network (or our own cloud) doesn't. Unlike Wispr Flow, which processes every word on its servers (https://wisprflow.ai/data-controls), Sotto's capture layer is open source and its transcripts stay in a local database unless you opt in to sync.

Category frame: we do not invent a category; we take the one Wispr proved (AI dictation as a daily habit — >50% of characters by voice after 3 months, https://techcrunch.com/2025/11/20/as-its-voice-dectation-app-takes-off-wispr-secures-25m-from-notable-capital/) and remove its three researched objections. INFERRED: the open quadrant is "Wispr-grade polish × local-first × fair price × real Windows" (`01-feature-research.md` §5).

### §1.2 Wedge messages (original copy; each tied to a cited complaint)

| Wedge | Headline (ours) | Support copy (ours) | Cited complaint it answers |
|---|---|---|---|
| **W1 Privacy/local** | "Dictation that stays on your desk." | On-device recognition and cleanup. Transcripts in a local database you can open yourself. Sync is off until you turn it on. The code that touches your keystrokes, mic, and screen is open source — audit it, don't trust us. | Apr 2026 teardown: "Wispr Flow silently captures every URL you visit, reads your screen content, stores hundreds of megabytes of audio" (https://wensenwu.com/thoughts/wispr-flow-investigation); Oct 2024 r/macapps flap (https://www.reddit.com/r/macapps/comments/1fulspc/a_fair_warning_about_the_app_wispr_flow_voice/) |
| **W2 Price fairness** | "Free on your own hardware. $96 a year if you want our cloud. $199 once if you never want a meter again." | No weekly word meter on local mode. Pro costs less than Wispr on every axis. Believer exists because "forever" shouldn't be a subscription. | "They want to stop paying a subscription forever" (https://www.getvoibe.com/blog/wispr-flow-alternatives/); $144–180/yr vs $25–69 one-time rivals (`01` §5); HN: "No need to pay a WisprFlow sub…" (https://news.ycombinator.com/item?id=47195934) |
| **W3 Reliability** | "Our outage plan is your laptop." | When cloud quality degrades, Sotto silently falls back to local models and tells you. Public status page and SLOs since day one — not added mid-crisis. | Trustpilot 2.7/5, recurring "works well during the 14-day trial, then performance degrades after payment" (https://www.trustpilot.com/review/wisprflow.ai); Jun 2026 outage crisis (https://wisprflow.ai/whats-new, Jun 4/10/17 entries; https://www.getvoibe.com/resources/wispr-flow-outage-june-2026/) |

Copy rules: never echo Wispr slogans, tier blurbs, or their "zero-edit" metric name; our quality metric is the **Untouched Insert Rate (UIR)** — share of dictations inserted with no manual edit within 30 seconds (original definition, measured client-side, methodology published). All competitor claims in ads/pages must carry a source URL; review quotes ≤25 words with attribution (CANON §4).

### §1.3 Proof assets behind each wedge (must exist before we say the words)

- W1: open-source capture-layer repo + published data-flow diagram + subprocessor page (`08-security-privacy.md`); "open the SQLite file yourself" screencast.
- W2: pricing page with live Believer seat counter; competitor price table with sources (`01` §5 reused verbatim, auto-diffed weekly per §7).
- W3: status page with SLOs live pre-launch; "airplane test" demo video (dictating in airplane mode); latency dashboard (CANON §3.5 budgets: cloud p50 ≤700ms / p95 ≤1.2s / p99 ≤1.8s; local p50 ≤500ms).

### §1.4 Persona × wedge matrix (which message leads where)

| Persona | Lead wedge | Hook (original copy) | First channel |
|---|---|---|---|
| Developers / vibe-coders | W1 + openness (D6) | "Prompt Cursor and Claude Code by voice — even on the plane. MCP server and BYO keys included." | HN, X, r/LocalLLaMA |
| Privacy-sensitive professionals (lawyers, journalists) | W1 | "Privileged notes should never transit someone else's GPU." | LinkedIn, persona SEO |
| Cost-conscious prosumers & students | W2 | "Your dictation bill in 2030: $0." | YouTube reviews, Reddit |
| IT / team buyers | W3 + enforced privacy | "Rollout without the security-questionnaire headache: open capture layer, org-enforced no-training, real SLOs." | Direct sales, comparison SEO |
| Accessibility / RSI users | W3 + W2 | "A tool you rely on hourly can't depend on someone else's uptime." | Community partnerships, a11y page |

## §2 Pricing strategy

### §2.1 Price table (CANON §3.3, verbatim — every doc must match)

| Tier | Price | Includes |
|---|---|---|
| Free | $0 | **Unlimited local-mode dictation** (on-device ASR + on-device formatting), 4,000 cloud words/wk, dictionary/snippets, all languages local model supports |
| Pro | **$10/mo monthly or $96/yr ($8/mo)** | Unlimited cloud words, Edit Mode, Styles, priority models, cross-device sync, priority support |
| Believer (lifetime) | **$199 one-time** | Pro cloud for 1 year, then local-forever + BYO-keys Pro features for life; early-adopter cap 5,000 seats |
| Team | **$8/user/mo annual ($10 monthly)**, 3+ seats | Pro + shared dictionary/snippets, admin console, usage analytics, centralized billing |
| Enterprise | Custom (target $15–18/user/mo at 100+ seats) | SSO/SAML + SCIM, enforced privacy policies, audit logs, DPA/MSA, dedicated support, self-host-inference option |

Student/edu: 50% off Pro. 14-day Pro trial, no card. Every price undercuts Wispr's equivalent ($15/$12; enterprise custom). (CANON §3.3.)

### §2.2 Rationale vs each competitor's price point

| Competitor (price, source in `01` §5) | Our counter | Logic |
|---|---|---|
| **Wispr Flow** $15/mo, $12 annual; free 2k words/wk | Pro $10/$8 annual; free = unlimited local + 4k cloud/wk | 33% under on both billing modes; free tier strictly dominates (2× their cloud words plus unmetered local). They cannot copy "unlimited free local" without an architecture rewrite — every free word costs them cloud COGS (INFERRED from cloud-only stack, CANON §2) |
| **Willow** $15/mo, $144/yr; Team $12/$10, 3-seat min | Same counters; Team $8 annual | Willow mirrors Wispr's pricing (https://willowvoice.com/pricing) so one price move answers both; Mac-only + cloud-only leaves W1/W3 untouched |
| **Aqua** $8/mo, $96/yr; free 1,000 words lifetime | Match annual $96, add local mode + Windows parity + MCP | Aqua set the $96 anchor; we match it and win on free tier (theirs is a demo) and offline. iOS $119/yr via App Store is their self-inflicted premium |
| **superwhisper** ~$8.49/mo, $84.99/yr; lifetime $249.99→~$849 | Believer $199 with a defined cloud year | Their 240% lifetime hike (https://weesperneonflow.ai/en/blog/2026-06-02-superwhisper-pricing-plans-lifetime-2026/) shows unbounded-liability lifetime pricing fails; ours bounds cloud liability to year 1, so $199 is durable |
| **VoiceInk** $25 one-time; **MacWhisper** €59; **BetterDictation** $39; **Voibe** $149 lifetime | Free local tier competes with their *paid* products | Our $0 local mode matches their whole value prop; Believer adds what they can't: a cloud-quality year + BYO-key Pro features |
| **Monologue** $15/mo ($10 early-bird, $100/yr) | Pro $10/$96 | Price-match their promo as our list price |
| **Typeless** $12/mo; free 8k words/wk | Pro $10; free unlimited local | Their generous meter still meters; ours doesn't ("no meter locally" beats "bigger meter," `01` §5.1) |
| **Handy** free MIT | Free local tier + OSS capture layer | Don't fight free — join it at the capture layer, sell polish/sync/cloud above it |
| **Dragon** $699 or ~$55/mo | Pro $96/yr | ~7× cheaper than Dragon Professional Anywhere for prosumer use; Dragon keeps regulated verticals until our HIPAA/SOC 2 land (`01` TBD 3) |
| **Apple/Windows built-ins** free | Free local tier | Never charge for what the OS gives away; charge for formatting quality, cross-app craft, and cloud. See §7 R4 |

### §2.3 Margin note (CANON §3.7 constants — all math uses these)

- Speech rate 150 words/min; median Pro user 25k words/mo (~167 min audio); P90 80k words/mo (~533 min).
- Cloud COGS per median Pro user: ASR 167 × $0.0077 ≈ **$1.29** + LLM ≈ **$0.25** (≈1.7M tokens at 4o-mini $0.15/$0.60 per M) ≈ **$1.54/mo**; P90 ≈ **$4.90/mo**; local users ≈ $0. Blended target COGS ≤ **$1.20/paying user**; **gross margin ≥ 85%**.
- Check: $8/mo annual Pro at $1.20 blended = 85.0% GM (the floor); $10 monthly = 88%. P90 users on monthly ($4.90/$10) still 51% — acceptable tail. Mitigation lever: route P90 batchable jobs to Groq whisper-large-v3-turbo at $0.04/hr (≈$0.36 for 533 min) per CANON §3.4 — INFERRED lever, not a promise.
- Pricing-page transparency play: publish the cost-structure post annually ("why $96/yr holds at ≥85% GM") — a fairness proof no competitor will match (INFERRED: none publishes COGS).

### §2.4 Believer tier mechanics — why it counters subscription fatigue

- **The structure:** $199 one-time = Pro cloud for 1 year, then local-forever + BYO-keys Pro features for life; cap 5,000 seats (CANON §3.3). Post-year-1 marginal cost ≈ $0 (local inference on user hardware; BYO keys bill the user's own provider).
- **Unit economics:** year-1 cloud COGS ≈ 12 × $1.54 ≈ **$18.48** median (P90 ≈ $58.80) → worst-case ≥70% contribution on $199. Full cap = **$995k** one-time cash — user-funded runway without dilution. Revenue recognition: split as 12-mo service + perpetual license, recognize accordingly (INFERRED treatment; confirm with accountants).
- **Why it lands:** complaint G4 is about *forever payments*, not price level ("They want to stop paying a subscription forever," https://www.getvoibe.com/blog/wispr-flow-alternatives/). One-time rivals ($25–149, `01` §5) prove willingness; none bundles a cloud-quality year. superwhisper's $249→$849 hike is our cautionary tale *and* our sales aid: cap + bounded cloud year means we never need a retroactive hike.
- **Guardrails:** one seat per account, non-transferable, 30-day refund, live seat counter, waves tied to launches (proposal: 1,000 at macOS GA, 1,000 at Windows GA, 1,000 at iOS, 2,000 reserve — TBD-DECISION 2), "Founding member" badge + private channel + roadmap votes.
- **Trust dependency:** the promise must survive us — because local mode + BYO keys + the OSS capture layer keep working even if the company doesn't, Believer is credible where a cloud-only lifetime wouldn't be (this is the §2.6 objection answer).
- **Honesty dependency:** Edit-Mode-over-BYO-keys must work fully offline post-year-1 — tracked as `01-feature-research.md` TBD 7 / `09-api-developer-platform.md`.

### §2.5 Student & referral programs (mirror Wispr's verified mechanics, with twists)

- **Wispr verified mechanics:** students 3 mo free + 50% off, cap-exempt (https://docs.wisprflow.ai/articles/1128761434-flow-discounts); referral = friend 30-day Pro trial, referrer 1 free month once friend dictates 2,000 words or upgrades; App Store/Enterprise subscribers excluded from earning (https://docs.wisprflow.ai/articles/6580281350-refer-and-earn-a-free-month-of-pro); affiliates via Dub (https://partners.dub.co/flow).
- **Sotto student/edu:** 50% off Pro (CANON §3.3 — no free-months add-on; our unlimited free local already covers broke-student mode, which is honest positioning). Verification: SheerID-class vendor or manual doc review; mirror their six categories (student/educator/non-profit/accessibility/military/senior). Twist: campus ambassador kit at 10 CS-heavy universities; ambassadors earn referral credits, not cash. Accessibility applicants: deeper-than-50% consideration — TBD-DECISION 3.
- **Sotto referral:** friend gets 30-day Pro trial (vs standard 14); referrer earns 1 free Pro month when friend dictates 2,000 *cloud* words or upgrades (same fraud threshold as Wispr's — proven). Twists: (a) annual/Believer referrers get $8 account credit instead of a month; (b) App Store subscribers **can** earn — Wispr's exclusion is a cited annoyance; (c) rewards auto-apply and are visible in Sotto Studio — their "referral rewards not honored" trust complaint (https://filipkonecny.com/2026/03/25/wispr-flow-ratings/) is cheap to never have. Cap 12 earned months/yr.
- **Affiliate:** Dub Partners like Wispr (precedent above): 25% of first-year revenue, 90-day cookie, no branded-keyword bidding, disclosure required.

### §2.6 Pricing objections & scripted answers (support + sales macros)

| Objection | Answer (grounded) |
|---|---|
| "How is unlimited free local sustainable?" | Local inference runs on your hardware — our marginal cost is ~$0 (CANON §3.7); we charge for cloud quality, sync, and Edit Mode |
| "What happens to Believer if you shut down?" | Local mode, BYO keys, and the open-source capture layer keep working without our servers — the lifetime part never depended on us (§2.4) |
| "Why $199 and not $99?" | $199 carries a real cloud year (~$18.5 median COGS) + lifetime support surface; $99 would force a superwhisper-style repricing later (their $249→$849 hike, §2.2) |
| "Will you raise prices on me later?" | Existing subscribers are grandfathered at their price; the cap-and-wave Believer design exists so we never reprice retroactively (pledge published on pricing page) |
| "Why is Edit Mode not free?" | Same gating as the market leader's Command Mode (https://docs.wisprflow.ai/articles/4816967992-how-to-use-command-mode) — it consumes premium LLM calls; local users can approximate via BYO keys |
| "Cheaper than Wispr — is it worse?" | Same-benchmark UIR published every release; judge the numbers, not the price (§1.2 copy rules) |
| "Do you have a team minimum?" | Yes, 3 seats (CANON §3.3); below that, two solo Pro subs cost the same as two Team seats — no penalty, just no admin console |
| "Student proof?" | Standard verification (ID/enrollment), mirroring the market norm (flow-discounts precedent); takes days, not weeks |

## §3 Launch sequence (adapted from Wispr's verified playbook)

### §3.0 The verified playbook we're adapting (research §C.3–C.4)

Wispr's sequence, all cited: (1) stacked same-48h launch — $12M funding press + Show HN with a Wozniak demo video + Vohra quote + HN-exclusive 33% promo code "HNLAUNCH" + PH launch hunted by Chris Messina → #1 Product of Day AND Week (https://news.ycombinator.com/item?id=41696153; https://www.producthunt.com/p/wisprflow/how-to-make-your-launch-go-viral-ama-w-ceo-of-wispr-flow); (2) word-of-mouth flywheel with ~20% free→paid and ~90% MoM organic growth in Jan–Feb 2025 (https://www.producthunt.com/p/wisprflow/how-wispr-flow-found-pmf-through-a-pivot); (3) re-launch every platform as fresh news — Windows PH launch hunted by PH's own CEO, founder AMA next day (PH AMA above); (4) growth loops before scale — referral, students, affiliates, team-trial resets (§2.5 sources); (5) persona + comparison SEO (https://wisprflow.ai/comparison/superwhisper-alternative); (6) celebrity case studies, loudest fan becomes investor (Bartlett — TechCrunch Nov 2025); (7) enterprise last, after consumer traction (125 enterprise signings/wk by late 2025, same TechCrunch).

We have no $12M funding hook. Substitute: **verifiable trust artifacts** — the open-source capture layer and a public benchmark — as the launch-day news. Channel discipline rule inherited intact: each channel is a distinct audience; no cross-begging for votes (PH AMA above).

### §3.1 S0 — Foundations (T-10 → T-1 weeks)

- Actions: trademark/domain clearance (CANON §1); recruit 500-user private beta from waitlist; founder runs 50 user conversations/wk (Wispr CEO practice, PH AMA); fix onboarding drop-offs — Wispr's retention save was guiding non-technical users to dictate inside *their most-used apps* (https://techcrunch.com/2025/11/20/as-its-voice-dectation-app-takes-off-wispr-secures-25m-from-notable-capital/); stand up status page + SLOs (W3 proof must predate launch); publish UIR benchmark methodology + open test set; brief 3 journalists under embargo (angle: "dictation without the surveillance tax").
- Assets: docs site; data-flow diagram; pricing page with live Believer seat counter; 90s demo video fronted by a respected engineer (their Wozniak-video analog); press kit; onboarding flow that launches the user's own top app first.
- Metrics: 2,000 waitlist signups; beta W4 retention ≥40%; UIR ≥50% on the benchmark set (target to beat: their "50–70% zero-edit" claim, Show HN above).

### §3.2 S1 — Open-source capture-layer launch: the trust/HN play (T-4 weeks)

- Actions: Show HN for `sotto-capture` — the keystroke/mic/AX/insertion code (CANON §3.2 D2) — *before* the product launch, so launch-day skeptics find receipts, not promises. README documents exactly what the layer can and cannot observe; the Apr 2026 teardown findings become our design-constraints appendix (https://wensenwu.com/thoughts/wispr-flow-investigation); invite third-party audits; accept issues/PRs from day one.
- Why this works on HN: the anti-Wispr genre reliably front-pages — FreeFlow 277 pts (https://news.ycombinator.com/item?id=47040375), "Wispr Flow raised $81M for this. I open-sourced it" (https://news.ycombinator.com/item?id=46103569), Handy at 23k stars (https://github.com/cjpais/Handy). We are the first *commercial* entrant to open the exact component those projects exist to distrust.
- Assets: repo (license TBD-DECISION 1: MIT vs Apache-2.0); engineering post "what a dictation app must touch — and what it must never touch."
- Metrics: HN front page; 1,000 GitHub stars in 30 days; +1,500 waitlist; ≥3 external issues/PRs (proof of real scrutiny).

### §3.3 S2 — macOS GA: the stacked launch day (T0, a Tuesday)

- Actions (same 48h, mirroring their stack minus funding): Show HN (product) + PH launch with a credible hunter + benchmark blog post + demo video + PH-exclusive promo; founder answers every HN/PH comment personally all day; Believer wave 1 (1,000 seats) opens with live counter; next-day founder AMA on PH (their Windows-launch meta-play).
- Promo mechanics: PH code `SOTTOHUNT` 20% off first year (their precedent: HNLAUNCH 33%, Show HN above; our depth TBD-DECISION 4). HN gets **no coupon** — extended 30-day trial link + the OSS repo instead (INFERRED: HN is discount-averse; receipts beat coupons).
- Assets: launch video ≤90s; UIR benchmark report vs Wispr/superwhisper/built-ins; "airplane test" clip (dictating mid-flight, W1+W3 in one shot); pricing page; press embargo lift at 09:00 PT.
- Metrics: PH top-3 of day; HN ≥300 pts (calibration: FreeFlow 277); 10k installs wk 1; install→activation ≥60%; ≥300 Believer seats wk 1; ≥2 press pickups.

### §3.4 S3 — Windows GA as a full re-launch (T+6 weeks, CANON §3.6)

- Actions: treat as a second product launch, not a changelog entry (Wispr precedent: Windows got its own PH launch hunted by PH CEO Rajiv Ayyangar + AMA — PH AMA above). Publish the **Windows parity checklist** (same features, same quality bar, same release day thereafter — D5) and keep it public forever; brief Windows-focused reviewers; seed r/Windows11 + Copilot+ angle (Fluid Dictation comparison, https://sacra.com/c/wispr/).
- Assets: Windows demo video; parity checklist page; signed MSI + winget manifest; comparison content targeting complaint G9 searchers ("best dictation for Windows").
- Metrics: PH top-5; Windows ≥30% of new installs within 60 days; parity checklist 100% green at GA; second news cycle (≥1 press pickup).

### §3.5 S4 — Growth loops on (T+8–12 weeks)

- Actions: referral program live (§2.5); student verification live; Dub affiliate program opens (their precedent https://partners.dub.co/flow); team-trial resets — every invited teammate gets a fresh 14-day Pro trial (mirror of their seat-expansion loop, https://wisprflow.ai/pricing FAQ); public Discord opens (superwhisper runs one; Wispr has none — research §C.3 NOT FOUND note).
- Assets: referral surface in Sotto Studio (visible reward ledger, §2.5 twist c); affiliate landing + terms; Discord with #benchmarks, #profiles-exchange (scriptable profiles are shareable artifacts, D6), #beta.
- Metrics: referral ≥15% of new installs by Q4; K-factor ≥0.15; 1,000 Discord members; ≥20 active affiliates.

### §3.6 S5 — iOS launch (P1 wave, T+1–2 quarters)

- Actions: third news cycle (their pattern: every platform = a launch, iOS got its own TechCrunch story — https://techcrunch.com/2025/06/03/wispr-flow-releases-ios-app-in-a-bid-to-make-dictation-feel-effortless/); TestFlight waitlist (5k) → App Store GA + PH #3; demo Live Sessions + Action Button flows; in-app review prompts gated on success moments (post-dictation, never post-error).
- Assets: iOS launch video; keyboard setup guide; App Store page A/B variants.
- Metrics: 20k iOS installs in first quarter; App Store rating ≥4.6 sustained (their weakness: 4.8 headline vs 4.14 recent — https://filipkonecny.com/2026/03/25/wispr-flow-ratings/); PH top-5.

### §3.7 S6 — Content moat build-out (continuous from T0)

- Actions: ship §4 pages at 2–3/wk; changelog-as-content with model-version notes (`01` A12); benchmark hub auto-updates per release; publish outage postmortems (W3 proof even when it hurts).
- Metrics: 30k organic sessions/mo by month 12; ≥10 comparison pages in SERP top-5 for their target query; ≥5 engineering posts with 100+ HN points lifetime.

### §3.8 S7 — Team GA, then Enterprise last (Y1 Q4 → Y2)

- Actions: Team tier GA — shared dictionary/snippets at $8/seat, deliberately undercutting Wispr's Enterprise-only re-gating (`01` §2.4); recruit 10 design-partner teams from Discord/referral graph; Enterprise (WorkOS SSO/SCIM, CANON §3.4) only after Team traction — mirrors Wispr's sequencing (§3.0 item 7); publish the enterprise price target band ($15–18/user/mo at 100+ seats, CANON §3.3) vs their custom-only quoting — transparency as a wedge.
- Assets: admin console; MDM artifacts (signed PKG/MSI, `01` T11); security page + DPA template; team case studies (operator-style, our version of their Clay/Bartlett engine — mechanism copied, copy original).
- Metrics: 100 teams by Y1 end; 3 enterprise design partners; security-questionnaire turnaround <5 days.

### §3.9 S8 — Android + Linux cycles (P2/P3, CANON §3.6)

- Actions: each platform is a fresh launch cycle (their Android launch was a TechCrunch story + unlimited-free acquisition promo — https://techcrunch.com/2026/02/23/wispr-flow-launches-an-android-app-for-ai-powered-dictation/); Linux launch is an HN-native event (Handy's 23k stars = demand proof, CANON §3.6). We do NOT copy their "unlimited free (limited time)" bait-style promo — our free tier is already unlimited locally, which is the cleaner story.
- Metrics: two more PH/HN cycles; Linux ≥5% of installs (INFERRED stretch); Android IME DAU tracked from day 1.

```text
Launch-day runbook (S2, all times PT):
00:01 PH live (hunter posts) · 06:00 Show HN + benchmark post · 06:30 X thread w/ airplane-test clip
07:00 waitlist email · 09:00 press embargo lifts · all day: founder replies on HN + PH (no cross-posting)
T+1 09:00 PH AMA · T+2 metrics recap post ("build in public" artifact)
UTM: utm_source ∈ {hn, ph, x, yt, reddit, nl:<name>, aff:<dub_id>}; utm_campaign ∈ {launch-macos, oss-capture, launch-windows, launch-ios, bench-<q>}
```

## §4 SEO / content moat (Wispr precedent: persona + comparison pages, §3.0 item 5)

### §4.1 Comparison pages (bottom-funnel; 12)

| # | Page | Target query | Angle |
|---|---|---|---|
| 1 | Sotto vs Wispr Flow | "wispr flow alternative" | Local mode, price, telemetry receipts (cited, factual) |
| 2 | Sotto vs superwhisper | "superwhisper alternative" | Cloud-grade polish + Windows parity + $199 vs $849 lifetime |
| 3 | Sotto vs Willow Voice | "willow voice review" | Same price as Wispr, same cloud-only gap |
| 4 | Sotto vs Aqua Voice | "aqua voice alternative" | Same $96 anchor; we add offline + Windows + MCP |
| 5 | Sotto vs VoiceInk | "voiceink vs" | "VoiceInk + a cloud year + Windows" positioning |
| 6 | Sotto vs MacWhisper | "macwhisper dictation" | Dictation-first vs transcription-first |
| 7 | Sotto vs Monologue | "monologue dictation review" | Utility pricing vs media-bundle pricing |
| 8 | Sotto vs Handy | "handy dictation app" | Honest: Handy free/raw; Sotto adds polish/sync/support; shared OSS ethos |
| 9 | Sotto vs Typeless | "typeless alternative" | Unmetered local vs generous meter |
| 10 | Sotto vs Dragon | "dragon naturallyspeaking alternative mac" | Modern cross-app dictation at 1/7 the price |
| 11 | Wispr Flow alternatives (roundup incl. rivals, honestly) | "wispr flow alternatives" | Rank-worthy neutrality; we appear with receipts |
| 12 | Best AI dictation apps (annual, benchmark-backed) | "best ai dictation app" | UIR methodology public; update yearly |

### §4.2 Complaint-keyword pages (6) — highest-intent traffic we can own

13. "Wispr Flow offline alternative" — G1; airplane-test video embedded.
14. "Dictation app that works offline" — generic G1 head term.
15. "Wispr Flow privacy — what the April 2026 teardown found" — G2; strictly cited summary + our data-flow diagram; no editorializing beyond sources.
16. "Dictation without a subscription: lifetime and open-source options" — G4; includes rivals, features Believer.
17. "Wispr Flow free limit explained (2,000 words/week) — and unmetered options" — G6.
18. "Wispr Flow not working? Reliability, status pages, and offline fallback" — G5; factual, links their status page and ours.

### §4.3 Persona pages (9; their nav precedent: developers/lawyers/students/sales/support/creators/accessibility/leaders — https://wisprflow.ai/pricing nav)

19. Dictation for developers (vibe coding, Cursor/Claude Code workflows — wedge audience). 20. For lawyers (privilege → local mode). 21. For doctors/clinicians (**gated on HIPAA BAA timing**, `01` TBD 3; until then only a "notes stay on device" general page). 22. For writers & journalists (source protection). 23. For students (50% off + unlimited local). 24. For accessibility/RSI users. 25. For sales teams. 26. For support teams. 27. For executives/founders.

### §4.4 Programmatic & editorial

- **Per-app pages (~50):** "Voice dictation for {X}" generated from the integration matrix (`01` §4); first 20: Cursor, VS Code, Claude Code, ChatGPT, Claude, Slack, Notion, Gmail, Obsidian, Linear, Warp, Windsurf, Discord, WhatsApp, Google Docs, Word, Outlook, iTerm2, Windows Terminal, JetBrains. Each: setup GIF, per-app profile YAML, style-class default.
- **Per-language pages (~30):** "Dictate in {X}" — first 12: Spanish, Hindi, German, French, Portuguese, Chinese, Korean, Japanese, Arabic, Italian, Dutch, Polish; each states local-model support honestly (Parakeet English-first vs whisper.cpp multilingual, CANON §3.4).
- **Benchmark hub:** live UIR + latency per release, downloadable dataset — the "invent the benchmark you win" move (their playbook, research §C.4 #2) done with public methodology.
- **Engineering blog:** insertion internals, local-ASR tuning notes, "why our capture layer is open source" — HN-recyclable trust content.
- **Transparency posts:** annual cost-structure post (§2.3); outage postmortems; changelog with model-version notes.

## §5 Channels

- **Hacker News.** Two planned Show HNs (S1 OSS, S2 product) + engineering posts. Mechanics: post 6:00–7:00am PT Tue–Thu; founder answers everything, including hostile threads; never solicit votes (channel-discipline lesson, §3.0). Expect "just use Handy" comments — the OSS capture layer is the disarm, and the honest Handy comparison page (§4.1 #8) is the link we *want* to share.
- **Product Hunt.** Credible hunter (their ladder: Chris Messina, then PH's own CEO — §3.0); assets: 90s video, 6 GIFs, founder first-comment with the pivot-free origin story; next-day AMA; PH-exclusive code. Note their escalation ceiling: PH's first-ever homepage takeover went to Wispr (~Apr 2026, https://www.linkedin.com/posts/wisprflow_product-hunt-has-never-done-a-takeover-before-activity-7449870332137476096-8vC4) — we won't outspend that; we out-receipt it.
- **X / dev influencers (vibe-coding angle).** The proven use case and audience: Karpathy — "I just talk to Composer with @superwhisperapp so I barely even touch the keyboard" (https://superwhisper.com). Seed 100 gifted Pro-annual seats to AI-tool builders/streamers (disclosure required); build-in-public thread series (UIR curves, latency charts, Believer counter); target Cursor/Claude Code communities. Convert the loudest fan into an advisor/angel — Wispr's Bartlett influencer→investor→amplifier loop (https://techcrunch.com/2025/11/20/as-its-voice-dectation-app-takes-off-wispr-secures-25m-from-notable-capital/).
- **YouTube reviewers.** Target channels that reviewed Wispr/superwhisper; provide benchmark kit + b-roll + affiliate code (25% first-year via Dub); never pay for verdicts — pay for production, require disclosure. Y1 target: 10 reviews ≥20k views (INFERRED).
- **Reddit — etiquette is the strategy.** Wispr's Oct 2024 r/macapps incident: a user posted network-traffic evidence and "Wispr's first response was to ban him" (recap: https://www.eesel.ai/blog/wispr-flow-review; thread: https://www.reddit.com/r/macapps/comments/1fulspc/a_fair_warning_about_the_app_wispr_flow_voice/) — that community remembers, and it now boosts VoiceInk in every roundup (`01` §5). Rules: flaired founder account; disclosure in every comment; r/macapps gets ship-notes and answered questions, never launch hype; r/LocalLLaMA gets the BYO-Ollama/local-model deep dive (perfect-fit audience); r/Windows11 + r/productivity post-S3; reply in alternatives threads only when Sotto is named or mods invite; never DM-spam, never astroturf.
- **Newsletter sponsorships.** Dev/AI newsletters (TLDR, Ben's Bites, Pragmatic Engineer class — INFERRED picks) with the airplane-test creative. Context: a PSA warning "Lenny's Newsletter fans" off Wispr circulated on LinkedIn (https://www.linkedin.com/posts/nathan-grzesiek_psa-for-lennys-newsletter-fans-if-activity-7361833247258890240-RhNl) — newsletter audiences already carry the distrust our W1 answers. Avoid Every properties (they own competitor Monologue, `01` §5). Test $3–5k placements; kill any placement with CAC >2× blended target (§6).
- **Affiliate.** Dub Partners program (Wispr precedent https://partners.dub.co/flow); terms in §2.5.
- **Community.** Public Discord from S4 (gap vs Wispr, parity with superwhisper); profiles-exchange channel turns D6 scriptable profiles into user-generated content.
- **Paid ads.** None at launch (no evidence Wispr grew on paid — research §C.3 NOT FOUND); from month 6, ≤$10k/mo experiments on §4.2 complaint keywords only; hard CAC cap in §6. TBD-DECISION 6.

### §5.1 Channel budgets & expectations (Y1, INFERRED plan numbers)

| Channel | Y1 budget | Expected contribution | Kill/scale criterion |
|---|---|---|---|
| HN + PH launches | ~$0 (time + video production $8k) | 25–30k installs across 4 cycles | n/a — always-on motions |
| X seeding (100 gifted seats) | ≈$1k COGS equivalent | 10k installs, 3+ anchor threads | Scale if ≥2 threads >500k views |
| YouTube (production grants + affiliate) | $20k | 15k installs | Kill grants if CPI >$3 |
| Newsletters | $25k tests | 8k installs | Kill placement if CAC >$70/paying |
| Reddit (organic only) | $0 | 5k installs + durable SERP presence | Never paid, ever |
| Affiliate (Dub, 25% rev-share) | Variable (~$7k at 300 conversions) | 300 paying | Fraud review monthly |
| Paid search experiments (mo 6+) | ≤$60k cap | 500 paying max | Pause if CAC >$50/paying |
| Community/Discord | $5k (moderation tools, swag) | Retention + UGC profiles | n/a |

## §6 KPIs per funnel stage (Y1 targets consistent with CANON §3.7: 100k installs, 30k WAU, 3,000 paying; Y2: 500k / 120k WAU / 25,000 paying)

| Funnel stage | Metric | Y1 target | Benchmark / basis |
|---|---|---|---|
| Awareness | Site sessions/mo; HN/PH outcomes | 60k/mo by mo 12; 2 HN front pages, 2 PH top-5 | FreeFlow 277 pts; Wispr PH #1 day+week (§3.0) |
| Acquisition | Installs (cumulative) | **100,000** (INFERRED split: 60k macOS / 30k Windows / 10k iOS) | CANON §3.7 |
| Activation | % installs completing first dictation in session 1; % reaching 20 dictations in wk 1 | ≥60%; ≥35% | Wispr's onboarding fix = guide users into their own apps (§3.1) |
| Habit | WAU; median dictations/day (actives); UIR | **30,000 WAU**; ≥15/day; UIR ≥55% | CANON §3.7; Wispr early users ~100 dictations/day (https://www.producthunt.com/p/wisprflow/how-wispr-flow-found-pmf-through-a-pivot); their zero-edit claim 50–70% (Show HN) |
| Monetization | Paying users; trial→paid; install→paid | **3,000 paying**; ≥15%; ≥3% | CANON §3.7; Wispr claimed ~20% free→paid at PMF (PH PMF thread) — we assume worse: our free tier is deliberately more generous |
| Believer | Seats sold (of 5,000 cap) | 1,500 (INFERRED pacing per §2.4 waves) | §2.4 |
| Retention | Paid 12-mo retention; free W4 retention | ≥60%; ≥25% | Wispr claims ~70% 12-mo (CANON §2) — we target under it honestly |
| Referral | % installs via referral; K-factor | ≥15% by Q4; ≥0.15 | Loop mechanics §2.5 |
| North star | Words dictated/mo (all users) | ≥150M/mo at Y1 exit (INFERRED) | Proportional sanity check vs Wispr's 1B words/mo at 2.5M downloads (CANON §2) |

**CAC/LTV sketch (INFERRED, uses CANON §3.7 constants).** Blended paying ARPU ≈ $8.30/mo (mix: 60% annual Pro $8, 25% monthly $10, 15% Team $8; student discounts ≈ −5%). GM ≥85% (CANON). Blended churn ≈ 3.5%/mo-equivalent → ~26-month mean paying lifetime → **LTV ≈ $8.30 × 26 × 0.85 ≈ $183**. CAC: organic/referral ≈ $0 marginal; affiliate ≈ $24 (25% of first-year $96); paid experiments capped at $50/paying; **blended CAC target ≤ $35 → LTV:CAC ≥ 5:1, payback ≤ 5 months**. Y1 revenue sketch: exit ARR ≈ $290–320k (3,000 paying at blended ~$8.3/mo) + Believer cash ≈ $300k (1,500 × $199). Plan numbers, not commitments.

### §6.1 Instrumentation (privacy-consistent measurement)

| Event | Key properties | Note |
|---|---|---|
| `install_completed` | platform, version, utm_* | First-party only |
| `first_dictation` | mode (local/cloud), app_class | app *class*, never app name/URL — anti-teardown stance (G2) |
| `dictation_inserted` | mode, latency_ms, uir_edited (bool) | Powers UIR + latency dashboards |
| `trial_started` / `subscribed` / `churned` | tier, billing_period | Stripe-sourced |
| `referral_sent` / `referral_converted` | — | Reward ledger visible to user (§2.5) |
| `believer_purchased` | wave | Seat counter feed |

Telemetry is opt-out, content-free, and aggregate — no transcript text, no app names, no URLs ever leave the device (D2; enforcement spec in `08-security-privacy.md`). This constraint is itself marketing: publish the full event schema on the trust page.

### §6.2 Quarterly GTM calendar (Y1, INFERRED pacing)

| Quarter | Motions | Cumulative installs / paying |
|---|---|---|
| Q1 | S0 + S1 (OSS Show HN) + S2 (macOS GA) + Believer wave 1 | 15k / 400 |
| Q2 | S3 (Windows re-launch) + S4 (loops on) + 12 SEO pages live | 40k / 1,100 |
| Q3 | S5 (iOS) + benchmark v2 vs Wispr/superwhisper + Discord 1k | 70k / 2,000 |
| Q4 | S7 (Team GA) + enterprise design partners + annual report + Believer wave 3 | 100k / 3,000 |

## §7 Competitive-response plan

Standing tripwires (owner: growth eng; runbook in `10-roadmap.md`): automated weekly diffs of wisprflow.ai/pricing, /whats-new, api-docs.wisprflow.ai; HN keyword alerts (wispr, superwhisper, dictation); App Store review-velocity tracker; competitor changelog scrapers.

| Scenario | Early signals | Likelihood (INFERRED) | Our response | Pre-built assets |
|---|---|---|---|---|
| **R1: Wispr ships offline/local mode** | On-device ML job posts; "local beta" changelog entries | Medium — architecture + metered-free-tier economics resist it (cloud-only per https://wisprflow.ai/data-controls; CANON §2) | Within 48h: local-vs-local UIR benchmark (we'll have quarters of on-device tuning); shift weight W1→"provable" — they can't open-source their capture layer or erase the Apr 2026 teardown + Delve fake-audit record (https://wensenwu.com/thoughts/wispr-flow-investigation; https://wisprflow.ai/post/new-independent-audit); push BYO-keys | "Local is an architecture, not a toggle" post; benchmark harness ready |
| **R2: Wispr cuts price / expands free tier** | Pricing-page diff; promo blitz | Low-medium — a ~$2B valuation needs ARR expansion, not contraction (https://www.bloomberg.com/news/articles/2026-05-12/ai-dictation-startup-wispr-in-funding-talks-at-2-billion-value, close unconfirmed — `01` §9) | Hold CANON §3.3 (already 33% under); never race to zero on cloud; amplify $0 unlimited local (their free words carry COGS, ours don't); publish grandfathering pledge; accelerate current Believer wave | Price-comparison page auto-updates from sources |
| **R3: Wispr opens API / ships MCP** | api-docs changes; MCP registry listing | Medium-high — dev demand is loud; theirs is approval-gated today (https://api-docs.wisprflow.ai, CANON §2) | We're the incumbent in openness by then: OSS SDK + integration bounties ($200/integration); undercut per-token; our **local API endpoint works offline** — structurally unmatchable for a cloud-only vendor; publish side-by-side API comparison | `09-api-developer-platform.md` quickstarts; bounty program page |
| **R4: Apple SpeechAnalyzer / Windows Fluid Dictation commoditize basic dictation** | OS-beta quality jumps each WWDC/Build (https://techcrunch.com/2026/06/09/wwdc-2026-everything-announced-on-siri-ai-os-27-apple-intelligence-and-more/; Sacra: built-ins are the "biggest commoditization threat," https://sacra.com/c/wispr/) | High directionally; pace unknown | Adopt, don't fight: plug OS engines in as additional free local providers via the abstracted provider interface (CANON §3.4) — commoditized ASR **cuts our COGS and raises our free tier's floor**; moat shifts to formatting quality (UIR), insertion craft, dictionary/profiles, cross-platform sameness (Apple ships nothing on Windows), MCP/workflows. Asymmetry: Wispr's paid delta shrinks while their cloud COGS stays | Provider adapters for SpeechAnalyzer + Windows Speech; benchmark page "built-ins vs Sotto local vs Sotto cloud" |
| **R5: superwhisper re-cuts lifetime (~$249) or lands Windows polish** | Pricing page; Windows review wave | Medium | Believer still cheaper with a defined cloud year; their hike history is durable trust ammo (§2.2); compete on Windows parity checklist + MCP | Comparison page #2 refresh kit |
| **R6: OSS (Handy et al.) adds LLM polish** | GitHub activity, HN launches | Medium-high | Embrace: contribute to shared components; our capture layer is already OSS; sell finish, mobile, sync, support; BYO-keys Pro converts OSS power users | Honest Handy page (§4.1 #8) already positions this |
| **R7: Willow/Aqua raise big and copy the local wedge** | Funding press | Low-medium | Both are cloud-only with model sunk costs (Aqua's own "Avalon," https://aquavoice.com/); our receipts (OSS repo age, benchmark history, status history) prove priority | "Who shipped what, when" timeline page |

Response guardrails: every competitive claim carries a URL; no FUD beyond documented incidents; never disparage users of rival tools; if Wispr fixes something we cite, update the page within one week — stale attacks burn trust (G10 lesson, `01` §6). We never run the play they got burned by: no review gating, no community bans, no undisclosed telemetry — the contrast *is* the campaign.

## §8 Brand & legal hygiene (CANON §1)

- "Sotto" pending trademark/domain search — TBD-DECISION 5; candidate fallbacks must not resemble "Wispr" (explicitly never "Wisper" — confusingly similar, CANON §1).
- Never use "Wispr," "Flow Bar," "Flow Hub," or their marketing copy for our product; our surfaces are Pill / Sotto Studio / Edit Mode / Quiet Mode / Live Sessions.
- Facts about Wispr in marketing = cited competitive research; no reproduced screenshots; review quotes ≤25 words with attribution (CANON §4).
- Every wedge claim maps to a §1.3 proof asset that must be live before the claim ships; benchmark methodology public before any benchmark claim.
- Case studies use our own customers with written consent; endorsement mechanics may mirror Wispr's (operator case studies, §3.0 item 6) but all copy is original.

## TBD-DECISIONs (this doc)

1. **Capture-layer OSS license** — MIT (max adoption) vs Apache-2.0 (patent grant). Blocks S1.
2. **Believer wave schedule** — 1,000 / 1,000 / 1,000 / 2,000 proposal vs single drop; interacts with §6.2 pacing.
3. **Accessibility discount depth** — 50% (parity with student) vs free 12 months.
4. **Launch promo depth** — PH 20% first-year vs Wispr-style 33%; confirm HN no-coupon stance.
5. **Name clearance** — trademark/domain search outcome for "Sotto" (CANON §1 requirement).
6. **Paid-ads ceiling** — $10k/mo experiments from month 6: confirm, or defer all paid to Y2.
7. **Doctor-persona page timing** — gated on HIPAA BAA decision (`01-feature-research.md` TBD 3).
