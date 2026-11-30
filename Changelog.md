# Changelog

All notable changes to the "Minimal Intelligent Kuota Extension" (MIKE-Quota) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.1] - 2026-11-30

### Added
* **Antigravity Daemon Hub & State Discovery:** Added direct discovery support for `~/.gemini/antigravity/daemon/hub_*.json` (`ls_*.json`) files and active model extraction from `antigravity_state.pbtxt`, with fallback to process-list discovery.
* **Resilient Reset Time Parsing:** Improved reset timestamp parsing and formatting across status bar tooltips and quota detail views.

## [2.4.0] - 2026-11-02

### Changed
* **Antigravity Hub & Multi-Port Discovery:** Updated local Language Server discovery to prioritize `--hub` processes, parse `--hub_port` / `--csrf_token` flags across space- and `=`-delimited formats, and automatically probe all listening loopback ports (`127.0.0.1`) over HTTPS/HTTP.
* **Lightweight Local Queries:** Removed redundant candidate endpoint probing and `GetUserStatus` calls during refresh cycles to keep local quota checks fast and 100% passive.

## [2.3.0] - 2026-10-13

### Added
* **Dual-Registry Support:** Official simultaneous release across both the **Microsoft Visual Studio Code Marketplace** and the **Open VSX Registry**.
* **Unified Packaging & Publishing Pipeline:** Standardized `.vsix` packaging manifest with embedded repository, support, and documentation links and dual-registry shields.

## [2.2.0] - 2026-08-08

### Changed
* **Daily and Weekly Quotas:** Replaced legacy Pro/Flash (High/Low) categorization with Google's updated Daily and Weekly model quota system.
* **Smart Time Countdown:** Extended `formatTimeRemaining` to format reset durations >= 24 hours in human-readable `Xd Yh` format (e.g. `5d 14h`), while keeping `H:MM` for short-term daily resets.
* **Updated Visualization Plot:** Updated the usage history webview legend and dataset styling to plot Daily, Weekly, and External quotas seamlessly.
* **Backward Compatible History:** Automatically maps historical data points to the new Daily and Weekly chart series.

## [2.1.0] - 2026-05-19

### Added
* **Dynamic Active-Model Selection:** The status bar items now automatically track the quota of whichever model is currently active/selected in the editor settings.
* **All Available Quotas View:** The `showDetails` view now displays a complete list of all 7 available models, their exact quota percentages, reset times, and visually flags the currently active model with a `● [Active]` marker.
* **Support for Gemini 3.5 Flash:** Added complete pattern matching for both Gemini 3.5 Flash (High) and Gemini 3.5 Flash (Medium) models.
* **Support for Gemini 3.1 Pro Tiers:** Properly differentiates between Gemini 3.1 Pro (High) and Gemini 3.1 Pro (Low) tiers.
* **Auto-Fallback to Critical Quotas:** If your active model is in another category, each status bar item automatically tracks the model in its category with the lowest remaining quota, ensuring you are always warned of potential exhaustion.
* **Pre-configured Debug Launchers:** Added `.vscode/launch.json` and `.vscode/tasks.json` to make running and debugging the extension instant with `F5`.

## [2.0.0] - 2026-03-24

### Critical Fix: Antigravity 1.20.6 Quota Siphon
This release addresses a critical issue where the extension inadvertently triggered "active usage" billing cycles in the background on Antigravity Version 1.20.6, leading to rapid quota depletion and account lockouts (the 80-hour/126-hour bug) for Gemini 3.1 Pro tier users. 

### Changed
* **Switched to Event-Driven Fetching:** Removed the hardcoded 60-second `setInterval` polling loop. The extension now relies strictly on localized IDE events (`onDidSaveTextDocument`, `onDidChangeWindowState`) to trigger UI updates.
* **Implemented Strict Throttling:** Added a hard 10-minute `FETCH_COOLDOWN` constraint to ensure background events do not spam the Language Server.
* **Endpoint Optimization:** Transitioned the primary data source exclusively to `/exa.language_server_pb.LanguageServerService/GetCascadeModelConfigData`. This endpoint strictly reads the localized Language Server cache. 

### Removed
* **Removed Cloud Heartbeat Fallback:** Eliminated the `/exa.language_server_pb.LanguageServerService/GetUserStatus` API call. In the Antigravity 1.20.6 architecture, this endpoint forced a round-trip cloud handshake that registered as billable usage. Removing this guarantees the extension operates as a 100% passive local observer.
