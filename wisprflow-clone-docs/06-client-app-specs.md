# 06 — Client App Specs: Shared Architecture + macOS / Windows / iOS / Android / Linux

Purpose: per-platform engineering spec for the Sotto clients — capture, audio, insertion, context, packaging — plus the shared module architecture, offline strategy, and the QA matrix. Visual/interaction spec lives in `05-design-doc.md`; server side in `02`/`04`; schema details in `03-database-schema.md`. Stack per CANON §3.4; latency budgets per CANON §3.5.

## 1. Shared architecture

### 1.1 Module diagram

```
┌───────────────────────────── Sotto client ─────────────────────────────┐
│                                                                        │
│  ┌─ Studio (Electron/React/Tailwind v4/shadcn)─┐   ┌─ Pill (native) ──┐│
│  │ Home·History·Dictionary·Snippets·Styles·     │   │ NSPanel /       ││
│  │ Insights·Settings·Privacy inspector          │   │ layered HWND    ││
│  └───────────────┬──────────────────────────────┘   └───────┬─────────┘│
│        contextBridge IPC (typed channels)            owned by ↓        │
│  ┌────────────────▼───────────────────────────────────────────────────┐│
│  │  sotto-capture  (OSS — Apache-2.0; Swift / C++ N-API addons)       ││
│  │  hotkeys · insertion cascade · focused-element context ·           ││
│  │  secure-input detection · Pill window host · frontmost-app watch   ││
│  └───────┬────────────────────────────────────────────────┬───────────┘│
│  ┌───────▼──────────────┐    shm audio ring     ┌─────────▼──────────┐ │
│  │ audio pipeline       ├───────────────────────► sotto-infer sidecar│ │
│  │ capture→16k mono s16 │                        │ Parakeet TDT v3   │ │
│  │ →Silero VAD gate     ├──WS (opt-in cloud)──►  │ whisper.cpp       │ │
│  └──────────────────────┘                        │ rule-fmt + 3B LLM │ │
│  ┌──────────────────────┐  ┌────────────────┐    └────────────────────┘ │
│  │ local store (SQLite) │  │ sync client    │← opt-in only             │
│  │ history·dict·egress  │  │ (Supabase auth)│                          │
│  └──────────────────────┘  └────────────────┘                          │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Capture core is open source** (differentiator #2, CANON §3.2): everything that touches keystrokes/screen/mic lives in auditable repos (`sotto-capture-macos` Swift, `sotto-capture-win` C++, `sotto-capture-linux`), consumed by the app as version-pinned N-API addons with published checksums. This is the architectural answer to the Apr 2026 teardown of Wispr (keystroke suppression, AX-tree reads, uploads despite opt-out — https://wensenwu.com/thoughts/wispr-flow-investigation): the sensitive layer is inspectable, and its policy invariants (listen-only taps §2.1, focused-element-only context §2.4) are enforced in code that anyone can read.
- **Electron shell** hosts Studio UI only; renderers run sandboxed (`contextIsolation: true`, `nodeIntegration: false`), all privileged calls cross a typed `contextBridge` API. Precedent for Electron-hub quality: Linear/Superhuman (https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast); the parts Raycast says Electron does badly (non-activating panels, global hotkeys) are exactly the parts we do natively.

### 1.2 Audio pipeline

1. Capture at device-native rate (macOS `AVAudioEngine`, Windows WASAPI shared mode, §2.2/§3.1) into a lock-free ring buffer (shared memory: `memfd`/`CreateFileMapping`) — audio frames never cross a serializing IPC boundary.
2. Resample to **16 kHz mono s16** — the lingua franca of streaming ASR (AssemblyAI expects exactly this: https://www.assemblyai.com/blog/real-time-speech-to-text; Deepgram `encoding=linear16&sample_rate=16000`: https://developers.deepgram.com/docs/live-streaming-audio). Windows gets it free via `AUDCLNT_STREAMFLAGS_AUTOCONVERTPCM` (§3.1); macOS via `AVAudioConverter`.
3. **Silero VAD** gate client-side: 512-sample/32 ms chunks, <1 ms/chunk on one CPU thread, ~2 MB ONNX (https://github.com/snakers4/silero-vad); shipping precedent: Handy bundles `silero_vad_v4.onnx` (https://github.com/cjpais/Handy/blob/main/AGENTS.md). Gates both local inference and cloud upload — silence never leaves the device.
4. Tee to sinks per mode: local → shm ring to `sotto-infer`; cloud → WS frames of ~100 ms PCM (latency/overhead sweet spot: https://voicewriter.io/blog/a-streaming-proxy-for-real-time-asr-abstracting-speech-providers); mobile uses Opus (~10× less bandwidth vs LINEAR16: https://github.com/GoogleCloudPlatform/generative-ai/issues/2480).
5. On hotkey release: cloud path sends Deepgram `Finalize` to flush buffered audio immediately (https://developers.deepgram.com/docs/finalize); local path drains the ring and finalizes the decoder.

### 1.3 Local-inference runtime (`sotto-infer` sidecar)

- Separate process (crash isolation, memory caps, restartable watchdog), spoken to over **JSON-RPC 2.0 on stdio** (length-prefixed frames); audio via the shm ring; model lifecycle RPCs: `load`, `unload`, `transcribe.start/stop`, `format`.
- Engines per CANON §3.4: **Parakeet TDT 0.6b v3** (CC-BY-4.0, multilingual 25 langs — https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) via **CoreML** on Apple Silicon (FluidAudio precedent in VoiceInk: https://github.com/FluidInference/FluidAudio, https://github.com/Beingpax/VoiceInk) and **ONNX Runtime/DirectML** on Windows (`transcribe-rs` precedent in Handy: https://github.com/cjpais/Handy); **whisper.cpp large-v3-turbo** fallback for the long multilingual tail (Metal GPU + Core ML ANE encoder ~3× — https://github.com/ggml-org/whisper.cpp). v2 benchmark context: 6.05% WER, RTFx 3386 (https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2).
- **Local formatting:** deterministic rule engine (punctuation, lists, dictionary/snippet application) + optional Qwen2.5-3B-Instruct-class local LLM via llama.cpp for cleanup — quality tier labeled "Good — offline" in the Models UI (CANON §3.4; `05-design-doc.md` §4.10).

### 1.4 On-disk layout + local store

Paths: macOS `~/Library/Application Support/Sotto/` · Windows `%LOCALAPPDATA%\Sotto\` · Linux `~/.local/share/sotto/`. Subdirs: `db/`, `models/`, `audio-tmp/` (recover ring, 24 h purge), `logs/`. SQLite (WAL) is the source of truth; transcripts are **never** server-side by default (CANON §2 data-volume note, differentiator #2).

```sql
CREATE TABLE session(
  id TEXT PRIMARY KEY, started_at INT, ended_at INT,
  app_id TEXT, app_name TEXT,            -- bundle id / exe name
  mode TEXT CHECK(mode IN('local','cloud','hybrid')),
  lang TEXT, words INT, wpm REAL, latency_ms INT,
  state TEXT CHECK(state IN('inserted','copied','canceled','failed','recovered')),
  error_code TEXT, insert_method TEXT,   -- 'ax','paste','type','uia','clipboard'
  audio_path TEXT, deleted_at INT);
