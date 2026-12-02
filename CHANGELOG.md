# Changelog

## [v6.2.2] - 2026-12-02 — M1 + M2 Auto-Load & Level-Triggered Recovery Overhaul

-   **Eliminated False Permanent Host Blacklisting & Closed M1/M2 Launch Gaps (**`install.mjs` **/** `core/daemon.mjs`**)**:
    
    -   **Automatic Idle Client Takeover During** `install` **(3-State Session Ancestry Guard)**: `detectAntigravityHostSessionContext()` distinguishes external terminals (`Terminal.app` / `PowerShell` / `CMD`), Antigravity's built-in terminal, and in-app AI Agent tool calls (`ANTIGRAVITY_SOURCE_METADATA`). Running `node install.mjs install` from an external terminal while an idle unflagged Antigravity window is open now smoothly relaunches and verifies injection automatically (`1.2s` detached handoff from integrated terminal; safely deferred inside AI Agent turns).
    -   **Cold-Boot** `.db-wal` **Grace + Level-Triggered Deferral (**`hasSustainedConversationWalActivity`**)**: Ignores single cold-boot session-restoration `.db-wal` touches within the first `4.5s` of process birth (resetting stale `prev.seenAtMs < procBirthMs` snapshots across restarts) unless multi-tick WAL growth occurs, and converts genuine active WAL streaming from permanent PID blacklisting (`exempt`) to temporary per-tick deferral (`defer`).
    -   **Adaptive Cold-Start Windows +** `PT1M` **Windows Keep-Alive**: Expanded cold-start takeover windows from `12s`/`25s` to `35s` (normal), `65s` (fresh daemon resurrection), `90s` (`--updated` / recent client binary update), and `120s` (early OS boot `os.uptime() < 240s`), paired with a `1-minute` (`PT1M`) Windows Scheduled Task keep-alive interval.
    -   **Windows Explorer Right-Click,** `antigravity://` **Protocol & Startup M1 Coverage + Stale Tab Auto-Heal**: Patches `Directory\shell`, `Directory\Background\shell`, `*\shell`, `Drive\shell`, `Applications\Antigravity*.exe\shell\open`, and `antigravity(-insiders)\shell\open` registry commands (including zero-admin `HKCU` shadowing of `HKLM` machine installs and clean `uninstall` restoration) plus `Startup` `.lnk` shortcuts; separates consecutive *unconfirmed* failures (`max 3`) from healthy user restarts (`4s` confirmed cooldown), evaluates `stable` / `insiders` channels independently, and auto-replaces stale `v6.2.0` `__/` Token Analytics tabs with `/pane`.
    -   **Colorful Token Analytics Dashboard Icon, Restored Offline Risk-Minimizing Subtitle & Model-Effort Spacing Polish (**`plugins/chuanban-token-analytics/` **/** `core/theme.css`**)**: Added a custom multi-color analytics chart icon (`assets/logo.svg`, replacing the default puzzle-piece icon across the sidebar, auxiliary pane tabs, plugin cards, and Settings launcher), restored the original `v6.1.7` offline passive calculation subtitle, and refined optical spacing between the model name and thinking-effort label in `[data-testid="model-selector-trigger"]`.

## [v6.2.1] - 2026-12-02 — Dual-Entrypoint Token Analytics (Home Full-Pane + Chat Side-Pane)

