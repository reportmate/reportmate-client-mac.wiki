# Architecture

How the package is put together and what happens during a collection run.

## Targets

`Package.swift` declares four executables and two libraries.

| Target | Product | Role |
|---|---|---|
| `ReportMate` | `managedreportsrunner` | CLI collector. Owns configuration, all module processors, osquery integration and the API client |
| `Watcher` | `reportmate-appusage` | Persistent daemon recording application launches, focus and active time to SQLite |
| `App` | `ReportMateApp` | SwiftUI settings and run GUI |
| `Helper` | `ReportMateHelper` | Privileged XPC helper the GUI talks to |
| `ReportMateXPC` | library | Shared XPC protocol and constants |
| `ReportMateLogging` | library | Rolling file log handler and the launchd-capture trimmer |

Dependencies: swift-argument-parser, swift-log, async-http-client, SQLite.swift
and Yams.

## Source layout

```
Sources/
  ReportMateClient.swift          CLI entry point, run orchestration, event detection
  Core/
    ReportMateCore.swift          Coordinator
    AppVersion.swift              Generated at build time
    Configuration/                ConfigurationManager, ReportMateConfiguration
    Services/                     APIClient, CacheService, BashService, ProcessRunner
    Utils/                        SystemUtils, ConsoleFormatter, GzipEncoder
  DataCollection/
    DataCollectionService.swift   Module coordination
    OSQueryService.swift          osquery + macadmins extension
    Modules/                      One processor per module
    Services/                     ApplicationUsageService, ManagedLogSurvey, MunkiSessionReportReader
  Models/                         DeviceModels and per-module models
  App/  Helper/  Watcher/         GUI, XPC helper, usage watcher
  ReportMateLogging/              FileLogHandler, RollingLogFile, LaunchdLogTrimmer
  Resources/                      macadmins extension, PPPC profile
```

## A collection run

1. Refuse to start unless `getuid() == 0`.
2. Trim oversized `launchd-*.log` capture files, open the rolling log, and
   bootstrap swift-log with a file handler plus a console handler whose level
   comes from `-v`.
3. Build the configuration by merging defaults, plists, managed preferences,
   environment and CLI overrides.
4. Decide the module list: `--run-module`, else `--run-modules`, else
   `EnabledModules`.
5. For each module in order, construct its processor and call `collectData()`,
   collecting the result under the module's name. A module that throws is logged
   and skipped; the run continues.
6. Read serial, OS version, model and architecture for the payload metadata. The
   device id is `DeviceId` when set, otherwise a stable UUID derived by SHA-256
   from the serial.
7. Derive events (below) and assemble a `UnifiedDevicePayload`.
8. Write the payload and the per-module files to a new timestamped cache
   directory.
9. Unless `--collect-only`, POST it. On success, confirm the app-usage sessions
   so the watcher can retire them.

## Payload

The body sent to `POST {ApiUrl}/api/v1/events` is a `UnifiedDevicePayload`:
`metadata`, `events`, and one optional key per module (`inventory`, `system`,
`hardware`, `management`, `installs`, `profiles`, `security`, `network`,
`displays`, `printers`, `applications`, `peripherals`, `identity`).

```json
{
  "metadata": {
    "deviceId": "5B7C2E90-3A44-4F18-9C6D-2E8B0A17D355",
    "serialNumber": "MB-0001",
    "collectedAt": "2026-01-15T09:31:10Z",
    "clientVersion": "2026.01.15.0930",
    "platform": "macOS",
    "collectionType": "Full",
    "enabledModules": ["inventory", "system"]
  },
  "events": [
    {
      "moduleId": "collection",
      "eventType": "info",
      "message": "Inventory, System data reported",
      "timestamp": "2026-01-15T09:31:10Z",
      "details": { "collectionType": "Full", "moduleCount": "2", "modules": "inventory, system" }
    }
  ],
  "inventory": { "…": "…" },
  "system": { "…": "…" }
}
```

`APIClient.testConnectivity()` targets `GET {ApiUrl}/api/v1/health`. It is not
wired to any CLI flag.

