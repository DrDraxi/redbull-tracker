# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [v5.0.1] - 2026-12-02

### Fixed
- The widget finds its monitor again after Windows renames the display (after sleep, or when the monitor is turned off and on), instead of staying on the main taskbar. The monitor is now remembered by its hardware id
- Reordering on the main taskbar while the widget's monitor is off no longer forgets that monitor

## [v5.0.0] - 2026-12-01

### Changed
- Renamed to **RedBullWidget** (was RedBullTracker), together with the repo (`DrDraxi/redbull-widget`) and the exe (`RedBullWidget-<version>-win-x64.exe`)
- Settings and stock now live in `%LOCALAPPDATA%\RedBullWidget`. On first start they're copied from `%LOCALAPPDATA%\RedBullTracker`, which is left as a backup
- The old "RedBullTracker" startup entry is removed; the widget registers itself as "RedBullWidget"

## [v4.3.1] - 2026-12-01

### Changed

- Picking the widget up and putting it down is animated: the widget morphs into the bubble and back
- Releasing the bubble anywhere above a monitor drops it onto that monitor's taskbar, next to where you let go. Esc still puts it back

## [v4.3.0] - 2026-12-01

### Added

- Move the widget to another monitor: drag it up off the taskbar and it becomes a bubble with a Red Bull can; drop it on any taskbar. Releasing it elsewhere or pressing Esc puts it back. The monitor is remembered

## [v4.2.1] - 2026-11-26

### Changed

- The empty-stock placeholder is the dark can silhouette again (instead of a crushed grey can)

## [v4.2.0] - 2026-11-26

### Added

- 3D cans: a tiny CPU ray caster renders each can as a lit, rounded aluminium can with the label wrapped around it, a lid, rim and pull tab
- Hover pops the can out above the taskbar, tips the lid towards you and sways it gently
- New cans fall in from above, spinning, and land with a squash-and-bounce
- Drinking a can pops the tab, tips it back, crushes it into folds and fades it out
- `--preview <file.bmp>` renders a contact sheet of poses for tuning the look
- Renderer and animation tests

### Changed

- Rendering only happens while something moves; idle CPU stays at zero and hovering costs well under 1% of a core

## [v4.1.0] - 2026-11-26

### Added

- Offline mode tracks each can type separately (`counts.json`); the old `count.txt` is imported automatically
- Configurable right-click / Shift+right-click cans: `rightClickCan` (default Red Bull) and `shiftRightClickCan` (default Sugarfree)
- Menu items to add each configured can type

### Changed

- The menu moved to Ctrl+right-click (Shift+right-click now adds a can)

## [v4.0.0] - 2026-11-26

### Changed (widget)

- Complete rewrite on the new TaskbarWidget library: native AOT exe built on .NET 10 (~2 MB instead of ~14 MB, roughly a third of the memory, zero idle CPU)
- Modern Windows 11 look: Direct2D rendering, cans drawn at the correct aspect ratio with high-quality scaling, cans lift on hover and dip when clicked, hover pill and fade-in tooltips
- Drinking a can in API mode is optimistic (disappears instantly) and reconciles with the server
- More than 12 cans collapse into a "+N" counter

### Added (widget)

- Right-click menu (Shift+right-click in offline mode): Add/Drink, Refresh, Open dashboard, Edit settings, Start with Windows, Exit
- Refreshes after waking from sleep; stale data is shown dimmed

### Fixed (widget)

- Widget could jump to the top of the screen (explorer restart, display/DPI change, auto-hide taskbar)
- Widgets could swap places or leave gaps "randomly" when several widgets were running
- An `apiUrl` without `apiToken` crashed the app on startup; the problem is now shown in the tooltip
- Widget hid itself when clicking the desktop

### Added

- API vision recognition can now run through an **OpenAI Codex subscription**
  instead of a metered vision API. The new `codex` provider (the default) shells
  out to the `codex exec` CLI, which reuses the auth from `codex login` — so
  recognition is billed against your Codex/ChatGPT plan, not an API key. The
  provider is selectable via `VISION_PROVIDER` (`codex` | `openai` | `anthropic`);
  the `openai` provider targets any OpenAI-compatible endpoint (a real key, or a
  local subscription proxy such as EvanZhouDev/openai-oauth via `OPENAI_BASE_URL`).
- New **`POST /api/v1/photos`** endpoint recognizes Red Bull cans in ordinary
  photos (e.g. cans on a desk), not just receipts, and records them as a batch
  with source `photo`.
- `AGENTS.md` so OpenAI Codex (and other agents that read `AGENTS.md`) get the
  same project guidance as Claude Code's `CLAUDE.md`.
- The web dashboard is now an installable Progressive Web App (PWA). A web
  manifest, app icons (including a maskable icon and Apple touch icon), and a
  service worker let you install Red Bull Tracker to your home screen or
  desktop and launch it in a standalone window. The service worker caches the
  app shell for basic offline loading.

## [v3.0.1] - 2026-05-28

### Fixed

- Offline widget could only ever hold one can: right-click-to-add was
  registered on the parent panel only, but per-can panels are the deepest
  hit target (no event bubbling), so the add was shadowed once any can
  existed. Right-click-to-add is now wired on each can in offline mode.
