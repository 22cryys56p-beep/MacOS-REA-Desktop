# MacOS REA Desktop — Architecture (v0.1 Draft)

## 1. Purpose & Scope
**MacOS REA Desktop** is a lightweight, general-purpose, open-source macOS graphical interface built around the official [morluto/rea](https://github.com/morluto/rea) engine (`rea-agents`).

- **Audience:** Any Mac user running any investigation (software, research, file formats, web/Electron bundles, native macOS apps, etc.).
- **Non-goal:** Not tied to any specific target app, language, or coding workflow.
- **License:** MIT (verify upstream license parity independently if citing `morluto/rea` or `wyfirstname/rea-ui`).

## 2. Verified Baseline (Intel iMac)
Verified locally on December 30, 2026:
- **OS:** macOS `15.7.8` (Sequoia, `darwin/x64`)
- **Hardware Baseline:** 2019 21.5" iMac (3.6 GHz Quad-Core i3, 8 GB RAM)
- **Runtime:** Node.js `v24.24.0`, npm `11.16.0`
- **Engine:** `rea-agents@7.2.0` (pinned; requires Node `^22.23.4 || ^24.22.1 || >=26.12.1`)
- **Snapshots:** `docs/rea-7.2.0-llms.md` and `docs/rea-7.2.0-capabilities.txt`

### Out-of-the-Box Capabilities on macOS (Catalog-Available, No Ghidra/Hopper Required)
- `native-macos`: `inspect_macho`, `inspect_plist` *(Stage 0 quarantined)*, `inspect_signature`, `list_architectures`, `demangle_swift`, `inspect_native_dispatch_metadata` *(Stage 0 verified)*, `observe_native_calls`
- `rea-artifact-graph`: `inspect_artifact`, `extract_artifact`, `decode_interface_builder`, `inspect_keyed_archive`, `inspect_asset_catalog`, `trace_dylib_resolution` *(Stage 0 verified)* (with native read-only DMG mounting)
- `native-ui`: `observe_native_ui`, `capture_native_ui_scenario` (requires Screen Recording / Accessibility permissions)
- `rea-dotnet-static`: `inspect_managed_artifact`, `inspect_managed_members`, `inspect_managed_native_boundaries`
- `sqlite`: `inspect_sqlite_database` *(Stage 0 quarantined)* (enabled by Node 24.x `DatabaseSync.limits`)

*Catalog availability does not guarantee runtime reliability on this host. See Section 5 for the Stage 0 validation baseline.*

### Optional External Backends
- `ghidra`: Requires **JDK 25+** and **Ghidra 12.x (`>=12.2`)** with `GHIDRA_INSTALL_DIR` set.
- `hopper`: Requires Hopper Disassembler installed at `/Applications/Hopper Disassembler.app/Contents/MacOS/hopper` (or `HOPPER_LAUNCHER_PATH`).
- `native-windows`: Unsupported on macOS (`unsupported_host`).

## 3. High-Level Architecture (CLI-First)
To keep idle memory low on 8 GB RAM Macs and avoid maintaining an unnecessary protocol layer on day one, v0.1 uses **REA's CLI directly** rather than MCP:

- **UI Layer:** Safari at `http://127.0.0.1:<port>` (v0.1 default); optional Tauri wrapper later (native macOS WebKit).
- **Local Node.js Bridge (`127.0.0.1` only):** Catalog loader (`--llms`, `capabilities`, `--schema`), subprocess runner (`detached: true` process group with `SIGTERM` -> grace -> `SIGKILL`), and durable evidence archive (disk-backed outside the Git repo, raw `stdout.raw`/`stderr.raw` + `manifest.json`).
- **Engine:** `rea-agents@7.2.0` CLI (built-in macOS/JS/.NET/SQLite; optional Ghidra/Hopper).
- **Planned Cloud AI Adapter (v0.3, outside v0.1 boundary):** Provider-agnostic BYOK adapter (Google AI Studio first) reading saved evidence files into separate `ai-notes.md`. Not a required v0.1 bridge responsibility; the manual/non-AI application is the first working product.

*MCP remains an optional secondary adapter for later if external agent integration is needed.*

## 4. Core Design Rules
1. **Schema-Driven Catalog vs. Verified Execution:**
   - Generate the command list from `rea --llms`, provider status from `rea capabilities`, and command schemas from `rea <command> --schema` (preserve the original schema representation as emitted; do not assume `--schema --format json` produces valid JSON until verified).
   - Separate **schema interpretation** (parsing the original schema and identifying supported constructs) from **UI form rendering** (presenting supported arguments to the user).
   - Support only the schema constructs required by validated v0.1 operations; expand schema support incrementally as additional operations are validated.
   - Report unsupported schema constructs explicitly—never silently discard or reinterpret them.
   - Distinguish **available catalog commands** from **Stage 0 verified operations**. Do not hardcode a permanent command subset for discovery, but keep v0.1 execution restricted to validated operations and exclude quarantined operations until their successful execution is demonstrated under the intended operating conditions.
   - Surface CLI `description` strings as field tooltips and respect documented limits (e.g., default 60s native command timeout).

2. **Safe Process-Group Management (macOS):**
   - Spawn each REA command directly via an explicit argument array (`argv`, never shell interpolation) in its own detached process group (`detached: true`).
   - On cancellation or external timeout, terminate the entire process group using **`SIGTERM` first**, wait for a short grace period, then escalate to **`SIGKILL`** (`process.kill(-pid, ...)`).
   - Handle already-exited processes and cleanup races safely so descendant tools (such as Java/Ghidra) cannot linger and double-kills do not fail run finalization.

3. **Durable Evidence Store (Outside Git by Default, Separate from AI Notes):**
   Every run writes a uniquely identified, application-enforced append-only local folder in a user-configured evidence directory **outside the Git repository by default**:
   - `stdout.raw` — verbatim bytes written by REA to standard output (do not assume every command emits JSON unconditionally).
   - `stderr.raw` — verbatim bytes written by REA to standard error (keeps `--timings` trailers separate from payloads and app logs).
   - `manifest.json` — run metadata recording pinned `rea-agents` version, exact `argv` array (separate from any human-readable display string), target path, timestamps, exit code, independent wall-clock duration, execution outcome, cleanup status, byte counts, and optional REA-reported `command_ms` when present.
   - `ai-notes.md` — optional, separate AI interpretation (never overwrites or alters `stdout.raw`, `stderr.raw`, or `manifest.json`).

   **Execution outcome values:**
   - `completed` — REA exited normally (this does not by itself mean the analysis produced a positive or successful finding).
   - `rea_reported_timeout` — REA returned its own timeout error.
   - `cancelled` — the user requested cancellation.
   - `external_timeout` — the application watchdog expired.
   - `spawn_failed` — the process could not be started.
   - `failed` — another execution failure.

   *Application-generated bridge events and logs must be kept separate from raw REA streams. Wall-clock duration and REA-reported `command_ms` are recorded independently; neither is used to calculate or explain the other.*

4. **Streaming & Localhost Security Requirements:**
   - Generate the per-instance session token in the local bridge and deliver it only to the trusted application page through a controlled same-origin bootstrap mechanism.
   - Prefer `fetch()` with `ReadableStream` for streaming responses so the per-instance session token can be sent via an authorization header. If `POST` job creation + `GET` `EventSource` is used instead, authenticate the stream with a properly scoped session cookie (`HttpOnly`, `SameSite`, restricted `Path`)—never pass session tokens in URLs.
   - Bind strictly to `127.0.0.1` (never `0.0.0.0`).
   - Validate incoming `Host` and `Origin` headers.
   - Require the per-instance session token for state-changing or execution endpoints.
   - Do not enable permissive CORS.
   - Restrict allowed HTTP methods and accepted `Content-Type` values.
   - Enforce request-body size limits.
   - Never accept arbitrary shell command strings from the client.
   - Validate filesystem paths and prevent unintended access outside the selected project/evidence scope.

5. **Provider-Agnostic BYOK AI (Planned for v0.3):**
   - Store API keys strictly in local `.env` or macOS Keychain (never committed).
   - Offload LLM inference to cloud APIs (Google AI Studio first) so 8 GB RAM stays free for Node.js, REA, and optional decompilers.
   - Keep the app usable in **manual/non-AI mode**.

## 5. Stage 0 Validation Baseline (`rea-agents@7.2.0`)
Empirical CLI validation on the target Intel iMac established an **initial Stage 0 validation allowlist/quarantine record** (not a permanent REA command allowlist). Additional operations may be promoted only after successful validation under intended operating conditions.

| Operation | Provider / Reported Tool | Stage 0 Status | Archive / Probe Capture | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `trace-dylib-resolution` | `rea-artifact-graph` | **Verified** | `/Users/kpcarlson/Library/Application Support/MacOS-REA-Desktop/stage0-evidence/2027-01-01-rea-7.2.0/op-trace-dylib{,-run2,-run3}/` | 3/3 runs exited `0` with `7,858 B` byte-identical `stdout.raw` for the tested target and configuration (wall: `9,979` / `46,398` / `23,653 ms`; REA-reported `command_ms`: `9,108` / `13,648` / `8,350`). Establishes repeatability for that target/config, not universal determinism across all targets. |
| `inspect-native-dispatch-metadata` | `native-macos` | **Verified** | `/Users/kpcarlson/Library/Application Support/MacOS-REA-Desktop/stage0-evidence/2027-01-01-rea-7.2.0/op-dispatch-metadata-ls/` | Exited `0` on `/bin/ls` (`3,974 B` JSON evidence envelope, `15,053 ms` wall, `5,123 ms` REA-reported `command_ms`). An earlier `UniformTypeIdentifiers` `exit=1` (`/tmp/rea-probe/op-dispatch-metadata/`) was a missing-path fixture selection error (`target_unavailable`), not an operation failure. |
| `inspect-plist` | Native file processing (`file` reported in diagnostics) | **Quarantined** | `/Users/kpcarlson/Library/Application Support/MacOS-REA-Desktop/stage0-evidence/2027-01-01-rea-7.2.0/classify-plist/` | Exited `1` (`provider_timeout`, `native_command_timeout_ms: 60000`, `process-preparation` / `file`, `cleanup: "complete"`, `103,041 ms` wall, `72,225 ms` REA-reported `command_ms`). Unresolved `rea-agents@7.2.0` execution issue on this host. |
| `inspect-sqlite-database` | SQLite worker | **Quarantined** | `/Users/kpcarlson/Library/Application Support/MacOS-REA-Desktop/stage0-evidence/2027-01-01-rea-7.2.0/classify-sqlite/` | Exited `1` (`provider_timeout`, `worker_timeout_ms: 30000`, no `diagnostics` block, `50,220 ms` wall, `30,089 ms` REA-reported `command_ms`). Unresolved `rea-agents@7.2.0` execution issue on this host. |

*Note on evidence durability & timing:* Ephemeral captures originated under `/tmp/rea-probe/` and were archived to `/Users/kpcarlson/Library/Application Support/MacOS-REA-Desktop/stage0-evidence/2027-01-01-rea-7.2.0` outside the Git repository. `command_ms` is recorded strictly as REA-reported timing; its exact measurement boundaries relative to wall time remain unverified.

### Quarantine Policy
- Quarantined operations remain excluded from default v0.1 GUI actions until their successful execution is demonstrated under the intended operating conditions.
- Timeout flags are not raised during baseline validation merely to mask hangs.

## 6. Planned Milestones
1. **v0.1 (Proof of Life):** Local Node.js bridge + plain Safari UI + pinned `rea-agents@7.2.0` catalog generation + one working Stage 0 verified inspection command (`trace-dylib-resolution` or `inspect-native-dispatch-metadata`) saving `stdout.raw`, `stderr.raw`, and `manifest.json` outside the Git repo + working Process-Group Cancel/Kill (`SIGTERM` -> grace -> `SIGKILL`).
2. **v0.2 (General Investigation UI):** Schema-driven form renderer for additional validated macOS commands, evidence browser, and project folders.
3. **v0.3 (Cloud BYOK Assistant):** Optional AI Studio adapter reading saved evidence files to summarize findings into `ai-notes.md`.
4. **v0.4 (Packaging):** Evaluate Tauri wrapper once the Safari workflow is proven.