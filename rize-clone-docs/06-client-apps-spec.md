# 06 — Client App Specs: macOS, Windows, Android (+ Linux, Web, Extension)

Rize's verified approach: **Electron + React + electron-forge, with a C++ native module (`rize-io/get-windows`) for window capture**; Squirrel.Windows auto-update; browser extensions for URL capture. We follow the same proven architecture ("use what they use") with an offline-first local store added.

---

## 1. Shared Desktop Architecture (macOS + Windows + Linux)

| Layer | Choice |
|---|---|
| Shell | **Electron** (core, current stable) + **electron-forge** |
| UI | React 19 + TypeScript + Tailwind v4 + shadcn (see design doc) |
| Native window capture | `get-windows` fork (C++/Swift native module) — same as Rize; extend as needed |
| Local store | **SQLite** (better-sqlite3): event queue, settings, offline cache → replay to ingest API |
| Update | electron-forge publishers: Squirrel.Windows (like Rize), macOS zip/dmg + autoUpdater; release channels prod/beta/dev |
| IPC | typed contextBridge; tracker runs in main process, UI in renderer |
| Telemetry | Sentry + minimal product analytics (opt-out) |

### Tracking engine (main process)
- Poll active window ~1s (Tockler uses 3s; 1s gives Rize-grade precision), **heartbeat-merge locally**: identical (app,title,url) consecutive polls extend one event; ship state changes only (ActivityWatch pattern).
- AFK watcher: system idle time; threshold default 3 min; lock/sleep/wake events close entries cleanly (Electron `powerMonitor`).
- Local rules engine mirror: category resolution runs locally too → timeline renders instantly offline; server reconciles.
- Offline queue: SQLite, replays in order, ≤30 days backfill; battery/CPU budget: <1% CPU, batched network every 60s (immediate on entry-complete).

## 2. macOS Specifics

| Concern | Implementation |
|---|---|
| Active app | `NSWorkspace.frontmostApplication` + `didActivateApplicationNotification` (no permission) |
| Window title | **AX API** (`AXUIElementCreateApplication` → `kAXFocusedWindowAttribute` → `kAXTitleAttribute`) — requires **Accessibility** permission only. **Avoid the CGWindowList/Screen-Recording route**: Screen Recording is gated since Catalina and Sequoia adds monthly re-authorization prompts — poison for an always-on tracker. (This is why Rize/get-windows use AX.) |
| Browser URL | AX-based extraction (get-windows `url` property, tied to Accessibility permission) for Safari/Chrome/Brave/Edge/Arc/Vivaldi/Opera; **Firefox needs the extension** (no AppleScript dictionary). Optional Apple Events fallback (`NSAppleEventsUsageDescription` + automation entitlement + per-app TCC prompt). |
| Idle | `CGEventSourceSecondsSinceLastEventType` (no permission) |
| Lock/sleep | `NSWorkspace` notifications + `com.apple.screenIsLocked` |
| App form | Menu bar app: `LSUIElement=YES` + `MenuBarExtra`/NSStatusItem; launch at login via `SMAppService.mainApp.register()` (macOS 13+) |
| Permissions UX | Onboarding: `AXIsProcessTrustedWithOptions(prompt)`; note AX grant may require app restart (cached per process); detect + guide with screen recording of the Settings pane |
| Distribution | **Direct download only** (AX unavailable to sandboxed apps → no Mac App Store). Developer ID cert + Hardened Runtime + `notarytool` notarization + stapling. Universal binary (arm64 + x64). |
| Min version | macOS 12+ (Rize claims 10.14.6+; supporting Monterey+ cuts test matrix) |

## 3. Windows Specifics