- Receipt upload returned a 500 for large photos: images over Anthropic's
  5 MB limit are now downscaled (max 2000 px, JPEG) before being sent to
  Claude, with the original still stored unchanged.

## [v3.0.0] - 2026-05-19

Big release. RedBull Tracker now has an optional cloud backend so the widget
can sync across machines, log purchases from receipt photos, and even
surface real-time grocery prices when stock hits zero.

### Added

#### Cloud API (`apps/api/`)
- Flask + SQLite backend with per-type stock, manual adjust, and activity log
  with one-tap reversal
- Receipt scanning: upload a photo, Claude vision (Haiku 4.5 primary, Sonnet
  4.6 fallback on low confidence) extracts Red Bull line items and updates
  stock automatically
- Camera capture or file upload from the dashboard
- Bearer-token + signed-cookie auth (shared secret, internet-safe)
- Tesco / any-grocery-store price lookup via Claude's `web_fetch` server
  tool — users can add product URLs from any store, dashboard shows
  normal + loyalty-card price when stock is empty
- Dockerfile + `railway.toml` for one-command deploys to Railway

#### Web dashboard
- Red Bull-styled dark UI (Anton display + Inter body, electric yellow
  accents)
- Camera capture button using `<input type="file" capture="environment">`
  for mobile, falls through to file picker on desktop
- Type dropdown on manual adjust with Tesco CZ Red Bull SKUs (default,
  sugarfree, zero, plus seasonal editions and a custom "other" slot)
- Activity log with receipt thumbnails inline

#### Widget API mode
- New `apiUrl` + `apiToken` fields in `config.json` (env vars
  `REDBULL_API_URL` / `REDBULL_API_TOKEN` override during dev)
- Polls the API every 5s and renders mixed-type cans in the right order
- Per-can left-click drinks one of that specific type via the API
- Right-click adding stays offline-mode-only
- Stale-state dimming when the API is unreachable

### Changed
- Repo is now a monorepo: widget at `apps/widget/`, API at `apps/api/`
- `IRedBullService.RemoveCanAsync()` takes an optional type parameter
- CI split into `ci-widget.yml` (path-filtered to widget changes) and
  new `ci-api.yml`

### Removed
- Custom `getUserMedia` camera modal (native `capture` attribute is simpler
  and the user's OS camera UI is what they expect)

## [v2.0.5] - 2026-02-17

### Fixed
- Hover overlay now activates over the entire widget area, not just the can images

## [v2.0.4] - 2026-02-16

### Fixed
- Widget now auto-positions correctly when running as the only widget
- Periodic position drift detection keeps widget aligned with tray area
- Widget repositions on display resolution and system settings changes
- Rapid left-clicks no longer ignored on every other click

## [v2.0.3] - 2026-02-13

### Fixed
- Standalone single-file exe now works (images embedded as resources instead of loose files)

## [v2.0.2] - 2026-02-13

### Fixed
- Widgets no longer display over fullscreen applications

## [v2.0.1] - 2026-02-12

### Changed
- Smooth lerp animation when dragging widgets to reorder
- Smooth animation when widget resizes (neighboring widgets slide instead of snapping)
- Enabled IL trimming — exe size reduced from 89 MB to ~13 MB
- Removed unused `System.Drawing.Common` dependency
- Switched to source-generated JSON serialization (trim-safe)

### Fixed
- Right-click no longer ignored on every other rapid click
- Widget no longer jumps to wrong position when adding cans

## [v2.0.0] - 2026-02-12

### Changed
- Replaced WinUI 3 / Windows App SDK with pure Win32 GDI rendering (~10 MB exe vs ~153 MB)
- Widget rendering now uses `TaskbarWidget.Widget` API with immediate-mode GDI
- No runtime prerequisites needed (removed WinUI 3 framework dependency)

### Added
- Drag-to-reorder support — reorder widgets by dragging
- Cross-widget atomic repositioning when widget resizes

### Removed
- All XAML files (`App.xaml`, `MainWindow.xaml`, `RedBullWidgetContent.xaml`)
- `Microsoft.WindowsAppSDK` and `Microsoft.Windows.SDK.BuildTools` NuGet dependencies
- `OnlineRedBullService` (unused placeholder)

## [v1.2.2] - 2026-02-11

### Fixed
- Startup registry path now updates when app is moved to a new location

## [v1.2.1] - 2026-02-05

### Changed
- Reduced hoverable area height with 4px margin for better taskbar fit

## [v1.2.0] - 2026-02-03

### Changed
- Adjusted vertical padding for better taskbar fit

## [v1.1.0] - 2026-02-03

### Changed
- Improved hover effect to look more native (added padding, reduced opacity)

## [v1.0.0] - 2026-02-03

### Added
- Initial release
- Windows taskbar widget showing Red Bull consumption
- Visual can display (cans shown side by side)
- Support for default and sugar-free can types
- Left-click to remove cans, right-click to add
- Offline mode with local persistence
- Configuration file for can type, API URL, and startup settings
- Start with Windows enabled by default
- Hover effect and tooltip showing count
