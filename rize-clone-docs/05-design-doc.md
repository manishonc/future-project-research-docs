# 05 — Design Doc: Modern Design System

Goal: look a generation newer than Rize. Rize today = conventional business app (sidebar + calendar timeline + summary rail + stock charts, shallow keyboard support, overwhelming settings). Our benchmark: **Linear, Raycast, Notion Calendar, Superhuman**.

Design thesis in one paragraph: **dark-mode-first near-black canvas with a 4-step surface ladder and hairline borders (no drop shadows); one lavender-indigo accent reserved for actions and focus; Inter/Inter Display + tabular mono numerals; OKLCH semantic tokens on shadcn/Tailwind v4; a real command palette where every action is keyboard-reachable; bento home grid; custom visx timeline + heatmap + sparklines with 1px/9%-opacity gridlines; glass only on overlays.**

---

## 1. Design Principles

1. **Dark-first.** Designed dark, adapted light — not the reverse. (Rize did dark-only first too; users expect it in this category.)
2. **Depth by surface, not shadow.** Linear's ladder: canvas → panel → card → popover, each a step lighter, separated by 1px hairlines.
3. **One accent, used scarcely.** Category/data colors are the colorful layer; chrome stays monochrome so data reads instantly.
4. **Keyboard-first.** ⌘K commands everything (not just settings like Rize). Every list navigable j/k, every action has a shortcut, `?` shows the map.
5. **Progressive disclosure.** Defaults good enough to never open settings (fixes Rize's "overwhelming settings" complaint).
6. **Numbers never jitter.** All durations/timers in tabular figures.
7. **Motion as feedback:** 150–250ms ease-out; springs on drag; no decorative animation.

## 2. Design Tokens

### Typography
| Role | Font | Spec |
|---|---|---|
| UI/body | **Inter** (variable) | 400 body, 500 buttons/labels, 600 headings; antialiased |
| Display | **Inter Display** (or Geist Sans) | 600, tracking −0.02…−0.04em; never 700+ |
| Numerals/time | **Geist Mono** / JetBrains Mono | `font-variant-numeric: tabular-nums`; durations formatted `2h 34m` |

Scale: 12 caption · 13 eyebrow (+0.4px tracking, uppercase) · 14 body-sm · 16 body · 20 subhead · 24 card title · 28 page title · 44+ big timer numerals.

### Color (OKLCH, semantic tokens — shadcn/Tailwind v4 convention)

```css
.dark {
  --background: oklch(0.13 0.005 260);      /* near-black, faint blue tint ~#0d0e12 */
  --card:       oklch(0.17 0.005 260);      /* surface-1 */
  --popover:    oklch(0.19 0.005 260);      /* surface-2 */
  --border:     oklch(1 0 0 / 8%);          /* hairline, alpha-white */
  --input:      oklch(1 0 0 / 12%);
  --foreground: oklch(0.97 0.002 260);
  --muted-foreground: oklch(0.62 0.01 260);
  --primary:    oklch(0.58 0.15 277);       /* lavender-indigo ≈ #5e6ad2 family */
  --primary-hover: oklch(0.66 0.14 277);
  --ring:       oklch(0.58 0.15 277 / 50%);
  --destructive: oklch(0.704 0.191 22.2);
  /* data palette (charts + category colors) */
  --chart-1: oklch(0.488 0.243 264); --chart-2: oklch(0.696 0.17 162);
  --chart-3: oklch(0.769 0.188 70);  --chart-4: oklch(0.627 0.265 304);
  --chart-5: oklch(0.645 0.246 16);
}
:root { --radius: 0.625rem; }  /* 10px base */
```

Accent appears ONLY on: primary CTA, focus ring, active nav item, brand mark, current-time indicator. Light theme derived from same tokens (Linear's 3-variable theming model: base, accent, contrast — all LCH-derived).

### Radius / spacing / elevation
- Radius: sm 6 (chips) · md 8 (buttons/inputs) · lg 10–12 (cards) · xl 14–16 (panels) · pill for status badges only.
- Spacing: 4px base → 4/8/12/16/24/32/48; 24px card padding; button padding 8×14.
- Dark elevation: surface ladder + hairlines, **zero drop shadows**; optional 1px inner top highlight `inset 0 1px 0 oklch(1 0 0 / 4%)`. Light mode: one soft shadow max.
- Focus: 2px accent ring at 50%, offset 2.
- Glass (backdrop-blur) permitted only on: command palette, modals, floating tray widget.

## 3. Information Architecture

```
Left rail (collapsible, icon+label)     Main                     Right rail (contextual)
─ Home (bento)                          Day timeline /            Entry review panel /
─ Timeline                              selected view             daily summary
─ Reports
─ Projects & Clients
─ Focus (sessions, blocker, music)
─ Team (dashboard, approvals)
─ Settings
⌘K overlays everything
```

## 4. Key Screens

### 4.1 Home (bento grid)
Asymmetric cards encode hierarchy: 1 large (today's timeline mini or focus score ring) + 2 medium (work hours w/ 7-day sparkline; top project w/ budget burn) + small tiles (streak heatmap thumbnail, breaks taken, meetings today, pending entries count → click = review panel).

### 4.2 Day Timeline (hero view)
- Vertical hour axis, Notion-Calendar-grade restraint: 1px gridlines at ~9% opacity.
- Entry blocks: 3px category-color left bar + 8–10% tinted fill (NOT solid saturated blocks like Rize) → calmer, more legible.
- Live "now" entry with subtle pulse; accent current-time line.
- Interactions: drag edges to adjust; drag between blocks to reassign; click → review panel; hover → evidence tooltip (apps/sites that built the block).
- Pending AI entries render dashed-border until approved.

### 4.3 Entry Review Panel (right rail)
Evidence list (app icons, titles, durations), AI suggestion row with confidence chip (e.g., "Acme · Homepage — 92% · 'Figma file title matches project'"), one-tap approve (`A`), bulk approve day (`⇧A`), reassign via inline combobox, "create task in Linear/ClickUp" inline.

### 4.4 Reports
KPI header row (5–7 max, most important top-left, each with delta vs prior period) → GitHub-style calendar heatmap (focus hours, 5-step accent ramp) → horizontal sorted stacked bars for category/client breakdown (beats donut for >5 categories; keep one donut/radial only as the focus-score gauge) → sparkline table per project/client. Filters: date range, client, project, member. Export: PDF/CSV.

### 4.5 Focus
Big mono timer numerals (44px+), session type selector, distraction blocker toggle + blocklist, focus music player, planned sessions on mini-calendar.

### 4.6 Team Dashboard
Presence-style list (avatar, current project — approved data only), utilization bars vs target band (70–80%), workload heat column, profitability table (margin %, budget burn, effective rate) with sparklines. Approval queue tab.

### 4.7 Menu bar / tray widget (desktop)
Compact glass popover: today total, current entry (live), pause/DNT toggle, start focus session, open app. This widget is most users' primary touchpoint — polish it disproportionately.

### 4.8 Onboarding
3 steps max: (1) job title → AI seeds categories/rules, (2) permissions walkthrough with live preview of what's captured (metadata-only trust moment — show exactly the tuple we store), (3) connect calendar. Tracking starts during onboarding so the dashboard is alive by the end.

## 5. Command Palette (⌘K)

cmdk-based; fuzzy across: navigation, actions ("approve all pending", "start focus 50m", "switch to light"), entities (projects/clients/entries by name), settings. Recent + contextual ranking. Every palette action shows its direct shortcut → teaches keyboard-first use (Superhuman model).

## 6. Component Stack

| Layer | Choice |
|---|---|
| Primitives | Radix UI via **shadcn/ui** |
| Styling | **Tailwind v4** (@theme, OKLCH-native) |
| Palette | **cmdk** (shadcn Command) |
| Commodity charts | **Recharts v3** via shadcn Chart (themed by --chart-1..5) |
| KPI blocks | **Tremor** |
| Signature viz (timeline, heatmap, sparklines) | **visx** — custom; this is where "newer than Rize" is won |
| Motion | **Motion (framer-motion)** |
| Toasts | Sonner; Drawer: Vaul |

## 7. Data-viz Rules

- Horizontal sorted bars > donuts for >5 categories (length beats angle for accuracy).
- Sparklines: 32px tall, axis-less, in KPI cards and tables.
- Heatmap: weeks × days, 5-step ramp of accent.
- Every number shows context: target, benchmark, or delta chip.
- Color = meaning only; no decorative color in charts.

## 8. Accessibility & Platforms

- WCAG AA contrast in both themes (hairline borders exempt as decorative; ensure focus rings pass).
- Full keyboard operability; visible focus; reduced-motion mode disables springs/pulses.
- Android app: same tokens mapped to Material 3 dynamic-color-off theme (keep brand palette); web dashboard: identical tokens (shared Tailwind config).

## 9. Deliverables Checklist

1. Figma library: tokens, components, 8 key screens (dark + light) — 2–3 weeks.
2. Tailwind v4 theme package shared across desktop/web.
3. Motion spec (durations/easings per interaction).
4. Icon set: Lucide, 1.5px stroke, 16/20px grid.
5. Brand: wordmark + monochrome mark that works at 16px tray size.
