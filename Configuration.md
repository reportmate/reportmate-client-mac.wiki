# Configuration

Every setting the client reads, where it can come from, and what it does.
Everything on this page is taken from `Sources/Core/Configuration/ConfigurationManager.swift`.

The preference domain is `com.github.reportmate` throughout.

## Precedence

`ConfigurationManager` starts from the embedded defaults and merges each source
over the last, so a later source wins:

1. Embedded defaults.
2. User plist — `~/Library/Managed Reports/reportmate.plist`.
3. System plist — `/Library/Preferences/com.github.reportmate.plist`.
4. Managed preferences — the `com.github.reportmate` suite, which is where an
   MDM configuration profile lands.
5. Environment variables with the `REPORTMATE_` prefix.
6. Command-line overrides.

Because the client runs as root under launchd, "user plist" means root's home
directory in practice. The system plist is what the installer and the GUI write.

Two limits are worth knowing. The managed-preferences reader maps only seven
keys (marked in the table below), so a profile cannot set the timeouts, osquery
paths or `ValidateSSL`. And only `ApiUrl`, `DeviceId` and `StorageMode` can be
overridden from the command line.

## Keys

| Key | Type | Default | Effect |
|---|---|---|---|
| `ApiUrl` | string | none | Base URL of the ReportMate API. The client appends `api/v1/events`. Without it, transmission fails with `API URL not configured`. Profile-settable. |
| `DeviceId` | string | derived | Device UUID sent as `metadata.deviceId`. When unset, a stable UUID is derived by SHA-256 of the hardware serial. Profile-settable. |
| `Passphrase` | string | none | Sent as the `X-Client-Passphrase` header. Profile-settable. |
| `ApiKey` | string | none | Sent as the `X-API-Key` header. Sent alongside the passphrase; the API prefers the key and falls through to the passphrase, so both can coexist during a rollout. Profile-settable. |
| `CollectionInterval` | integer | `3600` | Carried in the configuration but not used to schedule anything — scheduling is done by the LaunchDaemons. Profile-settable. |
| `LogLevel` | string | `info` | Carried in the configuration. Effective console and file levels are set by `-v` on the command line, not by this key. Profile-settable. |
| `EnabledModules` | array of string | `hardware, system, network, security, applications, management, inventory, identity, peripherals, installs` | Modules run when no `--run-module`/`--run-modules` flag is given. Profile-settable. |
| `OsqueryPath` | string | `/usr/local/bin/osqueryi` | Path to the osquery shell. |
| `OsqueryExtensionPath` | string | resolved | Explicit path to the macadmins extension. When unset, the resolution order in [[Architecture]] applies. |
| `ExtensionEnabled` | boolean | `true` | When false, no extension is loaded and every extension-table query falls back to shell collection. |
| `UseAltSystemInfo` | boolean | `true` | Prefer the extension's `alt_system_info` table over `system_info`, avoiding a network permission prompt on macOS 15+. |
| `ValidateSSL` | boolean | `true` | Present in the configuration model; surfaced in the GUI. |
| `Timeout` | integer | `300` | HTTP request timeout in seconds for API calls. |
| `CompressPayload` | boolean | `true` | Gzip the check-in body and set `Content-Encoding: gzip`. Set false to put a machine back on uncompressed check-ins without shipping a new client. If the encoder declines, the body is sent uncompressed regardless. |
| `QueryTimeoutSeconds` | number | `30` | Per-query timeout for built-in osquery tables. `osqueryi` is SIGTERMed, then SIGKILLed after a 2 s grace period. |
| `ExtensionQueryTimeoutSeconds` | number | `60` | Per-query timeout for macadmins extension tables. Higher because the extension path includes a startup sleep plus registration, and some tables do online I/O. |
| `ModuleTimeoutSeconds` | number | `120` | Per-module wall-clock budget. |
| `StorageMode` | string | `auto` | `quick`, `deep` or `auto`. Controls whether the hardware module runs directory-level storage analysis — see [[Modules]]. |

## Environment variables

| Variable | Sets |
|---|---|
| `REPORTMATE_API_URL` | `ApiUrl` |
| `REPORTMATE_DEVICE_ID` | `DeviceId` |
| `REPORTMATE_PASSPHRASE` | `Passphrase` |
| `REPORTMATE_API_KEY` | `ApiKey` |
| `REPORTMATE_COLLECTION_INTERVAL` | `CollectionInterval` |
| `REPORTMATE_LOG_LEVEL` | `LogLevel` |
| `REPORTMATE_QUERY_TIMEOUT` | `QueryTimeoutSeconds` |
| `REPORTMATE_EXTENSION_QUERY_TIMEOUT` | `ExtensionQueryTimeoutSeconds` |
| `REPORTMATE_MODULE_TIMEOUT` | `ModuleTimeoutSeconds` |

There is no environment variable for `EnabledModules`; use the plist, a profile,
or `--run-modules`.

## Setting values locally

```
sudo defaults write /Library/Preferences/com.github.reportmate ApiUrl -string "https://reportmate.example.com"
```

```
sudo defaults write /Library/Preferences/com.github.reportmate EnabledModules -array hardware system network security applications management inventory identity peripherals installs
```

The postinstall seeds `CollectionInterval`, `LogLevel`, `OsqueryPath`,
`OsqueryExtensionPath`, `ExtensionEnabled`, `ValidateSSL`, `Timeout` and
`EnabledModules` — but only where the key is absent, so your values survive
upgrades.

## Setting values by MDM profile

Deliver a `com.github.reportmate` custom-settings payload. Only the seven
profile-settable keys in the table above are read from managed preferences.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>PayloadDisplayName</key>
  <string>ReportMate</string>
  <key>PayloadIdentifier</key>
  <string>com.example.reportmate.settings</string>
  <key>PayloadType</key>
  <string>Configuration</string>
  <key>PayloadUUID</key>
  <string>3F2B7A10-9C41-4E6B-8A55-1D0C7E4B9F22</string>
  <key>PayloadVersion</key>
  <integer>1</integer>
  <key>PayloadContent</key>
  <array>
    <dict>
      <key>PayloadType</key>
      <string>com.github.reportmate</string>
      <key>PayloadIdentifier</key>
      <string>com.example.reportmate.settings.prefs</string>
      <key>PayloadUUID</key>
      <string>7C1E4D88-25AF-4B33-9E70-6A2F8C5B1D04</string>
      <key>PayloadVersion</key>
      <integer>1</integer>
      <key>ApiUrl</key>
      <string>https://reportmate.example.com</string>
      <key>Passphrase</key>
      <string>your-client-passphrase</string>
      <key>EnabledModules</key>
      <array>
        <string>hardware</string>
        <string>system</string>
        <string>network</string>
        <string>security</string>
        <string>applications</string>
        <string>management</string>
        <string>inventory</string>
        <string>identity</string>
        <string>peripherals</string>
        <string>installs</string>
      </array>
    </dict>
  </array>
</dict>
</plist>
```

A key delivered this way is *forced*. The GUI detects that with
`CFPreferencesAppValueIsForced` and refuses to overwrite it, showing the key as
managed instead.

## GUI

`Managed Reports Runner.app` exposes `ApiUrl`, `DeviceId`, `Passphrase`,
`ValidateSSL`, `CollectionInterval`, `LogLevel`, `StorageMode`, `Timeout`,
`OsqueryPath`, `OsqueryExtensionPath`, `ExtensionEnabled`, `UseAltSystemInfo`
and `EnabledModules`. Edits auto-save 0.75 s after the last keystroke, written
to the system plist through the privileged XPC helper. Keys forced by a profile
are read-only.