CREATE TABLE transcript(
  session_id TEXT REFERENCES session(id), raw TEXT, formatted TEXT,
  style_id TEXT, edit_diff TEXT);        -- Edit Mode undo (05 §4.8)
CREATE VIRTUAL TABLE transcript_fts USING fts5(formatted, content=transcript);
CREATE TABLE dict_entry(id TEXT PRIMARY KEY, kind TEXT CHECK(kind IN('word','replacement')),
  source TEXT CHECK(source IN('manual','auto')), term TEXT, replacement TEXT,
  starred INT DEFAULT 0, uses INT DEFAULT 0,
  status TEXT CHECK(status IN('active','queued','rejected')));  -- auto-learn queue (05 §4.5)
CREATE TABLE snippet(id TEXT PRIMARY KEY, trigger TEXT, body TEXT, uses INT);
CREATE TABLE style_rule(id TEXT PRIMARY KEY, match_kind TEXT, pattern TEXT,
  tone TEXT, enabled INT);
CREATE TABLE setting(key TEXT PRIMARY KEY, value TEXT);
CREATE TABLE model(id TEXT PRIMARY KEY, engine TEXT, version TEXT,
  bytes INT, sha256 TEXT, path TEXT, state TEXT);
CREATE TABLE usage_week(week_start INT PRIMARY KEY, cloud_words INT, local_words INT);
CREATE TABLE egress_log(id INTEGER PRIMARY KEY, ts INT, endpoint TEXT,
  kind TEXT CHECK(kind IN('audio','text','telemetry','update-check','sync','license')),
  bytes INT, purpose TEXT, consent TEXT); -- powers the Privacy inspector (05 §4.10)