-   **Fixed Settings** `Token Analytics ↗` **Launcher on Home Screen (**`/` **No Active Chat) via Dual Native Sidecar Entrypoints (**`chuanban-token-analytics` **/** `core/runtime.js`**)**:
    
    -   Registered non-overlapping `/pane` (`SIDECAR_UI_ENTRYPOINT_AUX_PANE`) and `/global` (`SIDECAR_UI_ENTRYPOINT_SIDEBAR`) views in `sidecar.json` (served alongside `/` in `main.mjs`) to match Antigravity `2.37.0`'s route architecture where `aux_pane` only mounts inside `/c/<cid>` conversation views.
    -   Clicking `Token Analytics ↗` inside Settings now opens the right-side Auxiliary Pane during active conversations and instantly opens the native full-width 4-column dashboard (`/view/sidecar/...:/global`) when on the Home screen (plus adds a native one-click `Token Analytics` item under the left sidebar's **Plugins** section, with SPA `pushState` fallback when the sidebar is collapsed).

## [v6.2.0] - 2026-12-02 — Antigravity `2.37.0` Native Architecture Overhaul, 8-Preset SSoT Bridge/Yield Engine & Zero-CDP Token Analytics Sidecar

-   **Refactored into a 3-Layer Official-Engine-Aligned Architecture (**`tokens/` **SSoT +** `bridge` **↔** `yield` **Variable Injection + Native Plugins)**:
    
    -   **8 Canonical SSoT Presets (**`chuanban-antigravity-themes`**)**: Unified all 5 light presets (`morandi`, `absolutely`, `claude-desktop-purewhite`, `vintage-deep`, `meadow`) and 3 dark presets (`onyx`, `claude-warm`, `forest-night`) onto Antigravity `2.37.0`'s `exa.cortex_pb.PluginThemeItem` 18-slot `seeds` \+ 18-slot `syntax` \+ 2560×1792 wallpaper contract (preserving all 41 legacy aliases).
    -   **Zero Hardcoded Static Palettes (**`core/theme.css` `-68.5%`**, Pure-English** `runtime.js` `-33%`**)**: Removed ~190 KB of hardcoded selector color tables in favor of atomic `#ag-theme-bridge-vars` injection (`bridge` mode) with zero-rewrite automatic handoff (`yield` mode) when `jetski.pluginThemePresetCache.v1` activates an official plugin theme; natively supports `jetski.contrast = "2"` Strong Contrast 4-slot overrides + 55% wallpaper veil, three-layer WCV `[data-has-browser-hole="true"]` transparency auto-retreat, and Windows `customWindowControls` guard.
-   **Migrated Full SQLite Token Analytics to a Zero-CDP Native Sidecar UI Plugin (**`chuanban-token-analytics`**)**:
    
    -   Moved the 1,100+ DB historical Token Analytics dashboard out of the Settings modal into an official `sidecar_sdk` right-side Auxiliary Pane plugin (`SIDECAR_UI_ENTRYPOINT_AUX_PANE`) with full `v6.1.7` parity: 5 time ranges (`Today / 7d / 30d / 90d / All`), 4 metrics (`Equiv. Cost / Total Tokens / Net New / API Calls`), truncation-free responsive `2×2` / `4-col` KPI cards + dual-row offline API reference cost pill, 26-week month/weekday heatmap + 14-day bars with click-to-drill-down, `#ag-ta-cursor-tip` instant breakdown tooltips, `Claude & GPT` shared quota pool indicators, `#ag-ta-search-input` real-time search, `Shift+Click` cache-bypass rescan, and `user/config.json` `tokenPricing` overrides — cutting `64.6 KB` from `core/daemon.mjs` and adding an instant `Token Analytics ↗` Settings launcher; `install.mjs` (`install` / `upgrade` / `uninstall` / `doctor`) deploys and hot-reloads both bundled official plugins with Windows NTFS lock-safe in-place sync.

## [v6.1.7] - 2026-12-01 — M2 Post-Update Cooldown Fix, Token Analytics `/btw` Deduplication & Amark Context-Menu Fix

-   **Fixed M2 Cold-Start Auto-Relaunch 60s Cooldown Permanently Exempting Secondary Restarts After Client Updates (**`core/daemon.mjs` **/** `install.mjs`**)**:
    
    -   **Two-State Per-Channel Cooldown + 5-Minute Burst Circuit Breaker**: Once a relaunched host page passes `promoteToHost()` verification, the daemon records a per-channel `cdpConfirmedAtMs` marker in `ag-cdp-relaunch-guard.json` and narrows subsequent debounce cooldown from `60s` to `8s` (`>= 3s` post-confirmation), preventing legitimate quick restarts after updating (e.g., within 40s) from dropping CDP injection. Unconfirmed/failed relaunches keep the strict `60s` cooldown, backed by a hard `3`-relaunches-per-`5min` per-channel burst circuit breaker.
    -   **Window-Aware Deferral & Visible Logging**: When remaining cooldown fits well within the process's remaining cold-start window, the daemon defers for the next poll tick instead of permanently exempting the PID; genuine guard exemptions now log to stdout as well as `ag-theme-daemon.log` with the exact `install.mjs relaunch` hint.
