# MacOS REA Desktop — Architecture (v0.1 Draft)

## 1. Purpose & Scope
**MacOS REA Desktop** is a lightweight, general-purpose, open-source macOS graphical interface built around the official [morluto/rea](https://github.com/morluto/rea) engine (`rea-agents`).

- **Audience:** Any Mac user running any investigation (software, research, file formats, web/Electron bundles, native macOS apps, etc.).
- **Non-goal:** Not tied to any specific target app, language, or coding workflow.
- **License:** MIT (matching `morluto/rea` and `wyfirstname/rea-ui`).

## 2. Verified Baseline (Intel iMac)
Verified locally on December 30, 2026:
- **OS:** macOS `15.7.8` (Sequoia, `darwin/x64`)
- **Hardware Baseline:** 2019 21.5" iMac (3.6 GHz Quad-Core i3, 8 GB RAM)
- **Runtime:** Node.js `v24.24.0`, npm `11.16.0`
- **Engine:** `rea-agents@7.2.0` (pinned; requires Node `^22.23.4 || ^24.22.1 || >=26.12.1`)
- **Snapshots:** `docs/rea-7.2.0-llms.md` and `docs/rea-7.2.0-capabilities.txt`

### Out-of-the-Box Capabilities on macOS (No Ghidra/Hopper Required)
- `native-macos`: `inspect_macho`, `inspect_plist`, `inspect_signature`, `list_architectures`, `demangle_swift`, `inspect_native_dispatch_metadata`, `observe_native_calls`
- `rea-artifact-graph`: `inspect_artifact`, `extract_artifact`, `decode_interface_builder`, `inspect_keyed_archive`, `inspect_asset_catalog`, `trace_dylib_resolution` (with native read-only DMG mounting)
- `native-ui`: `observe_native_ui`, `capture_native_ui_scenario` (requires Screen Recording / Accessibility permissions)
- `rea-dotnet-static`: `inspect_managed_artifact`, `inspect_managed_members`, `inspect_managed_native_boundaries`
- `sqlite`: `inspect_sqlite_database` (enabled by Node 24.x `DatabaseSync.limits`)

### Optional External Backends
- `ghidra`: Requires **JDK 25+** and **Ghidra 12.x (`>=12.2`)** with `GHIDRA_INSTALL_DIR` set.
- `hopper`: Requires Hopper Disassembler installed at `/Applications/Hopper Disassembler.app/Contents/MacOS/hopper` (or `HOPPER_LAUNCHER_PATH`).
- `native-windows`: Unsupported on macOS (`unsupported_host`).

## 3. High-Level Architecture (CLI-First)
To keep idle memory low on 8 GB RAM Macs and avoid maintaining an unnecessary protocol layer on day one, v0.1 uses **REA's CLI directly** rather than MCP:

- **UI Layer:** Safari at `http://127.0.0.1:<port>` (v0.1 default); optional Tauri wrapper later (native macOS WebKit).
- **Local Node.js Bridge (`127.0.0.1` only):** Catalog loader (`--llms`, `capabilities`, `--schema`), subprocess runner (`detached: true` process group + `SIGKILL`), durable evidence archive (disk-backed, unmodified JSON), and provider-agnostic BYOK AI adapter.
- **Engine:** `rea-agents@7.2.0` CLI (built-in macOS/JS/.NET/SQLite; optional Ghidra/Hopper).
- **Cloud AI Provider:** Google AI Studio (first), swappable adapter later.

*MCP remains an optional secondary adapter for later if external agent integration is needed.*

## 4. Core Design Rules
1. **Schema-Driven Command Catalog:**
   - Generate the command list from `rea --llms`, provider status from `rea capabilities`, and forms from `rea <command> --schema --format json`.
   - Never hardcode a fixed subset of commands.
   - Normalize `anyOf` unions (e.g., `integer | string` timeouts such as `nativeCommandTimeoutMs`) into clean single UI inputs.
   - Surface CLI `description` strings as field tooltips and respect documented limits (e.g., default 60s native command timeout).

2. **Safe Process-Group Management (macOS):**
   - Spawn each REA command in its own process group (`detached: true`).
   - Implement an explicit **Stop / Kill** action that terminates the entire process group (`process.kill(-pid, 'SIGKILL')`) so descendant tools (such as Java/Ghidra) cannot linger after cancellation.

3. **Durable Evidence Store (Separate from AI Notes):**
   Every run writes an immutable local folder under `evidence/` (gitignored):
   - `request.json` — user request, timestamp, target path, exit status
   - `command.json` — exact pinned `rea-agents` version, command, and arguments
   - `raw-output.json` — unmodified full output from REA (preserving evidence IDs and hashes)
   - `ai-notes.md` — optional, separate AI interpretation (never overwrites or alters `raw-output.json`)

4. **Streaming & Input Validation:**
   - Use `fetch()` with `ReadableStream` for `POST` streaming responses (or `POST` job creation + `GET` `EventSource`).
   - Bind strictly to `127.0.0.1` and validate user-supplied target paths before execution.

5. **Provider-Agnostic BYOK AI:**
   - Store API keys strictly in local `.env` or macOS Keychain (never committed).
   - Offload LLM inference to cloud APIs (Google AI Studio first) so 8 GB RAM stays free for Node.js, REA, and optional decompilers.
   - Keep the app usable in **manual/non-AI mode** as well.

## 5. Planned Milestones
1. **v0.1 (Proof of Life):** Local Node.js bridge + plain Safari UI + pinned `rea-agents@7.2.0` catalog generation + one working read-only command (`inspect-plist`) saving full evidence to disk + working Kill Process Group button.
2. **v0.2 (General Investigation UI):** Schema-driven form renderer for all available macOS commands, evidence browser, and project folders.
3. **v0.3 (Cloud BYOK Assistant):** Optional AI Studio adapter reading saved evidence files to summarize findings into `ai-notes.md`.
4. **v0.4 (Packaging):** Evaluate Tauri wrapper once the Safari workflow is proven.