```

`egress_log` is written by a single choke-point HTTP/WS client wrapper — **no module may open a socket except through it** (lint-enforced). ZDR posture server-side per `02`/research: stream → ASR → discard, counts and timestamps only (architecture-not-policy framing: https://www.transcribe-bot.com/en/blog/voice-transcription-privacy-security; Wispr's equivalent policy for contrast: https://docs.wisprflow.ai/articles/6274675613-privacy-mode-data-retention).

### 1.5 IPC summary

| Path | Transport | Payload |
|---|---|---|
| renderer ↔ Electron main | contextBridge invoke/event channels | typed JSON (zod-validated) |
| main ↔ sotto-capture addon | N-API threadsafe functions | hotkey events, insertion calls, context snapshots, Pill state |
| main ↔ sotto-infer | JSON-RPC 2.0 / stdio | control; results stream as notifications |
| pipeline ↔ sotto-infer | shm ring buffer | 16k s16 PCM frames |
| Pill window | owned by capture addon; state pushed from main | enum + amplitude buffer |

### 1.6 Crash / telemetry consent model

- **Default OFF; opt-in at onboarding; re-promptable never** (respects the teardown lesson — Wispr uploaded telemetry despite opt-out: wensenwu cite above). Crash dumps queue locally; user sees a "Review & send" dialog listing the exact payload (stack, OS version, no paths/usernames — scrubbed client-side) before anything transmits; Sentry per CANON §3.4. Every send lands in `egress_log`. Update checks are disclosed the same way (kind `update-check`).

## 2. macOS (P0)

### 2.1 Hotkeys — two APIs, two TCC permissions, listen-only policy

| Binding | API | TCC |
|---|---|---|
| Combos (⌥Space etc.), toggle & PTT | Carbon `RegisterEventHotKey` | none (https://github.com/sindresorhus/KeyboardShortcuts — the wrapper VoiceInk uses) |
| **Fn/Globe** hold / double-tap | `CGEvent.tapCreate` **listen-only** or `NSEvent.addGlobalMonitorForEvents(matching: .flagsChanged)` on `keyCode 63` (`kVK_Function`) | **Input Monitoring** |

- Fn is a modifier: it arrives as `flagsChanged`, never `keyDown`; Carbon cannot bind it (implementation patterns: https://github.com/lwouis/alt-tab-macos/blob/master/src/logic/events/KeyboardEvents.swift, https://github.com/elaineyxu/macos-global-hotkey-troubleshooting/blob/main/SKILL.md — debounce for double-tap vs hold, Fn+combo release handling). Wispr's default is also Fn, and their docs note the Apple Fn key is a hardware signal most third-party keyboards don't emit — surface the same caveat in Shortcuts settings (https://docs.wisprflow.ai/articles/2612050838-supported-unsupported-keyboard-hotkey-shortcuts).
- **TCC split (get this right):** listen-only taps need **Input Monitoring** — Quinn (Apple DTS): "To listen for keyboard events you'll need the Input Monitoring privilege… `CGPreflightListenEventAccess` … `CGRequestListenEventAccess`. CGEventTap is compatible with the App Sandbox, starting with macOS 10.15" (quoted in https://github.com/nikitabobko/AeroSpace/issues/1012; original https://forums.developer.apple.com/forums/thread/735223). Active taps / posting events need the separate **Accessibility-pane** privilege: `CGPreflightPostEventAccess()` / `CGRequestPostEventAccess()` (https://developer.apple.com/documentation/coregraphics/cgrequestposteventaccess(), https://developer.apple.com/forums/thread/758554); legacy check `AXIsProcessTrustedWithOptions([kAXTrustedCheckOptionPrompt: true])`. Onboarding requests Mic → Accessibility → Input Monitoring, the last only if Fn is chosen (`05-design-doc.md` §4.1).
- **LISTEN-ONLY POLICY (invariant):** we create taps with `kCGEventTapOptionListenOnly` and **never consume events** (`NSEvent` global monitors can't anyway: https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/EventOverview/MonitoringEvents/MonitoringEvents.html). The anti-pattern is documented: the Wispr teardown found a `CGEventTap` **suppressing keystrokes** system-wide (https://wensenwu.com/thoughts/wispr-flow-investigation). Consequences we accept: (a) Globe may also trigger the system emoji/dictation action — onboarding shows "System Settings → Keyboard → Press 🌐 key → Do Nothing" (suppression mechanics need a spike — research-platform §6.1, TBD-DECISION 1); (b) PTT keys must be modifier-only (modifiers don't type); printable keys are allowed for toggle bindings only.
- Robustness: handle `kCGEventTapDisabledByTimeout` re-enable; taps die silently if the binary's signature changes mid-run (https://danielraffel.me/til/2026/02/19/cgevent-taps-and-code-signing-the-silent-disable-race/); macOS 15.0/15.1 broke Option-only `RegisterEventHotKey` (fixed 15.2) — keep the regression test (https://github.com/sindresorhus/KeyboardShortcuts/releases, https://github.com/feedback-assistant/reports/issues/552).

### 2.2 Audio capture

`AVAudioEngine` → `engine.inputNode.installTap(onBus: 0, bufferSize: 4096, format: nil)` (https://forums.developer.apple.com/forums/thread/695974). Requires `NSMicrophoneUsageDescription` + `com.apple.security.device.audio-input` entitlement; runtime prompt `AVAudioApplication.requestRecordPermission` (macOS 14+) / `AVCaptureDevice.requestAccess(for: .audio)` (https://dgrlabs.co/blog/2026-04-25-capturing-system-audio-on-macos-in-2026.html). Device pinning: set `kAudioOutputUnitProperty_CurrentDevice` on the input node's audio unit; `outputFormat(forBus:)` goes stale after a switch — re-query on every device change (https://medium.com/@itsuki.enjoy/swiftui-macos-manage-configure-audio-device-microphone-inputs-0a8f3af39cb4). Mic ranking/auto-fallback UX per `05` §3; mid-dictation unplug → seamless engine restart on next-ranked device (parity: https://wisprflow.ai/whats-new Jun 24 2026).

### 2.3 Insertion cascade (order fixed; per-app override table may skip step 1)

1. **AX set:** `AXUIElementCreateSystemWide()` → `AXUIElementCopyAttributeValue(sys, kAXFocusedUIElementAttribute, &el)` → role check → `AXUIElementSetAttributeValue(el, kAXSelectedTextAttribute, text as CFString)` — inserts at caret, replaces selection, zero clipboard impact (https://developer.apple.com/documentation/applicationservices/kaxselectedtextattribute, https://developer.apple.com/documentation/applicationservices/1460434-axuielementsetattributevalue, technique: https://macdevelopers.wordpress.com/2014/02/05/how-to-get-selected-text-and-its-coordinates-from-any-system-wide-application-using-accessibility-api/).
2. **Pasteboard + synthesized ⌘V** — Wispr's shipping method (https://docs.wisprflow.ai/articles/1621472516-flow-fails-to-detect-text-fields-or-inserts-incorrectly-on-non-qwerty-keyboard-layouts): save pasteboard (`changeCount` snapshot) → `NSPasteboard.general.clearContents(); setString(text, forType: .string)` → `CGEvent(keyboardEventSource:virtualKey: kVK_ANSI_V, keyDown: true)` + `.maskCommand`, post to `kCGHIDEventTap` → restore after 300 ms if `changeCount` unchanged (clipboard-manager races documented in research-platform §1.3). **Fix Wispr's layout bug:** they resolve which physical key is "V" once at helper start, breaking on mid-session layout switches (same doc + https://docs.wisprflow.ai/articles/7971211038-fix-text-not-pasting-after-dictation); we resolve per insertion via `TISCopyCurrentKeyboardInputSource` + `UCKeyTranslate`.
3. **Unicode typing:** `CGEvent.keyboardSetUnicodeString(stringLength:unicodeString:)`, posted in ~20-char chunks (https://developer.apple.com/documentation/coregraphics/cgevent/1456028-keyboardsetunicodestring, technique: https://isamert.net/2022/08/12/typing-unicode-characters-programmatically-on-linux-and-macos.html) — layout-independent, survives remapped ⌘V; slowest.

Steps 2–3 require the post-event (Accessibility) privilege (§2.1). Last resort on total failure: transcript to notes drawer + clipboard, never lost (fallback pattern Wispr also uses via its Scratchpad: https://docs.wisprflow.ai/articles/3941699399-keyboard-and-screen-reader-accessibility-in-wispr-flow). Cascade-order precedent: try AX → paste → keystroke simulation (https://typevox.app/blog/dictation-on-mac/).

**Per-app quirks (seed of the override table; full matrix §8):**

| Target | Default | Why |
|---|---|---|
| Electron apps (Slack, VS Code, Cursor, Discord, Notion) | paste | AX text-set unreliable in Electron (https://github.com/electron/electron/issues/36337) |
| iTerm2 / Terminal / Warp | paste | terminals don't honor third-party AX set; "clipboard + simulated Cmd+V… which terminals fully support" (https://typevox.app/blog/dictation-on-mac/, https://www.producthunt.com/products/dictura) |
| Google Docs & complex web editors | paste | ignore `kAXValue` writes (research-platform §1.3) |
| JetBrains IDEs | paste — INFERRED (Java AX bridge) | verify in QA |
| Citrix/RDP/VDI | unicode typing | remote layers eat paste timing (Wispr's own guide: https://docs.wisprflow.ai/articles/7336156466) |
| Secure fields | **refuse** | §2.5 |

### 2.4 Context read — minimal-scope rule

- Read the **focused element only**: `kAXFocusedUIElementAttribute` → `kAXRoleAttribute` (must be a text role), `kAXValueAttribute` (tail-truncated to 2,000 chars), `kAXSelectedTextAttribute`, `kAXSelectedTextRangeAttribute` (https://macdevelopers.wordpress.com/2014/02/05/…accessibility-api/, Swift wrapper: https://github.com/DevilFinger/DFAXUIElement).
- **Never walk the AX tree, never harvest window/URL inventories** — the teardown called out Wispr's AX-tree reads and app/URL telemetry (https://wensenwu.com/thoughts/wispr-flow-investigation). Our capture repo makes the rule auditable; one-shot reads only (no long-lived AX observers on other apps), skip entirely when role is a secure field or context awareness is off for that app (per-app allowlist, `05` §4.10). Context text feeds cloud formatting only in cloud mode — disclosed in the egress inspector.
- Per-app profiles: `NSWorkspace.shared.frontmostApplication.bundleIdentifier` + `NSWorkspace.didActivateApplicationNotification` (VoiceInk "Power Mode" precedent: https://github.com/Beingpax/VoiceInk).

### 2.5 Secure Input

Poll `IsSecureEventInputEnabled()` (Apple TN2150: https://developer.apple.com/library/archive/technotes/tn2150/_index.html): when active, show "Dictation paused — Secure Input is on (App X)", never capture or insert; resolve the responsible PID via `kCGSSessionSecureInputPID` (`ioreg`) per https://espanso.org/docs/troubleshooting/secure-input/ (stuck-state guidance also: https://wiki.keyboardmaestro.com/assistance/Secure_Input_Problem, https://textexpander.com/secure-input). `RegisterEventHotKey` combos still fire during Secure Input (research-platform §1.6) — so toggle-bound users get the notice instantly instead of silent failure.

### 2.6 Pill window (native)

```swift
let pill = NSPanel(contentRect: r, styleMask: [.borderless, .nonactivatingPanel],
                   backing: .buffered, defer: false)
