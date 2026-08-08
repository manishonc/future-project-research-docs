# 05 — Design Doc: Tokens, IA, Screens, Components, Accessibility

Purpose: the complete visual/interaction spec for Sotto — design thesis, full token set (typography/color/geometry/motion), information architecture, every key screen, component stack, and WCAG 2.2 AA requirements. Platform API details live in `06-client-app-specs.md`; feature behavior in `07`+; pricing logic per CANON §3.3.

## 1. Design thesis: precision instrument, not quiet luxury

**What Wispr is.** Their 2025 rebrand is explicitly light-first, "quiet luxury and editorial" — Figtree sans + an editorial serif (EB Garamond 400 per third-party extraction), "soft neutrals and thoughtful contrast," subtle **green** CTAs ("calm vitality, not urgency"), "gentle curves, generous spacing, soft corners," slow fades — "less SaaS dashboard, more editorial Sunday" (https://wisprflow.ai/rebrand; serif/weight extraction: https://styles.refero.design/style/ac53825c-1e06-4ae0-8489-cace5c5e0339). Their desktop Hub ships light-mode surfaces with a dark pill and dark iOS keyboard (screenshots: https://www.podfeet.com/blog/2026/03/wispr-flow-scott-willsey/); no official full dark mode for the Hub was found (research-design §A7).

**What Sotto is.** A **dark-first precision instrument** in the Linear/Raycast lineage — near-black surfaces separated by hairline borders, one functional accent, compact type, zero decorative flourish (Linear ramp/hairline conventions: https://styles.refero.design/style/90ce5883-bb24-4466-93f7-801cd617b0d1; Raycast "midnight command center" positioning: same page, Similar Brands). A **complete light theme ships day 1** (generated from the same token architecture, not an afterthought — Linear's 3-variable LCH theme system is the model: https://linear.app/now/how-we-redesigned-the-linear-ui).

**Why.** Our wedge is developers and power users (CANON §3.2 #6): the people living in VS Code, Cursor, iTerm2, Linear, Raycast — dark-first environments. A tool that floats above your editor all day should look like it belongs next to the editor, not like a lifestyle magazine. Dark-first also makes the always-on Pill visually quieter on dark desktops (the majority for our segment — INFERRED) and makes our "instrument, not companion" trust posture legible: gauges, logs, and an egress inspector read naturally in an instrument aesthetic.

**Brand independence (hard rules, per CANON §1).** Never Figtree, never EB Garamond or any editorial serif in product UI, never green primary CTAs, never "Flow"-adjacent naming, no copied UI copy or reproduced screenshots. Facts about their UI appear only as cited competitive research. "Sotto" is a working title — trademark/domain search required before launch.

## 2. Design tokens

Single source: `packages/tokens/tokens.json` → build (Style Dictionary) → `tokens.css` (Tailwind v4 `@theme` variables), `SottoTokens.swift`, `Tokens.kt`, `tokens.h`. No hand-copied values anywhere (see §5 and `06-client-app-specs.md` §1).

### 2.1 Typography

- **UI face: Inter Variable** — the Linear precedent for dense product UI (extraction: https://styles.refero.design/style/90ce5883-bb24-4466-93f7-801cd617b0d1; Inter on linear.app corroborated by https://typ.io/s/2jmp). Bundled with the app (SIL OFL 1.1) so Studio, Pill, and installers render identically across OSes.
- **OpenType features (everywhere):** `font-feature-settings: "cv01" on, "ss03" on, "zero" on` (alternate digits/glyphs + slashed zero — Linear's exact set, same extraction). `font-variant-numeric: tabular-nums` on all stat/timer/latency readouts.
- **Weights:** 400 (text), **510** (medium UI/labels), **590** (headings/emphasis) — variable-axis decimals; **no 700+ anywhere in chrome** (Linear "deliberately avoids heavy display weights," same extraction). Marketing site may go heavier; product never.
- **Tracking:** −0.011em at 13–16px UI text; −0.012em at 18–20px; **−0.022em at ≥24px display**; 0 at 11–12px (adapted from Linear's measured ladder, same extraction).
- **Mono: Geist Mono** — chosen over Berkeley Mono. Geist Mono is open source (SIL OFL 1.1, free; https://vercel.com/font, https://github.com/vercel/geist-font) so we can bundle it in the Studio app, the OSS capture-layer repos, and docs without per-seat cost. Berkeley Mono is the Linear precedent (same refero extraction) but is a paid commercial license (price not in research — NOT FOUND); licensing friction inside open-source repos disqualifies it. Mono is used only for: shortcuts/kbd, IDs, model names, latency readouts, egress-log values (Linear's "technical metadata only" discipline).

Type scale (`--text-*`; rem-based, px shown at 1rem=16px):

| Token | Size/Line | Tracking | Weight | Usage |
|---|---|---|---|---|
| text-11 | 11/16 | 0 | 510 | micro-meta, badges, Pill hint text |
| text-12 | 12/16 | 0 | 400 | captions, timestamps; mono-12 for kbd/IDs |
| text-13 | 13/20 | −0.011em | 400 | sidebar items, table meta, dense lists |
| text-14 | 14/20 | −0.011em | 400/510 | **default UI**: buttons, inputs, menus, cells |
| text-15 | 15/22 | −0.011em | 400 | settings body, descriptions |
| text-16 | 16/24 | −0.011em | 400 | long-form reading (transcripts in History) |
| text-18 | 18/26 | −0.012em | 510 | card titles, H3 |
| text-20 | 20/28 | −0.012em | 510 | section headings, H2 |
| text-24 | 24/32 | −0.022em | 590 | page titles, H1 |
| text-28 | 28/34 | −0.022em | 590 | stat numerals (tabular) |
| text-32 | 32/38 | −0.022em | 590 | onboarding/paywall display |

Body default in Studio = text-15/400; core chrome sits at 13–14px (Linear's 13–15px band, same extraction). Pill uses text-12/510 (hint) and text-14/510 (expanded controls).

### 2.2 Color — OKLCH, dark-first, one accent

OKLCH is the 2025-26 default (Tailwind v4's entire palette is OKLCH theme variables: https://tailwindcss.com/docs/colors; shadcn/ui tokens are OKLCH `x`/`x-foreground` pairs: https://ui.shadcn.com/docs/theming). Our dark neutrals adopt the **shadcn dark defaults lineage** (`--background: oklch(0.145 0 0)`, white-alpha hairline borders — same theming page); accent and states are ours. All ratios below were **computed (OKLab→linear-sRGB→WCAG relative luminance), gamut-clipped values where marked ~ (P3-edge chroma, browser-mapped to sRGB); CI re-verifies on every token change** (script in `packages/tokens/verify-contrast`).

**Dark theme (default):**

| Token | Value | Role | Contrast |
|---|---|---|---|
| --bg | oklch(0.145 0 0) | app canvas (shadcn dark default, cite above) | — |
| --bg-sunken | oklch(0.125 0 0) | sidebar/titlebar well | — |
| --card | oklch(0.205 0 0) | cards, popover base (shadcn dark card) | — |
| --hover | oklch(0.269 0 0) | hover/active surfaces (shadcn dark muted) | — |
| --border | oklch(1 0 0 / 10%) | hairline (shadcn dark border) | decorative |
| --border-strong | oklch(1 0 0 / 15%) | inputs, focused hairlines (shadcn dark input) | — |
| --fg | oklch(0.985 0 0) | primary text | 18.96:1 on bg; 17.16:1 on card |
| --fg-secondary | oklch(0.85 0 0) | secondary text | 12.52:1 on bg |
| --muted-fg | oklch(0.708 0 0) | meta text (shadcn dark muted-fg) | 7.63:1 bg; 6.91:1 card; 5.83:1 hover |

**Light theme (full, day-1):** --bg oklch(1 0 0); --bg-sunken oklch(0.985 0 0); --card oklch(1 0 0) + border; --muted oklch(0.97 0 0); --hover oklch(0.955 0 0); --border oklch(0.922 0 0); --border-strong oklch(0.87 0 0); --fg oklch(0.145 0 0) (19.79:1); --fg-secondary oklch(0.37 0 0); **--muted-fg oklch(0.54 0 0)** — deliberate deviation from shadcn's 0.556, which measures 4.34:1 on the 0.97 muted surface; ours = 5.06:1 on white, 4.64:1 on muted (verified). Neutral base values otherwise per https://ui.shadcn.com/docs/theming.

**Accent — "Sotto Violet" (one chromatic action color per view, Linear's single-accent discipline, cite above).** Electric violet: not Wispr's green (https://wisprflow.ai/rebrand), not Linear's acid lime, distinct from Wispr's inferred indigo `#4E5FFD` video-brand color (research-design §A7). Base adapted from Tailwind v4 violet ramp (https://tailwindcss.com/docs/colors), then tuned for verified AA:

| Token | Value | Role | Contrast (verified) |
|---|---|---|---|
| --accent | oklch(0.606 0.25 292.7) | brand reference, waveform, selection tint, focus ring (dark) | 4.50:1~ on --bg (≥3:1 non-text ✓) |
| --accent-solid | oklch(0.541 0.281 293.0) | filled buttons/CTAs, both themes | white text 5.88:1 ✓; 5.88:1 vs white canvas |
| --accent-solid-hover | oklch(0.586 0.26 292.9) | +lightness hover (lightness-only shifts, Linear/L-shift convention per research-design §B2 synthesis) | white text 4.81:1~ ✓ |
| --accent-solid-active | oklch(0.50 0.26 292.7) | pressed | white text 6.93:1 ✓ |
| --accent-text (dark) | oklch(0.75 0.14 292.7) | violet text/icons on dark | 8.54:1 bg; 7.73:1 card ✓ |
| --accent-text (light) | oklch(0.50 0.26 292.7) | violet text/links on light | 6.93:1 on white ✓ |
| --accent-muted | oklch(0.606 0.25 292.7 / 12%) | selected rows, active nav wash | decorative |

On-accent foreground is always oklch(1 0 0). Raw --accent is never used for body text on dark (4.50:1 is at the AA boundary before gamut mapping) — text uses --accent-text.

**Semantic tokens** (each has `-text-dark` / `-text-light` variants; fills pair with white):

| Role | Dark text (on --bg) | Light text (on white) |
|---|---|---|
| success | oklch(0.792 0.209 151.7) — 11.15:1 | oklch(0.527 0.154 150.1) — 4.94:1~ |
| warning | oklch(0.828 0.189 84.4) — 11.52:1~ | oklch(0.55 0.16 60.0) — 5.07:1~ |
| danger | oklch(0.704 0.191 22.2) — 6.84:1~ (shadcn dark destructive) | oklch(0.577 0.245 27.3) — 4.76:1~ (shadcn light destructive) |
| info | oklch(0.707 0.165 254.6) — 7.51:1~ | oklch(0.546 0.245 262.9) — 5.26:1 (Tailwind blue-600) |

**Recording-state colors** (Pill surface `--pill-bg: oklch(0.17 0 0 / 0.92)` over system vibrancy, identical in both themes; 1.4.11 non-text minimum 3:1 vs pill bg — all verified; state is never conveyed by hue alone, see §6):

| State | Token | Value | vs pill bg |
|---|---|---|---|
| idle | --state-idle | oklch(0.708 0 0) dot/dotted baseline | 7.37:1 |
| listening | --state-listening | --accent waveform bars | 4.34:1~ |
| processing | --state-processing | oklch(0.85 0 0) achromatic shimmer | 12.09:1 |
| inserted | --state-inserted | oklch(0.792 0.209 151.7) flash | 10.77:1 |
| error | --state-error | oklch(0.704 0.191 22.2) | 6.61:1~ |

Color-coded status precedent: superwhisper's yellow/blue/green status dot (https://superwhisper.com/docs/get-started/interface-rec-window); we keep chroma discipline instead — violet while active, semantic green/red only as outcome flashes.

### 2.3 Geometry

- **Spacing:** 4px base unit; ladder 4/8/12/16/20/24/32/40/48/64/96. Working rhythm: 8px element gap, 12px compact padding, 16px default padding, 24px card padding, 96px section gap (Linear's measured rhythm: https://styles.refero.design/style/90ce5883-bb24-4466-93f7-801cd617b0d1; Tailwind 0.25rem base: https://tailwindcss.com/docs/padding).
- **Radius scale:** `--radius-2` badges/kbd chips · `--radius-4` menu items, small controls · `--radius-6` buttons/inputs (Linear buttons 6px; Raycast ~6px, same extraction) · `--radius-10` cards/popovers (shadcn default `--radius: 0.625rem`: https://ui.shadcn.com/docs/theming) · `--radius-16` modals/sheets only (Linear guidance: no 16px+ radii on cards, same extraction) · `--radius-full` Pill, avatars, toggles.
- **Hairline borders over shadows (Linear pattern):** in-canvas separation = surface-step progression + 1px (0.5px on 2x displays) borders; "do not use shadows to separate cards from the canvas" (refero Linear extraction, cite above). Dark borders are white-alpha (shadcn dark, cite above); light borders are the 0.922 neutral.
- **Elevation — exactly 3 shadow tokens, overlays only** (adapted from Linear's measured stack, same extraction):
  - `--shadow-1` tooltips/dropdowns: `0 2px 4px oklch(0 0 0 / 0.4)` + hairline border
  - `--shadow-2` popovers/quick-pickers: `0 4px 12px oklch(0 0 0 / 0.5)` + hairline
  - `--shadow-3` modals + expanded Pill: `0 4px 32px oklch(0.09 0 0 / 0.6)` + hairline
  Light theme halves alpha (0.12/0.16/0.24 — INFERRED: no measured light-theme source; tuned visually).

### 2.4 Motion

Durations/easing per Emil Kowalski's engineering guidance (UI "usually shorter than 300ms"; snappy ~200ms ease-out; hover near-instant — https://emilkowal.ski/ui/great-animations, https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md):

- Tokens: `--dur-1: 120ms` (press/toggle feedback) · `--dur-2: 160ms` (menus, chips, list ops) · `--dur-3: 200ms` (popovers, Pill hover expand) · `--dur-4: 260ms` (modals, page cross-fade). **Hard ceiling 300ms.** Hover-in ≤50ms; hover-out 120ms.
- Easing: `--ease-out: cubic-bezier(0.16, 1, 0.3, 1)` for entrances/user-initiated changes; `--ease-in-out: cubic-bezier(0.65, 0, 0.35, 1)` for on-screen moves; never ease-in (same sources).
- **Performance rule: transform + opacity only** — never width/height/top/left/margin (same SKILL.md; mirrored in https://github.com/vercel-labs/open-agents/blob/main/.agents/skills/web-animation-design/SKILL.md). Pill waveform renders natively (§5), not via CSS.
- **Springs for Pill state changes** (gesture-driven/interruptible motion, same sources): idle↔listening↔processing morphs use a critically-snappy spring — SwiftUI `.spring(response: 0.32, dampingFraction: 0.85)`; Windows/JS equivalent stiffness 320 / damping 30 / mass 1. State morphs are interruptible mid-flight (hotkey release during expand must not queue).
- **prefers-reduced-motion (full spec):** movement/scale replaced by ≤120ms opacity crossfade, never feedback removal (practice per the same skills; WCAG 2.3.3 is the AAA hook — research-design §B4). Concretely: Pill state morphs → instant size change + crossfade; waveform keeps amplitude bars (informational) but drops springy bounce and pulse glow; processing shimmer → static three-dot indicator at 1 fps step; inserted/error flashes → 500ms steady color, no scale pop; Studio page transitions → none; toasts appear/disappear via opacity. OS detection: `prefers-reduced-motion`, `NSWorkspace.accessibilityDisplayShouldReduceMotion`, `UIAccessibility.isReduceMotionEnabled`, Android `ANIMATOR_DURATION_SCALE`.

### 2.5 Canonical token block (generated — do not hand-edit)

Emitted by `packages/tokens` into Tailwind v4's CSS-first `@theme` (https://ui.shadcn.com/docs/theming, https://tailwindcss.com/docs/colors). Abridged to the tokens defined above; Swift/Kotlin/C++ outputs carry identical names.

```css
@theme {
  /* type */
  --font-sans: "Inter Variable", system-ui, sans-serif;
  --font-mono: "Geist Mono", ui-monospace, monospace;
  --font-features: "cv01" on, "ss03" on, "zero" on;
  --text-11: 0.6875rem; --text-11--line-height: 1rem;    --text-11--letter-spacing: 0;
  --text-12: 0.75rem;   --text-12--line-height: 1rem;    --text-12--letter-spacing: 0;
  --text-13: 0.8125rem; --text-13--line-height: 1.25rem; --text-13--letter-spacing: -0.011em;
  --text-14: 0.875rem;  --text-14--line-height: 1.25rem; --text-14--letter-spacing: -0.011em;
  --text-15: 0.9375rem; --text-15--line-height: 1.375rem;--text-15--letter-spacing: -0.011em;
  --text-16: 1rem;      --text-16--line-height: 1.5rem;  --text-16--letter-spacing: -0.011em;
  --text-18: 1.125rem;  --text-18--line-height: 1.625rem;--text-18--letter-spacing: -0.012em;
  --text-20: 1.25rem;   --text-20--line-height: 1.75rem; --text-20--letter-spacing: -0.012em;
  --text-24: 1.5rem;    --text-24--line-height: 2rem;    --text-24--letter-spacing: -0.022em;
  --text-28: 1.75rem;   --text-28--line-height: 2.125rem;--text-28--letter-spacing: -0.022em;
  --text-32: 2rem;      --text-32--line-height: 2.375rem;--text-32--letter-spacing: -0.022em;
  --font-weight-regular: 400; --font-weight-medium: 510; --font-weight-semibold: 590;

  /* geometry */
  --spacing: 0.25rem;                       /* 4px base unit */
  --radius-2: 2px; --radius-4: 4px; --radius-6: 6px;
  --radius-10: 10px; --radius-16: 16px; --radius-full: 9999px;
  --shadow-1: 0 2px 4px oklch(0 0 0 / 0.4);
  --shadow-2: 0 4px 12px oklch(0 0 0 / 0.5);
  --shadow-3: 0 4px 32px oklch(0.09 0 0 / 0.6);

  /* motion */
  --dur-1: 120ms; --dur-2: 160ms; --dur-3: 200ms; --dur-4: 260ms;
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
}

:root, [data-theme="dark"] {
  --bg: oklch(0.145 0 0);           --bg-sunken: oklch(0.125 0 0);
  --card: oklch(0.205 0 0);         --hover: oklch(0.269 0 0);
  --border: oklch(1 0 0 / 10%);     --border-strong: oklch(1 0 0 / 15%);
  --fg: oklch(0.985 0 0);           --fg-secondary: oklch(0.85 0 0);
  --muted-fg: oklch(0.708 0 0);
  --accent: oklch(0.606 0.25 292.7);
  --accent-solid: oklch(0.541 0.281 293.0);
  --accent-solid-hover: oklch(0.586 0.26 292.9);
  --accent-solid-active: oklch(0.50 0.26 292.7);
  --accent-text: oklch(0.75 0.14 292.7);
  --accent-muted: oklch(0.606 0.25 292.7 / 12%);
  --on-accent: oklch(1 0 0);
  --success-text: oklch(0.792 0.209 151.7); --warning-text: oklch(0.828 0.189 84.4);
  --danger-text: oklch(0.704 0.191 22.2);   --info-text: oklch(0.707 0.165 254.6);
  --focus-ring: var(--accent);
}

[data-theme="light"] {
  --bg: oklch(1 0 0);               --bg-sunken: oklch(0.985 0 0);
  --card: oklch(1 0 0);             --hover: oklch(0.955 0 0);
  --muted: oklch(0.97 0 0);
  --border: oklch(0.922 0 0);       --border-strong: oklch(0.87 0 0);
  --fg: oklch(0.145 0 0);           --fg-secondary: oklch(0.37 0 0);
  --muted-fg: oklch(0.54 0 0);      /* deviation from shadcn 0.556 — see §2.2 */
  --accent-text: oklch(0.50 0.26 292.7);
  --success-text: oklch(0.527 0.154 150.1); --warning-text: oklch(0.55 0.16 60.0);
  --danger-text: oklch(0.577 0.245 27.3);   --info-text: oklch(0.546 0.245 262.9);
  --focus-ring: var(--accent-solid);
}

/* Pill (native layer mirrors these constants via SottoTokens.swift / tokens.h) */
:root {
  --pill-bg: oklch(0.17 0 0 / 0.92);
  --state-idle: oklch(0.708 0 0);       --state-listening: var(--accent);
  --state-processing: oklch(0.85 0 0);  --state-inserted: oklch(0.792 0.209 151.7);
  --state-error: oklch(0.704 0.191 22.2);
}
```

## 3. Information architecture

```
Sotto Studio (Electron hub)
├─ Home                      — status, stats, recent activity
├─ History                   — local transcript log, search, retry/recover
├─ Dictionary                — words & replacements, auto-learn queue, star
├─ Snippets                  — trigger → expansion, variables
├─ Styles                    — per-app tone/format rules, default style
├─ Insights                  — WPM, streaks, per-app breakdown (computed locally)
└─ Settings
   ├─ General                — appearance (dark/light/system), launch at login, app language
   ├─ Shortcuts              — PTT, hands-free, Edit Mode, paste-last, Pill toggle
   ├─ Audio                  — mic ranking, input meter, sounds, mute-music-while-dictating
   ├─ Models                 — Local (download manager) / Cloud / BYO keys, quality badges
   ├─ Privacy                — mode (Local-only / Hybrid / Cloud), sync opt-in, telemetry opt-in,
   │                           retention, delete-all, ★ "What left this device" inspector
   ├─ Account & Billing      — plan, Believer status, referrals, student verify
   ├─ Advanced               — local API/MCP server toggle, scriptable profiles, logs
   └─ About                  — version, OSS licenses, link to open-source capture layer
Pill (native overlay)         — states: idle / listening / processing / inserted / error
├─ hover expansion            — hint + language picker + style quick-picker + mode badge
├─ context menu               — move/snap position, hide 1h, open Studio, notes drawer
└─ notes drawer               — floating scratch surface (Wispr Scratchpad parity; naming TBD, spec in 07)
Menu bar (macOS) / Tray (Windows)
├─ Open Sotto Studio · Start dictation (shows shortcut)
├─ Mode: Auto ✓ / Local / Cloud        ├─ Microphone ▸ (ranked, auto-detect)
├─ Language ▸ · Paste last transcript  ├─ Pill: Show/Hide · Position ▸
├─ Pause Sotto ▸ (30m / 1h / until restart)
└─ Check for updates · Help · Settings… · Quit Sotto
iOS app: tabs Home (history+stats) / Dictionary / Snippets / Settings; Live Sessions sheet; Action Button intent
iOS keyboard: full QWERTY + status strip (undo · style chip · counter) + mic key + commit ✓ + globe
Android IME (P2): QWERTY + mic key (direct capture), bubble-free; quick-settings tile
```

Contrast with Wispr's Hub nav (Home, Dictionary, Snippets, Style, Scratchpad, Insights, Transforms — Podfeet screenshots, cite above): we promote **History** to first-class nav (their history lives inside Home) and add the Privacy inspector — the two surfaces our trust positioning depends on.

## 4. Key screens

Layout constants: Studio window min 960×640, sidebar 220px fixed, content column max 760px, 24px page padding. All screens have keyboard paths (§6) and dark/light variants.

**Microcopy principles (all UI copy original, per CANON §1):** verbs first ("Hold Fn — release to insert"), no exclamation marks, no "magic"/delight vocabulary (Wispr's register: "you've experienced the magic of Flow" — their onboarding, cited research-design §A1; ours is instrument-plain). State facts about data movement in the same voice as the rest of the UI ("Nothing left this device today"), never as legal boilerplate. Errors name the cause and the next action ("Cloud unreachable — switched to local model"). Numbers use tabular figures; timestamps are relative under 24h, absolute after.

### 4.1 Onboarding — permission walkthrough + mode choice
- **Flow:** (1) sign-in via default browser (OAuth/passkey; complies with WCAG 3.3.8 — pattern Wispr also uses, https://docs.wisprflow.ai/articles/3152211871-setup-guide) → (2) **★ "Where should your voice go?" mode choice** → (3) permission cards → (4) mic test → (5) shortcut capture → (6) language → (7) try-it playground → (8) done. Progress persists across quits; answered steps never re-asked (3.3.7; Wispr precedent, same setup guide).
- **Mode choice (differentiator screen, before any permission):** two large cards — **"Local"** (on-device, works offline, free unlimited, nothing leaves this device) vs **"Hybrid"** (local + cloud for best quality; 4,000 cloud words/wk free) — plus a quiet "Cloud-first (Pro)" link. Each card lists exactly what data moves where; selecting Local starts the model download (progress persists through onboarding, see `06` §7). Rationale: complaint #1 (cloud-only spawned the OSS clone wave — CANON §3.2) and the Apr 2026 teardown trust collapse (https://wensenwu.com/thoughts/wispr-flow-investigation). Wispr has no equivalent screen.
- **Permission cards with live checks** (pattern Wispr established — card per permission, deep-link to the right Settings pane, re-check before continue, jump back on revocation: same setup guide — we adopt the mechanic, own copy/design): macOS order **Microphone → Accessibility → Input Monitoring**; each card shows purpose in one sentence + "what this never does" line + live status dot polling the real TCC state (API detail `06` §2.1). **Input Monitoring is requested only if the user picks Fn/Globe as hotkey** — minimal-permission sequencing Wispr doesn't do. Windows: mic only. Error state: card turns danger-tinted with the exact Settings path.
- **Empty/edge states:** mic-in-use warning; VM/no-AX environment explains reduced insertion (`06` §8); skip-ahead link jumps to permissions+shortcut only (Wispr parity, same guide).

### 4.2 Pill — the recording HUD

| State | Size (pt) | Visual | Motion in/out | Exit |
|---|---|---|---|---|
| idle | 56×20 (hit 64×32) | dotted baseline, --state-idle | none (static layer) | hover/hotkey |
| hover | 240×36 | hint text + language/style chips + mode badge | --dur-3 ease-out | mouse-out 800ms delay |
| listening | 280×44 | live waveform, --accent bars, timer from 10s | spring (§2.4) | release/Esc |
| processing | 280×44 | bars → achromatic shimmer + elapsed | crossfade --dur-2 | result |
| inserted | 280×44→56×20 | success check flash 1.2s | flash + spring collapse | auto |
| error | 280×52 | ⚠ + reason line + Retry button | crossfade | dismiss/retry |

- **Geometry:** default bottom-center 24px above screen edge; hit area always ≥64×32 (exceeds WCAG 24×24, §6). Waveform renders natively at 60fps (§5).
- **States carry text + shape, not just hue** (§6). Session cap warning at 19:00 of 20:00 (cap parity: https://wisprflow.ai/whats-new Mar 31 2026). Esc cancels; canceled text still lands in History (recovery parity: https://docs.wisprflow.ai/articles/6409258247-starting-your-first-dictation — our behavior, their precedent).
- **Quick-pickers:** click language chip → popover with per-language recents + auto-detect (Wispr shipped in-bar language switching Mar 31 2026 — parity, same changelog); click style chip → per-app style override for 15 min.
- **Better than Wispr's pill because:** theirs is fixed bottom-center, position reasserted every ~400ms, inside a ~440×300 hidden window — painful enough that a third-party utility exists to move it (https://github.com/OrangeAKA/pillfloat). Ours: **drag anywhere with 6 snap zones + a position picker in Settings** (also the 2.5.7 non-drag alternative), no watchdog timer, visible-by-default with a first-run coach mark (theirs ships hidden-by-default, confusing new users — https://docs.wisprflow.ai/articles/6409258247-starting-your-first-dictation). Idle CPU ~0: static native layer, no timers (INFERRED cost of their 400ms reassert loop; see §5).

### 4.3 Studio Home
- **Layout:** greeting header (shows current shortcut for new users, then plain greeting — mechanic per Wispr's onboarding doc, our copy), stat row (today's words · WPM · streak), **mode status card** (★ engine in use, model version, "0 bytes left this device today" glance metric linking to Privacy inspector), recent activity (last 10 dictations, inline copy/retry), dismissible education card.
- **Empty state:** 3-item checklist (try dictation in the playground field · set second shortcut · choose mode) replacing stats until first 100 words.
- **Better:** Wispr's Home mixes marketing banners into the feed (Podfeet screenshots); ours reserves the banner slot for **operational truth** (mode, egress, model health) — the reliability complaint of Jun 2026 (their changelog: https://wisprflow.ai/whats-new) makes status a feature.

### 4.4 History
- **Layout:** search field (client-side FTS, `06` §1.4) + filters (app, language, mode, date) · day-grouped rows: app icon, first line (text-16), meta (time · words · WPM · LOCAL/CLOUD badge · insertion method) · row actions: copy, re-insert, **Retry** (failed → re-run ASR from retained audio), **Recover** (interrupted by quit), delete. Bulk-select toolbar. Retention picker inline header (keep / 24h auto-delete / never store — parity with Wispr's storage options, https://wisprflow.ai/whats-new Apr 24 2026).
- **★ "On this device only" badge** in the header — popover: "History is stored in a local SQLite file you can open. Cloud sync is off unless you turn it on." (Differentiator #2, CANON §3.2 — Wispr's sync was opt-out until the Jun 17 2026 Privacy-Mode/Cloud-Sync split: https://wisprflow.ai/whats-new.)
- **Empty states:** no results (offer clearing filters); zero history (points to Pill).
- **Better:** full-text search over local history (no documented search in Wispr's Hub — research-features §2.3 NOT FOUND); retry/recover at parity (theirs: whats-new May 1 2026) but ours works offline via local engine.

### 4.5 Dictionary
- **Layout:** two tabs — **Words** (proper nouns/jargon) and **Replacements** (misheard → correct pairs). Top: search + Add new. Columns: term, source (manual/auto), uses, ★ star (pinned priority — parity: https://wisprflow.ai/whats-new Mar 31 2026), status.
- **★ Auto-learn queue:** corrections Sotto noticed post-insertion land in a **review strip** ("Detected: 'Sotto' → accept / reject / always ask") instead of silently entering the dictionary the way Wispr auto-adds (https://docs.wisprflow.ai/articles/4052411709-teach-flow-your-words-with-the-dictionary) — silent writes to a personal corpus are exactly the reflex the teardown punished (wensenwu cite above). Queue badge shows count; bulk accept.
- **Import/export CSV/JSON** (dev wedge; also the escape-hatch Wispr lacks — NOT FOUND in their docs).
- **Empty state:** two sample rows ghosted + "Sotto learns as you correct" explainer.

### 4.6 Snippets
- **Layout:** card list (trigger phrase → rendered expansion preview), Add button, per-snippet usage count; detail editor with **variables** (`{date}`, `{clipboard}`, `{cursor}`) and a test field. Spoken-trigger behavior spec in `07`.
- **Empty state:** 3 starter templates (address, calendar link, intro).
- **Better:** Wispr snippets are static text blocks (https://docs.wisprflow.ai/articles/5784437944-create-and-use-snippets); ours add variables + cursor placement — power-user leverage.

### 4.7 Styles — per-app editor
- **Layout:** left list of rules (app icon + name + style chip + enabled toggle), right editor: match (app bundle/exe, URL pattern, category), tone preset (Precise/Neutral/Casual/Custom instruction), formatting toggles (lists, punctuation density, filler policy), live preview pane running the actual formatter on sample speech. Default style row pinned top. Quick-switch mirrors into Pill chip (4.2).
- **Empty state:** suggested rules generated from the user's top-5 apps (from Insights, local data).
- **Better:** Wispr Styles are **English-only, desktop-only** (https://docs.wisprflow.ai/articles/2368263928-how-to-setup-flow-styles); ours run in the local formatting engine too (quality tier labeled, CANON §3.4) and match on URL patterns, not just app category.

### 4.8 Edit Mode overlay
- **Trigger:** select text anywhere → hold Edit-Mode shortcut → compact overlay docks near selection (never covering it): mic waveform + heard-command line + **diff preview** (deletions struck in danger tint, insertions in success tint) → Enter/“Apply” commits via insertion cascade, Esc cancels, R retries. Without selection: "generate here" mode.
- **States:** listening / thinking / diff-ready / applied / error (with reason).
- **Empty/failure:** if AX can't read the selection (app quirk, `06` §2.3), overlay shows the transcript in a copy-ready card instead — graceful, never lost work.
- **Better:** Wispr's Command Mode is **paid-only and capped at <1,000 words selection** ("too long to polish": https://docs.wisprflow.ai/articles/4816967992-how-to-use-command-mode); our diff-preview-first design (their Transforms diff viewer is a separate Opt+O affordance: https://wisprflow.ai/whats-new May 1 2026) makes every AI edit inspectable before it touches the document, and BYO-key users get Edit Mode without our cloud (CANON §3.2 #6).

### 4.9 Insights
- **Layout:** stat header (total words, avg WPM w/ percentile toggle, time saved vs 40-WPM typing), **streak heatmap** (GitHub-style, accent scale), per-app breakdown (horizontal bars, app icons), most-corrected words list linking to Dictionary. Share button renders a PNG card (no data leaves device except the image the user saves).
- **★ Privacy stance:** all metrics computed locally from SQLite; percentile comparison is opt-in and sends only aggregate WPM (disclosed in the egress inspector). Wispr's Insights are cloud-computed with a marketing-forward "archetype" (https://wisprflow.ai/whats-new Apr 24 2026); post-teardown, local-computed analytics are the trust-consistent answer.
- **Empty state:** locked cards with progress ("Unlocks at 2,000 words" — mechanic parity, same changelog; our copy).

### 4.10 Settings — Privacy, Models, Shortcuts (the three that matter)
- **Privacy:** mode selector (Local-only / Hybrid / Cloud-first) with a **live data-flow diagram** that redraws per selection (mic → device → [cloud]); toggles: cloud sync (default OFF), telemetry (default OFF, "review before send"), context awareness (per-app allowlist). **★ "What left this device" inspector:** table fed by the local egress log (`06` §1.4): timestamp · endpoint · payload kind (audio/text/telemetry/update-check) · bytes · purpose · consent state, 7-day sparkline, export JSON. Empty state (Local-only): "Nothing has left this device. That's the point." Directly answers the teardown's "uploads despite opt-out" finding (wensenwu cite) — Wispr has toggles (https://wisprflow.ai/data-controls) but no user-visible ledger.
- **Models:** three columns — **Local** (Parakeet TDT 0.6b v3, whisper.cpp large-v3-turbo, local formatter; download/update/delete, size + SHA shown), **Sotto Cloud** (latency + region), **BYO keys** (OpenAI/Anthropic/local Ollama endpoint; keys in OS keychain, never synced). Each engine carries a **quality badge** (Best / Great / Good-offline) and a live "last 24h p50" latency chip. No equivalent surface exists in Wispr (cloud-only: https://wisprflow.ai/data-controls).
- **Shortcuts:** recorder rows (press keys to bind — mechanic parity with Wispr's recorder, our implementation) for PTT, hands-free toggle, Edit Mode, paste-last, Pill show/hide, notes drawer; up to 4 bindings per action incl. mouse buttons (parity: https://docs.wisprflow.ai/articles/2612050838-supported-unsupported-keyboard-hotkey-shortcuts); Fn/Globe row explains the extra permission + third-party-keyboard caveat (their doc notes Fn is Apple-keyboard-specific — same URL); conflict detection inline.

### 4.11 Paywall / upgrade + Believer
- **Layout:** appears only at cloud-cap moments or from Settings; three cards — **Free** ("Local, unlimited, forever" — always visibly selectable: honest exit, no dark pattern), **Pro $10/mo or $96/yr**, **★ Believer $199 one-time** (numbered seat counter "x of 5,000", explains: Pro cloud 1 yr → local-forever + BYO-keys Pro for life). Student 50% link, 14-day trial no card. Prices verbatim CANON §3.3.
- **Empty/edge:** trial-ending banner shows usage recap (mechanic parity: research-features §1.3), downgrade always lands on Local free, never a locked app.
- **Better:** answers $144–180/yr subscription fatigue vs one-time rivals (complaints #4/#6, CANON §3.2; Wispr $15/$12: https://wisprflow.ai/pricing) — and the free tier is a real product, not a 2,000-word teaser (their caps: same page).

### 4.12 iOS keyboard + Live Sessions sheet
- **Keyboard:** **full QWERTY by default** + top status strip (word/char counter · undo · style chip · commit ✓) + prominent mic key + required globe key. Dark/light follow system. Partial transcript streams into the strip; commit inserts.
- **Better:** Wispr's correction layer is numbers/symbols-only, forcing a keyboard switch to fix a word — flagged by an accessibility-dependent reviewer on their own App Store page (research-design §A5, https://apps.apple.com/us/app/wispr-flow-ai-voice-keyboard/id6497229487); their QWERTY is a gated rollout (https://docs.wisprflow.ai/articles/3152211871-setup-guide). Ours ships QWERTY day 1.
- **Live Sessions sheet (main app):** explains why iOS needs a mic window (one sentence, honest), segmented duration **5m / 15m / 1h / never** (mechanic parity with Flow Sessions: https://docs.wisprflow.ai/iphone/faq), live countdown, End Now, auto-end notification. Dynamic Island / Live Activity shows session timer + stop (parity: https://wisprflow.ai/whats-new Jun 17 2026). State machine in `06` §4.
- **Empty states:** keyboard without Full Access → typing works, mic key explains what's off (4.4.1 compliance, `06` §4.3); session expired → mic key shows "Start a Live Session" deep-link card.

### 4.13 Windows tray variants
- **Tray:** icon states (idle/listening dot/processing spinner/paused/update). Left-click → quick panel (mode, mic, last transcript w/ copy, Pause). Right-click → full menu (§3 tree). First-run toast anchors the icon ("Sotto lives here — hold Ctrl+Win to dictate"; our copy, default parity with their Ctrl+Win: hotkeys doc cite above).
- **Pill on Windows:** identical states/geometry, per-monitor-v2 DPI aware, layered non-activating window (`06` §3.6); auto-hides over exclusive-fullscreen games (Quiet Mode setting).
- **Better:** Windows is a same-day, same-quality platform (differentiator #5, CANON §3.2 — their Windows app trails macOS, complaint #8) — every screen in this doc ships on both OSes from GA, tray parity included (Wispr's own tray/menu parity came late: research-design §A4).

## 5. Component stack

- **Studio = Electron + React + TypeScript + Tailwind v4 + shadcn/ui** — shadcn on **Base UI, the default since July 2026** ("Starting today, Base UI is the default component library in shadcn/ui" — https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default); we scaffold `base-nova` (compact) and re-skin with §2 tokens via Tailwind v4 CSS-first `@theme` (https://ui.shadcn.com/docs/theming, https://tailwindcss.com/docs/colors). Electron is the sanctioned hub choice (CANON §3.4); "Apps like VS Code, Linear, or Superhuman prove you can build excellent products with it" (Raycast's own assessment: https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast).
- **Pill = native window layer, never Chromium.** Raycast's deep-dive names floating non-activating panels + global hotkeys as exactly what web stacks handle worst (same URL). macOS: non-activating `NSPanel` + `NSVisualEffectView`/Liquid-Glass material, waveform on a `CAMetalLayer` driven by `CADisplayLink` only while active; Windows: layered topmost window + Direct2D (exact flags: `06` §2.7/§3.6). Target: 60fps waveform at <3% CPU on M1/Ryzen-5-class; **idle cost ≈ 0** (static layer, zero timers) — contrast Wispr's always-alive ~440×300 transparent window with a ~400ms position-reassert loop (documented by PillFloat: https://github.com/OrangeAKA/pillfloat; idle-CPU framing INFERRED from that standing timer + composited web surface).
- **Native-feel checklist** (adopted from Raycast, same URL): no `cursor: pointer` on buttons, no web-hover highlights in chrome, settings in a real window, popovers may escape window bounds (native layer), zero flicker on view transitions.
- **Shared tokens:** `tokens.json` → Style Dictionary → CSS vars + `SottoTokens.swift` + `Tokens.kt` + `tokens.h`; CI gate re-runs the contrast verifier (§2.2) and fails the build on any AA regression.

## 6. Accessibility — WCAG 2.2 AA (https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)

| SC | Requirement → Sotto implementation |
|---|---|
| 2.5.8 Target Size (Min) | All pointer targets ≥24×24 CSS px **including the collapsed Pill**: 56×20 visual sits in a 64×32 hit rect; Pill chips ≥24px; history row actions 28×28; iOS keyboard keys ≥44pt (HIG); menu items OS-rendered. |
| 2.4.11 Focus Not Obscured | The always-on-top Pill must never fully cover the keyboard-focused element: we read the focused element's bounds (already available from the insertion context read, `06` §2.4) and **auto-dodge** to the nearest snap zone when overlapping; user position setting wins; toasts never overlap the Pill or focus. |
| 2.5.7 Dragging | Pill drag-to-move has a non-drag alternative: Settings → Pill → position picker; snap zones selectable via menu bar/tray. |
| 3.3.8 Accessible Auth | Browser OAuth/passkey sign-in; no cognitive tests; password-manager paste never blocked. |
| 3.3.7 / 3.2.6 | Onboarding never re-asks answered steps; Help pinned in the same sidebar slot on every screen. |
| 1.4.3 / 1.4.11 Contrast | Text ≥4.5:1, non-text (waveform, status dots, focus ring, toggle boundaries) ≥3:1 — token-level verified values in §2.2; CI-enforced. |
| 2.4.7 / 2.4.13 | Focus ring: 2px `--accent` (dark: 4.50:1~; light: `--accent-solid` 5.88:1 vs white), 1px offset, on every interactive element incl. Pill controls; 2.4.13 (AAA) treated as target, not gate. |
| 2.1.1 Keyboard | Full keyboard-only operability: Studio (roving tabindex lists, all row actions reachable), shortcut recorder (Esc cancels), Edit Mode (Enter/Esc/R), Pill functions all have keyboard equivalents (start/stop/cancel/paste-last are global shortcuts — the Pill is a mirror, never the only control). Precedent to beat: Wispr documents keyboard/screen-reader use (https://docs.wisprflow.ai/articles/3941699399-keyboard-and-screen-reader-accessibility-in-wispr-flow) but their App Store listing declares no accessibility features (https://apps.apple.com/us/app/wispr-flow-ai-voice-keyboard/id6497229487) — we complete the audit and declare. |
| 4.1.3 Status Messages | Pill state changes announced without focus steal: macOS `NSAccessibility.post(announcementRequested)` — VoiceOver strings: "Sotto idle", "Sotto listening", "Processing", "Inserted N words", "Insertion failed — transcript copied"; Windows UIA LiveRegion (`AutomationProperties.LiveSetting=Polite`) for NVDA/Narrator; announcement rate-limited to state edges. |
| 1.1.1 / captions | Every audio cue (start/stop/insert/error chimes) has a simultaneous visual twin (Pill state) — sound is never the sole channel; cues individually mutable. State colors always paired with shape/text (waveform vs shimmer vs check vs ⚠ + label). |
| 2.2.1 Timing | 20-min session cap warns at 19:00 with a one-tap extension; Live Sessions expiry warns via notification. |

**Dictation as an assistive tool:** many users come for RSI/motor accessibility (Wispr markets this persona: https://wisprflow.ai/accessibility; accessibility discount category exists: https://docs.wisprflow.ai/articles/1128761434). Commitments: hands-free toggle mode is first-class (not buried), zero mandatory pointer interactions anywhere, error recovery never loses dictated text (History retry/Recover), Pill hint text readable at 200% zoom (rem-based), and a documented VoiceOver/NVDA walkthrough ships at launch. Accessibility 50% discount tier per CANON §3.3 pricing note.

## TBD-DECISIONS
1. TBD-DECISION: Pill notes-drawer (Scratchpad-parity surface) final name and scope — §3 tree lists it; spec owed in `07`.
2. TBD-DECISION: light-theme shadow alphas (§2.3) pending visual QA on low-DPI Windows displays.
3. TBD-DECISION: Insights opt-in percentile comparison — ship at GA or Phase 2 (egress-inspector story must be airtight first).
4. TBD-DECISION: Edit Mode selection cap (proposed 5,000 words vs Wispr's <1,000) — needs local-LLM latency data.
5. TBD-DECISION: whether Believer seat counter is public-live or batched daily (marketing call).
6. TBD-DECISION: "Sotto" name itself — trademark/domain search required before any public asset (CANON §1).