-   **Fixed** `/btw` **Side Question (**`trajectory_type = 22`**) Duplicate Parent History Counting & Untitled Orphan Rows (chuanban-antigravity-theme-patch#57 ·** `core/daemon.mjs` **/** `core/runtime.js`**)**:
    
    -   **Dual-Layer Fork History Deduplication (**`TA_CACHE_SCHEMA_REV = 6`**)**: Filters cross-cascade cloned `gen_metadata` rows (`kv.cascade_id !== dbId`) directly at parse time and enforces deterministic global `request_id` deduplication (`main session → subagent → /btw side question`) during aggregation, eliminating 20–30% token inflation across multi-branch sessions and preventing deleted-parent ghost resurrection.
    -   **Rewind-Safe Parent Lineage & Zero-Extra-I/O Prompt Snippet Folding**: Scans `parent_references` in reverse order for the latest foreign `cascade_id` (`field 6 !== dbId`, immune to intra-session edits/rewinds), extracts the opening `/btw` prompt snippet, and folds side questions cleanly under their parent session with a dedicated `/btw` badge without polluting `subagentCount` KPIs or the `Subagents` scenario bar.
-   **Fixed** `Open in Amark` **Context Menu Hijack on** `brain/` **Artifacts & Silent** `.txt` **Preloads (**`core/runtime.js`**)**:
    
    -   Replaced synthetic `file.clickableEl.click()` after `__agOpenInAmark` with direct `ensureAmarkOpenInAuxPane({ waitForConversationRoute: false })` activation (resolving primary `/c/<cid>` route ID first so right-clicking inside `/btw` popups also targets the active side pane), bypassing the host's hardcoded `brain/<cid>/*.md` native Artifact preview hijack and enabling `.txt` files to open the Amark side pane directly.
    -   Restored the `Open in Editor` item alongside `Open in Amark` on Markdown file pills so native Artifact review (`Proceed` button) and Amark editing coexist cleanly.

## [v6.1.6] - 2026-12-01 — Amark Lexical Single-Paste Fix & Full-Page Auto-Retreat to Side Pane

-   **Fixed Lexical Double-Paste Race & Added Full-Page (**`global`**) Auto-Retreat to Right Side Pane (**`core/runtime.js` **/** `core/daemon.mjs`**)**:
    
    -   Replaced synchronous `editable.textContent` fallback probing after `execCommand('insertText')` in `injectTextIntoEditable()` with a clean `selectAll` \+ synchronous `ClipboardEvent('paste')` (`ev.defaultPrevented`) check, eliminating duplicate prompt injection on Lexical composers.
    -   Upgraded `_theme_bridge_caps.json` (`version: 2`, `openAuxPane: true`) and added `data-testid`-driven `ensureAmarkOpenInAuxPane()` (supporting both `2.36.0` `new-tab-search-input` launcher and classic extension menus) so starting a new conversation from full-page Amark automatically slides open the right-side `aux_pane` with the active manuscript intact.

## [v6.1.5] - 2026-12-01 — Amark Full-Page New Conversation Bridge & Maximized Floating Composer Fix

-   **Added Zero-Coupling** `Amark` **Front-Half New Conversation Bridge & Live Capability Beacon (**`core/daemon.mjs` **/** `core/runtime.js`**)**:
    
    -   Publishes `focus/_theme_bridge_caps.json` (with live `pid`, auto-cleaned on disable/uninstall/exit) and watches `focus/_create_chat_request.json` inside the existing `amarkFocusWatchers` (zero extra watchers when Amark is absent).
    -   Exposes `window.__ag_amark_create_conversation` \+ `amark:create-conversation` `postMessage` dual channel (strict `requestId` deduplication and `/c/...` old-chat write guard), allowing full-page (`global`) Amark views to launch fresh workspace conversations and submit initial prompts in one click when the theme is active.
-   **Fixed Maximized Side-Pane Expanded Floating Composer & Voice Dictation Top Corners, Stray Divider, Elevation Shadow & Bottom Clearance (**`core/theme.css`**)**:
    
    -   Exempted the expanded floating composer's closed `0fr` shelf wrapper (`:not(:has(> .agy-floating-composer-shelf-wrap:not([data-open="true"])))`) and locked concentric `21px` outer border radius so `.surface-composer-card` no longer clips its top corners to `0px` or draws a stray top divider when no status shelf is open (while preserving seamless tray styling when open, plus preserving `.text-red-500` on active voice recording indicators).
    -   Restored floating elevation drop shadows across all light/dark presets for `.agy-floating-composer-pill` and `.agy-floating-composer-expanded`, and raised `.agy-floating-composer-host` bottom clearance to `36px` (`9px` clear of `27px` side-pane status bars such as Amark).

## [v6.1.4] - 2026-11-30 — Offline Public API Cost Estimation, Pop-Open Lag Elimination & Phase-2 CSS Selector Optimization

-   **Added Offline Official API Cost Estimation (**`Approx. / $xxx`**), Zero-Effect Instant Cursor Tooltip & Passive Compliance Subtitle (**`core/runtime.js` **/** `core/theme.css` **/** `core/daemon.mjs`**)**:
    
    -   **100% Offline Public API Rate Estimation**: Built-in 2026 rate table for Anthropic Claude (Opus 5.5/4.6, Sonnet 5.5/4.6, Haiku 5.5/4.5), Google Gemini (Gemini 3 Pro / 2.5 Pro, 3.8/3.5 Flash, Flash-Lite, plus equivalent Pro/Flash reference rates for Carbon/Neon/Argon/Hydrogen codenames), and GPT-OSS 120B/20B (Vertex MaaS), with optional `tokenPricing` overrides in `user/config.json`. Displayed as a vertical 2-line capsule (`56×47px`, flush with title & primary KPI digits) on KPI Card #1, inside daily heatmap hover tooltips, and as an aligned `subgrid` column (`13:7` balanced split for zero clipping across both long model names and scenario labels in `1022px` modals) in `By Model` / `Quota Pool` rows.
    -   **Zero-Effect Instant Cursor-Following Tooltip (**`#ag-ta-cursor-tip`**)**: Replaces flaky Electron native `title` tooltips with a minimal semi-opaque dark bubble (`rgba(28, 29, 32, 0.94)`, `0ms` instant show/hide, `box-shadow: none`, pure `translate3d` cursor tracking) across metric tabs and cost pills.
    -   **Intuitive 4-Tab Metric Labels & Plain-English Passive Compliance Subtitle**: Updated the metric switcher to `Equiv. Cost ｜ Total Tokens ｜ Net New ｜ Calls` and replaced the technical database glob subtitle with `No active official API queries — passively computed offline from local databases to minimize account risk`.
    -   **Optional Zero-Coupling** `Amark` **Plugin Bridge (**`core/daemon.mjs` **/** `core/runtime.js`**)**: Passively detects `~/.gemini/config/plugins/amark/plugin.json` — when Amark is installed, surfaces `Open in Amark` on `.md/.markdown` file pills and routes `_activated_chat.json` reverse conversation switches (cleanly tearing down global hooks on disable); incurs zero watchers, globals, or menu items when Amark is absent.
-   **Eliminated Home-to-Chat & Branch Conversation Pop-Open Overhead (**`-99.2%`**) + Phase-2 Blink Selector Deep Tax Cut (**`core/theme.css` **/** `core/runtime.js`**)**:
    
    -   **Removed Root** `<html data-ag-page-type="home|chat">` **Mutations on Navigation**: Anchored the Home composer tray divider override directly to `div.agy-home` instead of mutating `<html>` during React's conversation mount frame, cutting patch pop-open overhead on macOS `2.36.0` from `+17.23ms` **down to** `+0.13ms` **(**`-99.2%`**)**.
    -   **Eliminated All** `35` `.select-text:not([role="dialog"] *)` **Ancestor Walks &** `29/32` `[class*=]` **Substring Selectors**: Restored plain `.select-text` in active chat sheets (re-enabling Blink's 64-bit `SelectorFilter` Bloom filter) while moving the `[role="dialog"] .select-text` UI reset into cold `#ag-ui-widgets-settings` (`disabled = true` whenever no dialog is open); converted Tailwind `[class*=]` selectors into exact `class_rules_` O(1) tokens and split disjunctive composer footer `:is(...)` ancestors (`-67.1%` full-tree style recalc delta, `0` unintended style diffs across `640` assertions).
    -   **Deferred Route Scanning During Split Animations & Smoothed** `2.36.0` `[data-peek-surface]` **Delay (**`modules.perfShield`**)**: Expanded `isAuxSplitEl` to cover `[data-split-sized]` and `[data-peek-surface]` transitions (deferring `checkRouteAndMountMetrics()` until slide completion), aligned `[data-peek-surface] > *` transition timing (`90ms / 65ms` instead of the native `330ms` blank pause after a `200ms` slide), and scoped `.agy-sidebar-row` transitions away from `transition: all`.
    -   **Fixed Empty Ghost Box Below** `/` **Slash Commands &** `@` **Mentions in** `meadow` **/** `forest-night` **(**`core/theme.css`**)**: Replaced broad `[role="listbox"]` card/border overrides with `[data-select-popup]`, `[data-mention-menu]:where([role="listbox"])`, and `[data-chat-mention-menu]:where([role="listbox"])` so Lexical's invisible caret-positioning anchor (`#typeahead-menu[role="listbox"]`) and inner `Select.List` containers remain borderless and transparent.

## [v6.1.3] - 2026-11-30 — Settings Modal × Token Analytics State-Machine & Base UI `2.36.0` Lifecycle Hardening

-   **Fixed Unexpected Jumps from Settings → Conversations (**`Show N breakdowns`**) to** `Token Usage` **& Lingering Base UI** `data-closed` **States (**`core/runtime.js` **/** `core/theme.css`**)**:
    
    -   **Enforced DOM Single Source of Truth**: Removed the reverse state-write in `syncSettingsModal()` where closure `tabActive` could re-stamp `data-ag-token-tab-active="1"` onto `.settings-modal-container` during unrelated subtree mutations; `Token Usage` now activates solely on explicit navigation (`setTokenTabActive(modal, true)` or one-shot `pendingOpenTokenTab` consumption) and automatically clears dangling `tabActive` flags when the modal lacks the active attribute.
    -   **Added** `[data-ag-native-settings-scroll="1"]` **to** `MODAL_FAST_SKIP_SEL`: Short-circuits `MutationObserver` callbacks in `O(1)` for local DOM expansions inside native Settings panes (such as `Customizations → Show N breakdowns`).
    -   **Handled Antigravity** `2.36.0` **Base UI** `data-closed` **/** `data-ending-style` **/** `inert` **Portal Persistence Across All Module Modes**: Updated `findActiveSettingsModal()`, `syncSettingsAppearanceUpdateDot()`, `SETTINGS_SURFACE_SEL`, `backdropObs`, and a global `settingsSurfaceAttrObs` (covering `modules.tokenAnalytics: false` as well) so closing/closed modal containers are never mistaken for active dialogs, lingering `[data-ag-token-tab-active]` attributes and `#ag-ui-widgets-settings` are cleaned up immediately on close, and hidden windows (`document.hidden`) fall back to a `16ms` timer when `requestAnimationFrame` is throttled.
    -   **Decoupled Fullscreen Drawer (**`modalFullScreen`**) & Stacked Mobile (**`mobileLayout`**) Lifecycles**: Allows `#ag-token-analytics-panel` to mount independently before `[data-testid="settings-sidebar"]` opens, captures the baseline nav item once the drawer mounts, auto-closes the `.surface-opaque.absolute.bg-sidebar` slide-over drawer both when selecting `Token Usage` and when returning to the already-selected Redux screen (e.g. `Conversations -> Token Usage -> Conversations`), and disarms dangling `tabActive` / `pendingOpenTokenTab` states in stacked mobile mode.
    -   **Eliminated Stale Closures, Empty Search-Filter Baselines & Unreachable Trigger Windows**: Queries `[data-testid="settings-sidebar"]` and the active `.settings-modal-container` dynamically (excluding the sidebar `Show All` toggle from exiting `Token Usage`, and unconditionally resetting `tabActive` on any native nav click), handles `__ag_ta_prev_active_nav === ''` during search filtering, and validates `[data-testid="settings-button"]` before arming `window.__ag_open_token_analytics_tab()` (`1200ms` timeout).

## [v6.1.2] - 2026-11-29 — Dual-Platform Blink Hash-Bucket CSS Optimizer, 6-Sheet Lazy Partitioning & `perfShield`

-   **Dual-Platform Rendering Overhead Reduction: Blink Hash-Bucket CSS Unwrapping, OS Branch Pruning & 6-Sheet Cold/Hot Partitioning (**`core/daemon.mjs` **/** `core/theme.css` **/** `core/runtime.js` **/** `install.mjs`**)**:
    
    -   Added `optimizeCssForBlinkBuckets()` build-time optimizer with prefix `:where()` specificity borrowing, exact specificity equality assertions, and combinator/pseudo-element guards to unwrap rightmost `:is(...)` into Blink hash buckets (`tag_rules_` / `class_rules_` / `attr_rules_`) and prune opposite-OS branches (`darwin` vs `win32`), cutting ~38–41% of patch style-recalc overhead on 16k-node sessions with `0` computed-style diffs across light/dark/hover/focus/settings.
    -   Fixed 7 dead `html[data-ag-os="..."] :is(html[...])` nested selectors, restoring crisp `font-weight: 600` prose bolds in `meadow` / `forest-night` on Windows (`win32`) and subtle ink glow in `forest-night` on macOS (`darwin`), while eliminating `[data-markdown-root] *` subtree wildcards.
    -   Split injected CSS into 6 lifecycle-managed `<style>` sheets (`#ag-font-faces`, `#ag-custom-fonts`, `#ag-custom-fonts-dark` disabled in light mode, `#ag-ui-widgets` hot pill only, `#ag-ui-widgets-settings` 275 rules activated synchronously only when Settings opens, and `#ag-ui-widgets-ctxmenu` activated only on right-click), plus pre-rollback `--cleanup-only` cleanup.
    -   Refactored `syncMetricsResizeObserver` to cache border-box widths (`ResizeObserverEntry.borderBoxSize`) and pill text widths without forced synchronous reflows, added synchronous `data-ag-page-type` updates on navigation, and added `WeakRef` \+ cascade/tab key `focusin` short-circuiting.
-   **Added** `modules.perfShield` **Host Rendering Bottleneck Shield (Default** `true`**, Configurable in** `user/config.json`**; Experimental** `perfShieldContain` **Default** `false`**)**: Isolates `status-loading-spinner` (`contain: layout style`) and pauses infinite background animations when the window is hidden (`document.hidden`); tightens right-side branch drawer (`aux-pane-split` \+ `margin-right`) width transitions from `500ms` to `var(--ag-aux-slide-duration, 200ms)` under `prefers-reduced-motion: no-preference` while keeping left sidebar `margin-left` at `500ms`, preserving Windows ClearType subpixel AA on menus, and deferring metrics pill relayout until slide completion.

## [v6.1.1] - 2026-11-29 — Deterministic Update Packaging, Multi-Mirror SemVer 2.0 Arbitration & RC Pre-release Isolation

-   **Fixed Hot-Upgrade Archive Drift (#55), Stale CDN Mirror Race & Added Full-Bundle Auto-Fallback (**`install.mjs` **/** `core/daemon.mjs`**)**: Made `buildManifest()` idempotent and normalized ZIP entry timestamps (`2026-01-01T00:00:00Z`, `-X` on macOS/Linux, `.NET 4.8` `ZipArchiveMode::Create` stream-ordered `LastWriteTime` on Windows) with `dist/latest.json` self-verification so `README.md`/`assets/` rebuilds never alter `core-update` SHA-256; added minute-bucket cache-busting on `latest.json`, upgraded mirror probing from `firstTruthyAsync` to highest-SemVer arbitration (strictly honoring `--mirror`), and added automatic fallback to verified `fullBundle` if `coreUpdateBundle` fails verification.
-   **Added SemVer 2.0 Pre-release (**`-rc.N`**) Isolation, Commit-Phase UI Lock & First-Frame Rollback Error Persistence (**`install.mjs` **/** `core/daemon.mjs` **/** `core/runtime.js` **/** `core/theme.css`**)**: Upgraded version comparison to full SemVer 2.0 precedence (`6.1.1-rc.1 < 6.1.1-rc.2 < 6.1.1-rc.10 < 6.1.1`) with an amber `Pre-release` pill in Settings → Appearance; tightened Phase-B live window verification to exact `-v<ver>-en-(stable|insiders)-<hash>[-disabled]` boundaries; preserved `Updating in place…` during Phase-A `--once` commit; and added `--skip-service-restart` to rollback plus `updPreloadSig` bundle signature binding so failed-upgrade rollback errors render immediately on frame one.

## [v6.1.0] - 2026-11-28 — Meadow Inkstone (`meadow`) & Forest Night (`forest-night`) Botanical Skins + 7-Slot Switcher

-   **Added Two Independent Modern Flat Botanical Skins (**`meadow` **&** `forest-night`**) and Upgraded Appearance Bar to 7 Slots (**`core/theme.css` **/** `core/runtime.js` **/** `core/daemon.mjs` **/** `install.mjs`**)**:
    
    -   **🌱 Meadow Inkstone (**`meadow` **· Light)**: Imperceptible isotropic `256×256` lossless opaque WebP micro-limestone canvas (`#FAFBF9`) paired with an inkstone outer shell/sidebar (`#E9EDE9`), forest-green primary accents (`#386B4B` / `#80C776`), `1px` flat composer, and all-green live metrics hover cards (preserving critical red alerts at `>= 90%`).
    -   **🌲 Forest Night (**`forest-night` **· Dark)**: Warm pine-charcoal canvas (`#181B18`) with moss-slate cards (`#202420`), 100% opaque `backdrop-filter: none` menus, and decoupled `Follow System` cross-pairing (`'Default Dark'` host `localStorage` masking).
    -   **Platform-Calibrated Sans-Serif Prose**: Switches chat prose to `Google Sans Flex` (`wdth: 100`, `slnt: -10` italics) while preserving `Anthropic Mono` code blocks; enables subtle ink-bleed on macOS (`darwin`) while enforcing 100% zero ink-bleed (`text-shadow: none !important`) and crisp `600` bold weights on Windows (`win32`) DirectWrite.

## v6.0.6 (2026-11-28) — Two-Stage Transactional Hot-Upgrade Engine & Antigravity `2.36.0` Adaptation

-   **Added Dual-Mirror Read-Only Update Check & In-Place Transactional Hot-Upgrade (**`install.mjs` **/** `core/daemon.mjs` **/** `core/runtime.js` **/** `core/theme.css`**)**:
    
    -   Added lightweight `core-update-v6.0.6.zip` (~269 KB) & `latest.json` dual-mirror probing (`Cloudflare R2` \+ `GitHub Releases`, dual SHA-256 verification, symlink/NTFS Junction guards, once-per-24h background check with `modules.updateCheck: false` opt-out) and one-click **Update Now** in **Settings → Appearance**.
    -   Implemented 3-phase `upgrade.lock` (`download → commit → service_handoff`), multi-window live version advance verification, automatic rollback on failure without restarting the Antigravity client, and NTFS `EPERM/EBUSY` atomic rename retries.
-   **Full Antigravity** `2.36.0` **(**`CL=1031268331`**) UI & Performance Alignment (**`core/theme.css` **/** `core/runtime.js` **/** `core/daemon.mjs`**)**:
    
    -   Adapted maximized auxiliary-pane `.agy-floating-composer-pill` concentric radius (`22px` collapsed / `18px` expanded) and split-pane `resolveBoxCascadeId` UUID lookup; fixed Tailwind v4 `@layer utilities` `!bg-background/70` cascade inversion on boxed `[data-testid="agent-message-bubble"]` inline/block code via `@layer base` overrides (`--ag-bubble-*` escape hatches); fixed Settings search × Token Analytics tab navigation; ported virtualized Diff `.code-line` / `.view-lines` observer fast-skip and `[data-ag-plugin-ui]` / `[data-ag-sb-ui]` / `[data-ag-quota-ui]` `user/` add-on fast-skip.

## v6.0.5 (2026-11-26) — WSL2 Token Analytics Deadlock Fix & Native Preset State Machine Closure

-   **Resolved Windows + WSL2 400ms UNC Backoff Deadlocks Across Live Lineage & Token Analytics (**`core/daemon.mjs` **/** `core/runtime.js`**, PR #49)**:
    
    -   Decoupled cooperative multi-file slicing (`refreshLineageIndex` cursor slices + Token Analytics local deadlines `stat <= 4s`, `parse <= 6s` sorted by `conversation_summaries.db` recency) from single-call 9P stall circuit-breakers, eliminating cascading 45s `wslUncBackoffUntil` blackouts on WSL2 workspaces with `>160` conversation DBs.
    -   Added preemptible, livelock-free background micro-batch warmup (`runTokenAnalyticsBgWarmup` \+ `tokenAnalyticsFgAbortSeq`, `newlyCachedCount > 0` progress gate, zero-`statSync` cache skip, `bypassStagingLru` \+ active-WAL-only 6-slot staging isolation with per-entry 10m idle eviction, unified `dbCount` denominator, and automatic `4s` silent panel convergence while `warming…`).
-   **Fixed Dark-to-Original (**`A`**) Preset Switching & Follow System Closure (**`core/runtime.js`**, Issue #48)**:
    
    -   Clicking `A` (`Original Theme`) from dark mode while `Follow System` is off now triggers an internal native `light` click to exit `body.dark`, while keeping `Original Light · Original Dark` auto-switching intact when `Follow System` is enabled.
-   **Claude & GPT Quota Pool Alignment (**`core/daemon.mjs` **/** `core/runtime.js`**)**:
    
    -   Updated `thinkUnreported` detection to include `gpt-*` (`apiProvider` 31/32) alongside Claude models.

## v6.0.4 (2026-11-26) — Initial Global Lightweight Parallel Release

-   **Decoupled Pure-English Lightweight Architecture**:
    
    -   Physically stripped the ~68 KB CJK DOM `MutationObserver` translation engine, Swarm polling translation shields, and all CJK dictionaries (`core/runtime.js` reduced by ~98 KB).
    -   Removed the 170–791 MB Sarasa Gothic CJK font requirement: defaults to `< 1 MB` `Anthropic Serif` \+ `Anthropic Mono` auto-download (Cloudflare R2 → GitHub Release → Google Drive failover), plus a zero-download `--font-mode native` (`0 MB`) option.
    -   Native English UI across Appearance presets, `Follow System` toggle, live SQLite context capsule tooltips, and the `Token Usage Analytics` dashboard.
-   **Claude-Style Compact Context Menus & Safe External IDE Bridge (PR #46)**:
    
    -   Added theme-matched context menu cards across all 5 light and 3 dark surfaces for file pills, right-hand file lists, web links, code blocks, chat images (`Copy Image` / `Save Image`), and the composer (`Shift + Right-Click` native passthrough).
    -   Added cached, disk-verified external IDE detection (`VS Code`, `Cursor`, `Windsurf`, `Zed`, `IntelliJ`, `PyCharm`, `WebStorm`, `GoLand`, `CLion`, `RustRover`, `Sublime Text`) and hardened `execFile` local browser/IDE bridges.
-   **Antigravity** `2.35.1` **Compatibility**:
    
    -   Includes all `v6.0.3` upstream enhancements: `Follow System` light/dark preset pairing, Windows 11 `TitleBarOverlay` & `--custom-window-controls` high-contrast adaptation, `260ms` metrics pill hover intent, and Remote SSH capsule auto-hide.