### Request headers

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Content-Encoding` | `gzip`, when compression is on and succeeded |
| `X-API-Key` | `ApiKey`, when configured |
| `X-Client-Passphrase` | `Passphrase`, when configured |
| `X-Device-Serial`, `X-Device-Uuid`, `X-Device-Name`, `X-Platform`, `X-Client-Version` | Copied from the payload |
| `Idempotency-Key` | SHA-256 of `serial\|collectedAt` |

The identity headers duplicate what is already in the body because the server can
only read the body when it arrives intact and parses. A truncated or aborted
upload is otherwise rejected with no idea which machine sent it. Header values
are stripped of non-printable characters and capped at 255 bytes, and an unusable
value is skipped rather than allowed to cost the device its check-in.

The idempotency key is derived from *what* the payload is, not when it was sent,
so every send of one collection carries the same key. The server accumulates
usage deltas on conflict, so a payload that reaches it twice — an ordinary retry
after a timeout, or a `--transmit-only` re-send of a payload that already landed
— would otherwise book its usage twice.

## Events

Three kinds of event are generated alongside the module data.

- **OS update.** The system module's `operatingSystem.version` is compared with
  `/Library/Managed Reports/cache/previous_os_version.json`, which is rewritten
  every run. A change emits an `os_update` event.
- **Reboot.** The kernel's own boot time, published at `systemDetails.bootTime`
  from `sysctl kern.boottime`, is compared with
  `previous_boot_time.json` with a 300-second tolerance. The tolerance exists
  because the kernel recalculates boot time whenever the clock is corrected, so
  an NTP sync shifts it by seconds; a real reboot moves it by at least the
  previous uptime. Deriving boot time as `now - uptime` instead is what made
  whole labs appear to reboot together — uptime is sampled early in the run and
  `now` at the end, so the derived instant slid forward by the length of each
  run.
- **Installs.** Munki errors and warnings become per-item events, and a summary
  event names the non-installs modules that reported.

## Caching

`CacheService` writes to `/Library/Managed Reports/cache`. Each run creates a
`YYYY-MM-DD-HHmmss` directory holding `event.json` plus one file per module, and
the 24 most recent directories are kept — without the prune the cache grows
without bound. `--transmit-only` re-sends the newest `event.json`.

`last_collection.timestamp`, `previous_os_version.json` and
`previous_boot_time.json` live in the base directory, outside the timestamped
folders, so they survive pruning.

## osquery

`OSQueryService` shells out to `osqueryi`. It knows which tables belong to the
macadmins extension — `network_quality`, `wifi_network`, `mdm`, `macos_profiles`,
`filevault_users`, `pending_apple_updates`, `munki_info`, `munki_installs`,
`sofa_security_release_info`, `sofa_unpatched_cves`, `authdb`,
`alt_system_info`, `macadmins_unified_log`, `macos_rsr`, `crowdstrike_falcon`,
`puppet_info`, `puppet_logs`, `puppet_state`, `puppet_facts`,
`google_chrome_profiles`, `file_lines` — and only pays the extension's startup
cost for a query that references one.

The extension binary is resolved in this order:

1. `OsqueryExtensionPath`, if the file exists.
2. `/usr/local/reportmate/macadmins_extension.ext`, where the pkg installs it
   with the root ownership osquery requires.
3. `extensions/macadmins_extension.ext` inside the SPM resource bundle.
4. A path relative to the executable, for development builds.
5. `Sources/Resources/extensions/macadmins_extension.ext` relative to the
   working directory.

Every query races against a timer. On expiry the child gets SIGTERM, then
SIGKILL after two seconds, and `OSQueryError.timeout` is thrown so one
misbehaving table cannot block the rest of a module.

`BaseModuleProcessor.executeWithFallback(osquery:bash:)` tries osquery first and
falls back to the shell command if osquery is unavailable, throws, or returns no
rows. A single osquery row is returned as a dictionary; multiple rows are
wrapped as `{"items": [...]}`. Shell output is parsed as JSON where possible and
otherwise returned as `{"output": "…"}`.

## GUI and privileged helper

`ReportMateApp` is a SwiftUI app that reads the system plist directly (rather
than through `cfprefsd`, so it sees the same values the daemons do) and writes
changes through `ReportMateHelper` over XPC on the Mach service
`com.github.reportmate.helper`. The helper runs as root, executes the CLI with
streamed output, and writes system-level preferences.

The helper accepts a connection only after code-signature validation: it requires
the connecting process to share its Team ID, or — on an ad-hoc development build
with no Team ID — to carry a signing identifier beginning `com.github.reportmate`.

## Application usage watcher

`reportmate-appusage` runs continuously under launchd with `KeepAlive`,
subscribing to NSWorkspace launch and termination notifications and ticking
periodically to attribute foreground and active time. It writes to
`/Library/Managed Reports/appusage.sqlite` (WAL mode), one row per session with
duration, foreground seconds, active seconds, and a reporting watermark of what
the server has already accepted. The applications module reads it; sessions are
retired only after the API confirms delivery.

"Active" means the app held OS focus *and* there was system input within the
preceding 300 seconds. "Foreground" is focus regardless of input.