| Concern | Implementation |
|---|---|
| Foreground window | `SetWinEventHook(EVENT_SYSTEM_FOREGROUND)` event-driven + `EVENT_OBJECT_NAMECHANGE` on foreground hwnd (catches tab/title changes); hook thread pumps message loop. Snapshot fallback: `GetForegroundWindow` → `GetWindowText` → `QueryFullProcessImageName`. **No permissions needed.** |
| UWP quirk | `ApplicationFrameHost.exe` owner → walk child windows for real app |
| Browser URL | UI Automation: address-bar element `ValuePattern.Value` (per-browser + locale heuristic table: Chrome "Address and search bar", Edge "Search or enter web address", Firefox varies) with extension as robust fallback. Caveat: UIA may wake Chromium accessibility (CPU cost) — prefer extension when installed. |
| Idle | `GetLastInputInfo` (use 64-bit tick math); `WTSRegisterSessionNotification` for lock/unlock |
| App form | System tray; startup via `HKCU\...\Run` key (user-visible in Task Manager) |
| Distribution | Squirrel.Windows via electron-forge (Rize parity). **Code signing: Azure Trusted Signing (~$10/mo, CI-friendly)** — note EV certs no longer bypass SmartScreen (2024 change); expect "unrecognized app" warnings for weeks per release until file reputation builds; consider also shipping through Microsoft Store (MSIX-wrapped Win32) which bypasses SmartScreen. |
| Min version | Windows 10 (1903+) and 11 |

## 4. Android App (our #1 differentiator — Rize has none)

**Reality check (researched, July 2026):** app-level usage tracking is fully supported and Play-legal via **UsageStatsManager**. Window titles/URLs would need AccessibilityService — a Play-policy minefield (non-accessibility uses require declaration form + prominent disclosure + video; Jan 2026 policy tightening; Android 13+ restricted settings for sideloads). **V1 = app-level tracking only. No AccessibilityService.**

| Concern | Implementation |
|---|---|
| Stack | **Kotlin + Jetpack Compose**, Material 3 themed with our tokens; Room (local queue) + WorkManager |
| Usage data | `UsageStatsManager.queryEvents()` (ACTIVITY_RESUMED/PAUSED, SCREEN_INTERACTIVE) → build foreground intervals |
| Permission | `PACKAGE_USAGE_STATS` special access: check `AppOpsManager.checkOpNoThrow`, deep-link `Settings.ACTION_USAGE_ACCESS_SETTINGS` with guided UI (no runtime dialog exists) |
| Harvesting | **No persistent foreground service.** Periodic WorkManager job (15-min min interval) drains events since watermark → syncs. System retains event detail only a few days → sync at least daily; cannot backfill >~1 week at install. `queryEvents` empty while device locked — harvest when unlocked. |
| Battery | No FGS → no Android 15 dataSync 6h-cap issues; avoid `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (Play-restricted) unless proven necessary; document OEM killers (Xiaomi/Samsung) in-app |
| Package labels | Resolve labels via `<queries>` visibility filters; justify `QUERY_ALL_PACKAGES` only if needed (declaration form) |
| Features | Phone-app timeline merged into unified cross-device day view; categories via same rules engine (package name = matcher); focus mode (blocklist via notification nudges, not enforcement); daily summary notification; wear on-device widget later |
| Explicitly out (v1) | Per-URL tracking, in-app screen detail, iOS (OS restrictions make auto-tracking impossible — revisit as companion/manual+calendar app later) |

## 5. Browser Extension

- **Manifest V3**, Chrome/Edge/Firefox: active tab (url, title, audible, incognito-flag) → native messaging to desktop app when present, else direct to ingest API.
- Purpose: Firefox URLs on all platforms, Linux support, per-tab detail, work/personal Chrome-profile separation (Rize's enterprise story).
- ActivityWatch `aw-watcher-web` event shape is the reference: `{url, title, audible, incognito}`.

## 6. Linux (fast follow — Rize only recently shipped this)

Same Electron app; X11 active-window via existing native module paths; **Wayland has no active-window API** → extension-based tracking + honest docs. Ship .deb/.rpm/AppImage.

## 7. Web Dashboard (differentiator — Rize has none)

Next.js (App Router) at `app.tempo.app`; same React components/tokens as desktop renderer (shared package). Read/analyze/approve anywhere; no tracking in browser. Also serves team admin + billing.

## 8. QA Matrix

- macOS: last 3 versions × arm64/x64; permission revocation mid-session; sleep/lock cycles; multi-display.
- Windows: 10/11, UWP apps, elevated-window gaps (UIPI), RDP sessions.
- Android: API 31–36, Pixel + Samsung + Xiaomi (OEM killers), Doze cycles, locked-device gaps.
- Cross-device merge: same-time desktop+phone events → dedupe rules (device precedence, overlap resolution).
- Battery/CPU budgets asserted in CI (perf harness): <1% CPU desktop, <2%/day Android battery.