pill.level = .statusBar
pill.collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .ignoresCycle]
pill.isFloatingPanel = true; pill.hidesOnDeactivate = false
pill.backgroundColor = .clear   // content: NSVisualEffectView + CAMetalLayer waveform
```

Never steals focus (`.nonactivatingPanel`); waveform on `CAMetalLayer` driven by `CADisplayLink` only while listening/processing — idle draws nothing (cost target `05` §5). Floating-panel-over-web-stack rationale per Raycast (https://www.raycast.com/blog/a-technical-deep-dive-into-the-new-raycast).

### 2.7 Distribution

- **Developer ID + notarization (`notarytool`) + Hardened Runtime**, entitlements minimal (`audio-input`, Electron JIT — INFERRED standard Electron signing set); **library validation stays ON** — the teardown flagged Wispr shipping unsandboxed with library validation disabled (wensenwu cite). Docs: https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution, https://developer.apple.com/documentation/security/hardened-runtime.
- **MAS = impossible for this category:** sandbox forbids AX control of other apps, and App Review rejects "accessibility API for non-accessibility purposes" (Guideline 2.4.5) — WhisperPad's documented rejection: https://www.mitmllc.com/blog/apple-rejected-my-dictation-app/ (HN: https://news.ycombinator.com/item?id=48369088; sandbox-vs-AX background: https://developer.apple.com/forums/thread/789896, https://jano.dev/apple/macos/swift/2025/01/08/Accessibility-Permission.html).
- **Updates:** electron-updater, staged 5/25/100% (CANON §3.4). Enterprise: signed PKG + PPPC `.mobileconfig` pre-granting Accessibility (Wispr's MDM guide is the template: https://docs.wisprflow.ai/articles/1444083812-mdm-enterprise-deployment-guide); INFERRED: Input Monitoring is not MDM-grantable, only user-approvable — verify with Jamf before promising it.

## 3. Windows (P0, +6 weeks; same feature bar per CANON §3.6)

### 3.1 Audio — WASAPI shared mode

`IMMDeviceEnumerator::GetDefaultAudioEndpoint(eCapture, …)` → `IMMDevice::Activate(__uuidof(IAudioClient))` → `IAudioClient::Initialize(AUDCLNT_SHAREMODE_SHARED, AUDCLNT_STREAMFLAGS_AUTOCONVERTPCM | AUDCLNT_STREAMFLAGS_SRC_DEFAULT_QUALITY, …)` requesting **16 kHz mono s16 directly** (engine does SRC: https://markheath.net/post/wasapi-sample-rate-conversion) → `IAudioClient::GetService(__uuidof(IAudioCaptureClient))` → `GetBuffer/ReleaseBuffer` loop (https://learn.microsoft.com/en-us/windows/win32/coreaudio/wasapi; official sample: https://github.com/microsoft/Windows-classic-samples/blob/main/Samples/Win7Samples/multimedia/audio/CaptureSharedTimerDriven/WASAPICapture.cpp).

### 3.2 Hotkeys

- **Toggle combos:** `RegisterHotKey(hwnd, id, MOD_CONTROL | MOD_WIN | MOD_NOREPEAT, vk)` → `WM_HOTKEY` (https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-registerhotkey). Fires on key-down only — unusable alone for PTT release.
- **Hold-to-talk:** `SetWindowsHookEx(WH_KEYBOARD_LL, LowLevelKeyboardProc, hModule, 0)` observing `WM_KEYDOWN`/`WM_KEYUP` (https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowshookexa). **Listen-only invariant applies:** we always `CallNextHookEx`, never swallow (same policy + teardown citation as §2.1); PTT bindings are modifier-only. Ops notes: dedicated thread with a pumping message loop; Windows silently removes hooks exceeding `LowLevelHooksTimeout` → health-check + reinstall watchdog; LL hooks are an AV/anti-cheat heuristic — document for support (https://copyprogramming.com/howto/how-to-hook-external-process-with-setwindowshookex-and-wh-keyboard). `GetAsyncKeyState` polling is the degraded fallback if the hook is stripped. (Handy's `rdev` wraps WH_KEYBOARD_LL underneath — INFERRED, research-platform §2.2.)

### 3.3 Insertion

1. **Primary: `SendInput` + `KEYEVENTF_UNICODE`** — `INPUT`/`KEYBDINPUT` with `wVk = 0`, `wScan = <UTF-16 unit>`; delivered as `VK_PACKET` → `WM_CHAR`, layout-independent, works across Win32/WPF/WinUI/Electron/browsers (https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput, https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-keybdinput, technique: https://batchloaf.wordpress.com/2014/10/02/using-sendinput-to-type-unicode-characters/). Surrogate pairs = two INPUT events; batch the whole string in one `SendInput` call.
2. **Bulk (>200 chars): clipboard + Ctrl-V** — `OpenClipboard`/`SetClipboardData(CF_UNICODETEXT)` + SendInput Ctrl+V, save/restore with the same delayed-restore discipline as §2.3 (Handy's Windows path is clipboard paste: research-platform §1.3/§2.3).
3. **Niche: UIA `IUIAutomationValuePattern::SetValue`** — only for whole-value fields we've profiled: Microsoft is explicit that **TextPattern cannot insert or modify text** ("do[es] not provide a means to insert or modify text": https://learn.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-textpattern-overview; insertion via ValuePattern else keyboard: https://learn.microsoft.com/en-us/dotnet/framework/ui-automation/add-content-to-a-text-box-using-ui-automation, https://learn.microsoft.com/en-us/dotnet/api/system.windows.automation.valuepattern.setvalue?view=windowsdesktop-8.0); `SetValue` replaces the entire value (no caret insert) and Chromium/Electron editors often don't expose ValuePattern → **UIA is read-mostly for us**. TSF is Microsoft's "designed for injection" answer but needs per-app TSF awareness — skipped (same TextPattern overview).
- **UIPI:** injection into elevated windows fails silently — "applications are permitted to inject input only into applications at an equal or lesser integrity level" (SendInput docs, above). Behavior: detect foreground elevation (`OpenProcess` → `GetTokenInformation(TokenElevation)` — INFERRED standard detection), then toast: "Can't type into an app running as administrator — transcript copied to clipboard." A `uiAccess=true` signed helper under Program Files is the known remedy — deferred (TBD-DECISION 4).

### 3.4 Context + per-app detection

Focused element: `IUIAutomation::GetFocusedElement()`; read `IUIAutomationValuePattern::CurrentValue` or `IUIAutomationTextPattern::GetSelection()/get_DocumentRange()→GetText(-1)` (TextPattern overview, above) — same minimal-scope rule as §2.4 (focused element only, tail-truncated, one-shot). Frontmost app: `GetForegroundWindow()` → `GetWindowThreadProcessId()` → `QueryFullProcessImageNameW` (https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getforegroundwindow); UWP hosts report `ApplicationFrameHost.exe` — resolve the child window's real PID (https://www.experts-exchange.com/questions/28931170/Retrieve-PID-of-MicrosoftEdge-exe-with-GetForegroundWindow.html).

### 3.5 Packaging, signing, updates (2026 state)

- **Installer: NSIS via electron-builder** — "NSIS is the default and recommended target"; **"Squirrel.Windows target is maintained, but deprecated"** (https://www.electron.build/docs/win/, https://www.electron.build/squirrel-windows.html). electron-updater differential NSIS updates; staged rollouts per CANON §3.4. (Wispr still ships Squirrel — CANON §2 stack evidence.)
- **Signing: Azure Trusted Signing, renamed "Azure Artifact Signing"** (https://azure.microsoft.com/en-us/products/artifact-signing) — CI-friendly, no hardware token; Microsoft recommends it for non-Store distribution; individual-developer onboarding is **US/Canada-only** as of research date (https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options). **EV no longer buys SmartScreen reputation** — the bypass "was removed in 2024"; all certs build reputation via clean download volume (https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation; setup war story: https://weblog.west-wind.com/posts/2025/Jul/20/Fighting-through-Setting-up-Microsoft-Trusted-Signing). Plan the first-week SmartScreen warning into launch comms.
- **Enterprise: MSIX** (Intune/SCCM); Electron's `autoUpdater` auto-detects MSIX vs NSIS packaging and supports MSIX feeds (https://www.electronjs.org/docs/latest/api/auto-updater). Stable upgrade GUID discipline (Wispr's MSI precedent: https://docs.wisprflow.ai/articles/1444083812-mdm-enterprise-deployment-guide).

### 3.6 Tray + Pill

Tray via `Shell_NotifyIcon` (menu per `05` §3/§4.13). Pill: `CreateWindowEx(WS_EX_LAYERED | WS_EX_NOACTIVATE | WS_EX_TOPMOST | WS_EX_TOOLWINDOW, …)`, composited via DirectComposition + Direct2D waveform, no focus steal, excluded from Alt-Tab; per-monitor-v2 DPI (`SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)` — INFERRED standard); auto-hide over exclusive fullscreen.

## 4. iOS (P1) — keyboard + Live Sessions

### 4.1 The hard constraint

Keyboard extensions **cannot record audio, even with Full Access** — OS-level: `CMSUtility_IsAllowedToStartRecording: … was NOT allowed to start recording because it is an extension and doesn't have entitlements to record audio` (https://developer.apple.com/forums/thread/742601, iOS 17-era, unchanged through iOS 18/26 — research-platform §3.1, NOT FOUND any lift). Apple's Full-Access grant list (network, shared container, pasteboard) omits the mic (https://developer.apple.com/documentation/uikit/configuring-open-access-for-a-custom-keyboard); the archived keyboard guide states dictation is not possible (https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/CustomKeyboard.html).

### 4.2 "Live Sessions" architecture (main app owns the mic)

Same shape Wispr proved reviewable: main app records during user-opened time windows; keyboard is a remote control + inserter (Flow Sessions: https://docs.wisprflow.ai/articles/7453988911-set-up-the-flow-keyboard-on-iphone, https://docs.wisprflow.ai/iphone/faq, launch coverage: https://9to5mac.com/2025/06/30/wispr-flow-is-an-ai-that-transcribes-what-you-say-right-from-the-iphone-keyboard/). Windows: **5 m / 15 m / 1 h / never** (parity, same sources; UI in `05` §4.12). Main app: `AVAudioSession(.record)` + `UIBackgroundModes: audio` (INFERRED — Wispr's background behavior unobserved, research-platform §6.6). IPC: **App Group** container (SQLite WAL) + **Darwin notifications** (`CFNotificationCenterGetDarwinNotifyCenter`), keyboard inserts via `UITextDocumentProxy.insertText(_:)` (architecture pattern: https://dev.to/omachala/apple-dictation-has-been-getting-worse-for-years-i-built-my-own-fix-5bde).

```
Handoff state machine (KB = extension, APP = container app; store = App Group SQLite)
KB:IDLE ──mic key──► session_active? ──no──► KB:NEEDS_SESSION (card deep-links app;
                     │yes                     mechanism = app bounce, Wispr precedent —
                     ▼                        exact ext→app open API TBD-DECISION 5)
KB:REQUESTED  — writes request row + posts darwin "sotto.req" ; 2 s timeout → NEEDS_SESSION
APP:RECORDING — AVAudioEngine + VAD; writes partial rows; posts "sotto.partial"
KB:STREAMING  — renders partials in status strip (proxy not yet touched)
APP:FINAL     — local/cloud result row + "sotto.final"
KB:INSERT     — insertText(formatted) → KB:IDLE ; failure → transcript pinned in strip + copy
Failures: mic revoked → APP posts "sotto.err(mic)" ; session expiry mid-utterance →
finish current utterance, then expire (grace ≤10 s); memory pressure in KB → drop
partial rendering, deliver final only.
```

### 4.3 App Review compliance (Guideline 4.4.1) + risk notes

- Must: provide typing without network and **without Full Access** (our full-QWERTY layout works standalone — `05` §4.12), show the next-keyboard button (`needsInputModeSwitchKey` / `handleInputModeList`), collect activity only to enhance keyboard functionality, no key repurposing (https://developer.apple.com/app-store/review/guidelines/). Full Access (`RequestsOpenAccess = YES`) is required only for App-Group/network features; disclosure copy must be honest (https://developer.apple.com/documentation/uikit/configuring-open-access-for-a-custom-keyboard).
- Risks: (a) mic purpose strings must attribute recording to the main app, never the keyboard; (b) Live Sessions naming/UX must not imply the keyboard records; (c) category is approvable — Wispr shipped Jun 3 2025 (https://techcrunch.com/2025/06/03/wispr-flow-releases-ios-app-in-a-bid-to-make-dictation-feel-effortless/); (d) IAP price parity rules — subscriptions offered on web + App Store (their listing shows IAP: https://apps.apple.com/us/app/wispr-flow-ai-voice-keyboard/id6497229487); Believer stays web-only (TBD-DECISION 6).

### 4.4 Extension memory budget

Target **<45 MB steady-state** in the keyboard. INFERRED ceiling ~48–60 MB: jetsam kills observed near ~48 MB (https://github.com/facebook/react-native/issues/31910) and ~60 MB reported (https://github.com/archagon/tasty-imitation-keyboard/issues/55); no official Apple figure (NOT FOUND). Consequence: **no on-device ASR in the extension** — models live in the main app (research-platform §3.3); keyboard renders text only, no web views, assets trimmed.

### 4.5 System integration

App Intents: `StartDictationIntent`, `StartLiveSessionIntent` (Action Button + Shortcuts — Wispr precedent: https://docs.wisprflow.ai/articles/4500510662-set-up-the-action-button-for-flow-on-iphone, Siri phrases: https://docs.wisprflow.ai/articles/1986921789-how-to-set-up-flow-shortcuts-for-iphone). ActivityKit **Live Activity**: Dynamic Island + Lock Screen session countdown with stop button (parity: https://wisprflow.ai/whats-new Jun 17 2026, iOS v1.62). Interrupted-dictation notification with one-tap copy/retry (same changelog). On-device ASR in the main app: Parakeet CoreML; evaluate `SpeechAnalyzer`/`SpeechTranscriber` (iOS 26) as the zero-download system option (https://developer.apple.com/documentation/speech/speechanalyzer; WER unbenchmarked — research-platform §6.7).

## 5. Android IME (P2)

- **IMEs are regular apps: record directly.** `InputMethodService` + `RECORD_AUDIO` + `AudioRecord` — precedent: **FUTO Voice Input** (voice IME + `RecognitionService` with on-device Whisper: https://github.com/futo-org/voice-input, https://voiceinput.futo.org) and whisperIME (https://github.com/woheller69/whisperIME). We also expose a `RecognitionService` so third-party keyboards (HeliBoard et al.) can use Sotto as their voice engine (integration pattern: https://cenotaph.prose.sh/heliboardvoiceinput) — distribution surface Wispr doesn't have.
- **Mic lifecycle:** capture inside the IME while visible; long dictations continue via a **foreground service with `foregroundServiceType="microphone"`**; Android 12+ shows the green privacy indicator whenever we hold the mic — INFERRED (standard platform behavior; research files silent). Insert via `InputConnection.commitText()`; partials via `setComposingText()` — INFERRED standard IME API.
- **Banking-app auto-pause:** package-name denylist auto-pauses dictation in financial apps — Wispr precedent, 50+ apps (https://docs.wisprflow.ai/articles/4909908692-banking-app-detection-support-in-wispr-flow); ours ships user-visible and user-extensible (trust posture). Also suppressed in password/numeric fields (their bubble precedent: https://docs.wisprflow.ai/articles/6409258247-starting-your-first-dictation).
- **Play Data safety form:** local mode → "no data collected" (ephemeral on-device processing); cloud opt-in flips audio to "collected, processed ephemerally, not shared/not used for training (ZDR)" — INFERRED mapping of our architecture onto the form; legal review required. Work-profile support + secure sign-out wiping local transcripts (parity: https://docs.wisprflow.ai/articles/1522331174-using-wispr-flow-on-android-work-profiles).

## 6. Linux (P2/P3 — differentiator; CANON §3.6, Handy's 23k+★ shows demand)

- **X11 (works today):** hotkeys `XGrabKey`; typing via XTEST `XTestFakeKeyEvent` with temporary keysym remapping for Unicode (technique: https://isamert.net/2022/08/12/typing-unicode-characters-programmatically-on-linux-and-macos.html); bulk via clipboard + synthesized Ctrl-V.
- **Wayland reality check (all INFERRED — research files don't cover Wayland; validate in a spike):** no global key grabs → `org.freedesktop.portal.GlobalShortcuts` (xdg-desktop-portal) where implemented; typing via `zwp_virtual_keyboard_manager_v1` (wlroots family) or `zwp_input_method_v2`; `ydotool` needs its daemon + `/dev/uinput` permissions (udev rule — sudo-flavored setup we must document); GNOME implements neither wlr protocol → portal/EIS path only; Pill via `wlr-layer-shell` on wlroots, plain always-on-top X11/XWayland window elsewhere.
- **Prior art:** Handy ships cross-platform dictation on Linux with `rdev`/`enigo` + clipboard output (https://github.com/cjpais/Handy, https://handy.computer/, https://github.com/cjpais/Handy/blob/main/AGENTS.md). Wispr has **no Linux app** — their "Linux" doc covers WSL/remote desktops only (https://docs.wisprflow.ai/articles/6478598909-using-flow-with-linux-wsl-and-terminal-applications).
- **Scope:** dictation-everywhere with reduced context (AT-SPI2 too inconsistent for the focused-element read — INFERRED); per-app styles keyed on window class only. Packaging: **AppImage + .deb** via electron-builder; Flatpak/Snap deferred (sandbox vs uinput — INFERRED; TBD-DECISION 7).

## 7. Offline strategy

### 7.1 Model download manager

| Artifact | Engine | Size (INFERRED unless cited) | Notes |
|---|---|---|---|
| parakeet-tdt-0.6b-v3 (CoreML fp16) | CoreML/ANE | ~1.2 GB | 600 M params (https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) |
| parakeet-tdt-0.6b-v3 (ONNX int8) | ONNX/DirectML | ~0.6 GB | Windows/Linux |
| whisper large-v3-turbo (GGML q5) | whisper.cpp | ~0.6 GB | multilingual fallback (https://github.com/ggml-org/whisper.cpp) |
| silero_vad v5 (ONNX) | onnxruntime | ~2 MB | cited: https://github.com/snakers4/silero-vad |
| qwen2.5-3b-instruct (Q4, optional) | llama.cpp | ~1.9 GB | local formatting tier (CANON §3.4) |

Signed catalog JSON (ed25519) fetched over the egress-logged client; resumable ranged downloads; **SHA-256 verified before activation** (hash shown in Models UI, `05` §4.10); storage under `models/` (§1.4); disk preflight + delete/update; download can start during onboarding mode-choice and continue in background.

### 7.2 Graceful cloud→local degradation (differentiator #4, CANON §3.2)

Health monitor: 2 consecutive WS connect failures OR p95 > 1.2 s over a 60 s window OR provider 5xx → **auto-switch to local engine mid-flight**: current utterance finishes on whichever path already has audio; next utterance is local. Pill shows a persistent `LOCAL` badge + one toast ("Cloud degraded — using on-device model"); switch-back requires 60 s of verified health (hysteresis, no flapping). User pin (menu bar/tray Mode) always wins. Contrast: Wispr is cloud-only — connection loss means "audio preserved, retry later" (https://wisprflow.ai/data-controls, https://docs.wisprflow.ai/articles/3834764683-why-vpns-or-security-tools-can-block-wispr-flow), which is what their Jun 2026 outage window exposed (https://wisprflow.ai/whats-new).

### 7.3 Airplane-test acceptance criteria (release gate, every desktop build)

1. Fresh boot, radios off, signed-in state: app launches, Pill live, no blocking spinner.
2. First dictation into TextEdit/Notepad completes ≤ **500 ms p50** hotkey-release→inserted (CANON §3.5 local budget).
3. Dictionary, snippets, styles, Edit Mode (rule-tier), History search all function.
4. `egress_log` shows **zero** rows for the offline window except suppressed-and-queued entries.
5. On reconnect: queued sync (if opted in) flushes; word counters reconcile; no duplicate history rows.
6. Model-download resume: kill network mid-download, resume completes with valid SHA-256.

## 8. QA matrix

### 8.1 OS versions

| Platform | Versions under test |
|---|---|
| macOS | 14 Sonoma · 15 Sequoia · 26 Tahoe (Apple Silicon primary; Intel = whisper.cpp-CPU tier — INFERRED perf, TBD-DECISION 8) |
| Windows | 10 22H2 (floor) · 11 23H2 · 11 24H2+ |
| iOS | 18 · 26 · current beta (Wispr tracks iOS 27 beta — https://wisprflow.ai/whats-new Jul 2 2026) |
| Android | 13–16 (Wispr supports 16: https://wisprflow.ai/whats-new Apr 24 2026) |
| Linux | Ubuntu 24.04 LTS (X11 + GNOME Wayland) · Fedora latest (wlroots via Sway spot-checks) |

### 8.2 Top-30 target apps × insertion method (desktop)

| # | App | Primary | Fallback | Known quirk / cite |
|---|---|---|---|---|
| 1 | Chrome (forms, Gmail) | AX / SendInput-U | paste | — |
| 2 | Safari (macOS) | AX | paste | — |
| 3 | Edge | SendInput-U | paste | UWP host PID quirk §3.4 |
| 4 | Firefox | AX / SendInput-U | paste | AX coverage weaker — verify |
| 5 | Arc | paste | type | Chromium/Electron-ish AX |
| 6 | Google Docs (any browser) | paste | type | ignores AX value writes (§2.3) |
| 7 | VS Code | paste | type | Electron AX (electron#36337) |
| 8 | Cursor | paste | type | same; file-tagging context parity target (https://docs.wisprflow.ai/articles/9805771321-file-tagging) |
| 9 | Windsurf | paste | type | Electron |
| 10 | JetBrains IDEA | paste | type | Java AX bridge — INFERRED |
| 11 | Xcode | AX | paste | native AX good |
| 12 | Zed | AX | paste | native; verify |
| 13 | Sublime Text | paste | type | custom widget toolkit |
| 14 | Terminal.app | paste | type | no AX set (§2.3) |
| 15 | iTerm2 | paste | type | terminals fully support paste (Dictura/TypeVox cites §2.3) |
| 16 | Warp | paste | type | Electron-adjacent |
| 17 | Windows Terminal | SendInput-U | paste | — |
| 18 | Claude Code / AI CLIs (in terminal) | paste | type | long-text visibility test (Wispr precedent: https://wisprflow.ai/whats-new May 1 2026) |
| 19 | Slack | paste | type | Electron |
| 20 | Discord | paste | type | Electron |
| 21 | MS Teams | SendInput-U / paste | type | WebView2 |
| 22 | WhatsApp Desktop | paste | type | — |
| 23 | Telegram Desktop | AX / SendInput-U | paste | Qt native |
| 24 | Apple Notes / Mail.app | AX | paste | best-case AX |
| 25 | MS Word (Win+mac) | UIA ValuePattern? → paste | SendInput-U | Office UIA is bespoke — profile |
| 26 | Outlook | paste | SendInput-U | — |
| 27 | Excel (cell edit) | SendInput-U | paste | formula bar focus test |
| 28 | Notion | paste | type | Electron |
| 29 | Obsidian | paste | type | Electron |
| 30 | Linear | paste | type | Electron |

**Pass criteria (every cell):** (a) verbatim insertion — Unicode incl. emoji, CJK, RTL; (b) caret lands at end of inserted text; (c) clipboard restored ≤500 ms with identical contents (paste path); (d) zero focus steal (Pill never activates); (e) latency within CANON §3.5 — cloud p50 ≤700 ms / p95 ≤1.2 s / p99 ≤1.8 s, local p50 ≤500 ms (hotkey-release→inserted); (f) context read touched only the focused element (assert via instrumented capture build); (g) `session.insert_method` recorded correctly.

Stage budget reference (cloud path; adapted from research-platform §4.4 — INFERRED breakdown, components cited): capture+VAD 10–35 ms · partials run 150–300 ms behind speech (https://elevenlabs.io/realtime-speech-to-text, https://www.assemblyai.com/blog/introducing-universal-streaming) · `Finalize` flush 100–300 ms (https://developers.deepgram.com/docs/finalize) · LLM cleanup 200–500 ms · insertion <50 ms.

### 8.3 Secure-field behavior tests (must refuse + notify, never insert, never read)

macOS: Safari password field · Terminal "Secure Keyboard Entry" · loginwindow stuck-state recovery (§2.5) · 1Password/Bitwarden unlock fields. Windows: UAC prompts + elevated apps (UIPI message, §3.3) · Credential Manager dialogs · RDP lock screens. Assertion: no audio→text ever routed to a field flagged secure; History row records `state='copied'` with notice.

### 8.4 Multi-monitor / DPI

Mixed-scale setups (100/150/200%; Retina + 1080p): Pill renders on the display containing the focused window, correct per-monitor DPI (§3.6), no blurry text after monitor hop; notch/menu-bar/Dock/taskbar clamping; fullscreen Spaces (`.fullScreenAuxiliary`) and exclusive-fullscreen auto-hide.

### 8.5 IME / international keyboards

- Layout-aware paste: QWERTZ, AZERTY, Dvorak, Turkish-F — regression test the exact Wispr failure (V-key resolved once at start: https://docs.wisprflow.ai/articles/1621472516-flow-fails-to-detect-text-fields-or-inserts-incorrectly-on-non-qwerty-keyboard-layouts); switch layout mid-session, insertion must still land.
- CJK IMEs (JP romaji, CN pinyin, KR): insertion while a composition is open must commit or cancel composition first — never interleave `WM_CHAR`/unicode events into an active composition (test in Word, Chrome, Notepad; macOS equivalent with Hiragana input source).
- RTL (Arabic/Hebrew): caret ends logical-end; mixed-direction strings verbatim.

### 8.6 Accessibility-tool coexistence

VoiceOver on macOS + NVDA/Narrator on Windows running concurrently with Sotto: state announcements fire only on state edges (no spam), no double-speak of inserted text (screen reader reads the app's own echo, we don't announce content), our one-shot AX/UIA reads never contend with SR cursors (no observers on other apps, §2.4), Pill reachable/dismissable via keyboard, dictation into the SR's focused element lands correctly. Session-cap warning (19:00/20:00 — cap parity https://wisprflow.ai/whats-new) surfaces as both sound + Pill text (`05` §6).

## TBD-DECISIONS
1. TBD-DECISION: Globe-key suppression spike — can a **listen-only** posture coexist with a clean Fn UX on all keyboard models, or is "Press 🌐 → Do Nothing" onboarding unavoidable? (research-platform §6.1)
2. TBD-DECISION: SQLCipher (passphrase-encrypted local DB) vs FileVault/BitLocker-only for history at rest.
3. TBD-DECISION: PPPC pre-grant scope for enterprise MDM — Accessibility yes; Input Monitoring likely user-only (verify with Jamf).
4. TBD-DECISION: `uiAccess=true` signed helper for elevated-window typing on Windows — ship or document-around.
5. TBD-DECISION: iOS keyboard→app bounce mechanism (extension `open(_:)` restrictions) — needs device spike; Wispr's bounce proves it's shippable.
6. TBD-DECISION: Believer tier web-only vs IAP (App Store pricing-parity risk).
7. TBD-DECISION: Linux Flatpak feasibility given uinput/portal needs.
8. TBD-DECISION: Intel-Mac support tier (whisper.cpp-CPU only?) and min hardware line.
9. TBD-DECISION: local API/MCP server (differentiator #6) process placement — inside `sotto-infer` vs separate daemon; spec owed in `08`/API doc.
