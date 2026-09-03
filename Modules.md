# Modules

A module is one collector with one top-level key in the payload. Each is a
subclass of `BaseModuleProcessor` implementing `collectData()`, and each may use
`executeWithFallback(osquery:bash:)` — osquery first, shell second — or drive
shell commands directly.

## Module names

| Name | Processor | Notes |
|---|---|---|
| `hardware` | `HardwareModuleProcessor` | |
| `system` | `SystemModuleProcessor` | |
| `network` | `NetworkModuleProcessor` | |
| `security` | `SecurityModuleProcessor` | |
| `applications` | `ApplicationsModuleProcessor` | Also receives the app-usage service |
| `management` | `ManagementModuleProcessor` | |
| `inventory` | `InventoryModuleProcessor` | |
| `identity` | `IdentityModuleProcessor` | |
| `installs` | `InstallsModuleProcessor` | |
| `peripherals` | `PeripheralsModuleProcessor` | |
| `displays` | `PeripheralsModuleProcessor` | Alias; displays and printers were folded into peripherals |
| `printers` | `PeripheralsModuleProcessor` | Alias |

Anything else logs `Unknown module: <name>` and is skipped. The payload envelope
also carries `profiles`, `displays` and `printers` slots for parity with the
Windows client, but no macOS processor populates them under those names.

The examples below are hand-authored illustrations of the shape, not captured
output. Fields are omitted where a Mac would not report them.

---

## inventory

Device identity and the organisational metadata an enrolment process wrote to
disk.

**Sources.** osquery `system_info` (`uuid`, `hardware_serial`, `computer_name`),
with a `system_profiler SPHardwareDataType` + `hostname` shell fallback. Asset
metadata is parsed from `/Library/Management/Inventory.yaml` — the keys `asset`,
`location`, `allocation`, `area`, `catalog`, `usage` and `fleet`, mapped onto
`assetTag`, `location`, `owner`, `department`, `catalog`, `usage` and `fleet`.
`fleet` is truncated at the first comma, because a spill from the enrolment
script's `IFS`-split can append later CSV columns to it.

```json
{
  "inventory": {
    "deviceName": "MB-0001",
    "serialNumber": "MB-0001",
    "assetTag": "AST-4471",
    "uuid": "5B7C2E90-3A44-4F18-9C6D-2E8B0A17D355",
    "location": "Building A",
    "owner": "helpdesk",
    "department": "Design",
    "catalog": "production",
    "usage": "shared",
    "fleet": "lab-a",
    "collectionTimestamp": "2026-01-15T09:30:12Z",
    "success": true
  }
}
```

---

## system

Operating system, uptime, kernel, launchd jobs, update state and the macOS
extension surfaces.

**Sources.** osquery `os_version`, `system_info`, `uptime`, `kernel_info`,
`launchd`, `system_extensions`, `kernel_extensions`, `package_receipts`, and the
macadmins extension's `pending_apple_updates`. Shell fallbacks use `sw_vers`,
`uname`, `sysctl`, `launchctl` and `codesign`. Boot time comes from
`sysctl kern.boottime` and is published at `systemDetails.bootTime`.

Reboot and OS-update detection read this module's output — see [[Architecture]].

```json
{
  "system": {
    "operatingSystem": {
      "name": "macOS",
      "version": "15.3",
      "major": "15",
      "minor": "3",
      "patch": "0",
      "buildNumber": "24D60",
      "arch": "arm64"
    },
    "systemDetails": {
      "computerName": "MB-0001",
      "bootTime": "2026-01-14T07:41:03Z",
      "timeZone": "UTC"
    },
    "uptime": 92349,
    "uptimeString": "1 day, 1 hour, 39 minutes",
    "kernelInfo": { "version": "24.3.0", "path": "/System/Library/Kernels/kernel" },
    "scheduledTasks": [],
    "services": [
      { "name": "com.github.reportmate.hourly", "status": "loaded", "disabled": false }
    ],
    "pendingAppleUpdates": [
      { "name": "macOS Sequoia 15.3.1", "version": "15.3.1", "restartRequired": true }
    ],
    "installHistory": [
      { "packageId": "com.github.reportmate", "version": "2026.01.15.0930", "installTime": "2026-01-15T09:12:44Z" }
    ],
    "environment": {},
    "systemConfiguration": {},
    "loginItems": [],
    "systemExtensions": [],
    "kernelExtensions": [],
    "privilegedHelperTools": []
  }
}
```

---

## hardware

Model, chip, memory, storage, displays, battery, radios and thermals.

**Sources.** osquery `system_info`, `battery` and `mounts`; `system_profiler`
for `SPHardwareDataType`, `SPMemoryDataType`, `SPStorageDataType`,
`SPNVMeDataType`, `SPDisplaysDataType`, `SPPowerDataType`, `SPAirPortDataType`
and `SPBluetoothDataType`; `ioreg` for the platform serial, the marketing
product name and display `DisplayAttributes` (including EDID serials);
`sysctl` for the Apple Silicon core split and NPU detection; `diskutil` and
`tmutil` for volume details; `du` for the deep storage walk.

Model names are resolved to a marketing name where possible ("Mac mini (2024)")
with the raw `Mac16,11`-style identifier kept alongside. `manufacturer` is
normalised to `Apple`, and `processor.name` has its redundant `Apple ` prefix
stripped.

**Storage modes.** `StorageMode` (or `--storage-mode`) decides whether the
directory-level walk of the root volume runs:

| Mode | Behaviour |
|---|---|
| `quick` | Drive totals only; a previous deep analysis is reused from cache if present |
| `deep` | Always run the directory walk, then update the cache |
| `auto` | Run the walk only when the cache is missing or expired |

The hourly daemon runs `quick`; the daily daemon runs `deep`. When no cache
exists and the walk did not run, the drive carries
`"storageAnalysisEnabled": false`.

```json
{
  "hardware": {
    "collectedAt": "2026-01-15T09:30:44Z",
    "model": "MacBook Pro (2024)",
    "model_identifier": "Mac16,7",
    "manufacturer": "Apple",
    "formFactor": "laptop",
    "processor": {
      "name": "M4 Pro",
      "cores": 14,
      "performance_cores": 10,
      "efficiency_cores": 4,
      "logical_cores": 14,
      "architecture": "ARM64",
      "manufacturer": "Apple"
    },
    "graphics": {
      "name": "Apple M4 Pro",
      "manufacturer": "Apple",
      "cores": 20,
      "bus": "Builtin",
      "device_type": "GPU",
      "metal_support": "Metal 4",
      "vendor": "Apple"
    },
    "displays": [
      {
        "name": "Built-in Liquid Retina XDR Display",
        "display_type": "Retina LCD",
        "resolution": "3456 x 2234",
        "scaled_resolution": "1728 x 1117 @ 120.00Hz",
        "is_main_display": true,
        "mirror": false,
        "online": true
      }
    ],
    "memory": {
      "physical_memory": 51539607552,
      "type": "LPDDR5",
      "unified_memory": true,
      "manufacturer": "Hynix"
    },
    "storage": [
      {
        "name": "Macintosh HD",
        "is_internal": true,
        "health": "Good",
        "storageAnalysisEnabled": true
      }
    ],
    "battery": {
      "health": "Good",
      "condition": "Normal",
      "cycle_count": 118,
      "percent_remaining": 84,
      "state": "AC Power"
    },
    "wireless": {},
    "bluetooth": {},
    "thermal": {},
    "npu": { "present": true }
  }
}
```

---

## network

Interfaces, addressing, DNS, Wi-Fi and VPN, plus a measured throughput test.

**Sources.** osquery `interface_addresses` joined to `interface_details`, and
the macadmins extension's `network_quality` and `wifi_network` tables. Shell
collection uses `ifconfig`, `networksetup`, `scutil`, the CoreWLAN-backed
`airport` data and `system_profiler SPAirPortDataType`.

The network-quality step measures actual throughput and takes 20–30 seconds; it
runs on every collection of this module. If the current SSID is unreadable
because Location Services is off, the client substitutes the first known network
and marks it with a `note`.

```json
{
  "network": {
    "hostname": "MB-0001",
    "localHostname": "MB-0001",
    "sharingName": "MB-0001",
    "interfaces": [
      {
        "name": "en0",
        "displayName": "Wi-Fi",
        "type": "WiFi",
        "macAddress": "aa:bb:cc:00:11:22",
        "mtu": 1500,
        "isUp": true,
        "isLoopback": false,
        "addresses": [
          { "address": "10.0.12.44", "netmask": "255.255.255.0", "family": "IPv4" }
        ]
      }
    ],
    "routes": [],
    "dnsConfiguration": { "servers": ["10.0.0.10"], "searchDomains": ["example.com"] },
    "wifiInfo": {
      "powerStatus": true,
      "knownNetworks": [{ "ssid": "example-corp", "securityType": "WPA2 Enterprise" }]
    },
    "currentWiFiNetwork": {
      "ssid": "example-corp",
      "bssid": "aa:bb:cc:dd:ee:ff",
      "channel": "44",
      "rssi": -52
    },
    "networkQuality": { "downloadMbps": 412.6, "uploadMbps": 88.1 },
    "vpnConnections": [],
    "listeningPorts": [],
    "arpCache": [],
    "activeConnection": { "interface": "en0", "address": "10.0.12.44" }
  }
}
```

---

## security

Twenty-two independent posture probes.

**Sources.** `csrutil`, `spctl`, `fdesetup`, `socketfilterfw`, `nvram`,
`systemsetup`, `system_profiler`, `dscl`, `security` and `launchctl` for the
shell probes; osquery `xprotect_entries`; and the macadmins extension's
`sofa_unpatched_cves`, `sofa_security_release_info`, `filevault_users` and
`authdb` tables. The SOFA tables fetch the SOFA feed over the network, which is
why extension queries get their own, longer timeout.

Platform SSO is deliberately *not* collected here — it is an identity concern and
lives in the identity module, where it is not stuck behind these slower probes.

```json
{
  "security": {
    "systemIntegrityProtection": { "enabled": true, "status": "Enabled" },
    "gatekeeper": { "enabled": true, "status": "Enabled", "developerIdEnabled": true },
    "firewall": { "enabled": true, "stealthMode": false },
    "fileVault": { "enabled": true, "status": "Enabled" },
    "fileVaultUsers": [{ "username": "localadmin" }],
    "secureToken": { "enabled": true },
    "bootstrapToken": { "escrowed": true },
    "xprotect": { "version": "5290" },
    "ssh": { "remoteLoginEnabled": false },
    "secureBoot": { "policy": "full" },
    "firmwarePassword": { "enabled": false },
    "rootUser": { "enabled": false },
    "mrt": { "version": "1.93" },
    "secureEnclave": { "present": true },
    "activationLock": { "enabled": false },
    "authorizationDB": {},
    "unpatchedCVEs": [{ "cve": "CVE-2026-00000", "patchedVersion": "15.3.1" }],
    "securityReleaseInfo": { "latestOS": "15.3.1", "activelyExploitedCVEs": 0 },
    "remoteManagement": {
      "ard_enabled": false,
      "screen_sharing_enabled": false,
      "remote_login_enabled": false
    },
    "certificates": [],
    "endpointSecurity": [],
    "edrProducts": []
  }
}
```

---

## identity

Local accounts, groups, sessions and directory state.

**Sources.** `dscl` is the primary source — the osquery `users` table is
deliberately skipped because it carries no admin status or SSH access. Local
users with UID between 500 and 65533 are enumerated, and each is read for
`UniqueID`, `PrimaryGroupID`, `RealName`, `NFSHomeDirectory`, `UserShell` and
`GeneratedUID`, plus admin, SSH and Screen Sharing group membership. Sessions
come from osquery `logged_in_users` and login history from `last`/`wtmp`.
Linked Apple ID is read from `MobileMeAccounts`, Platform SSO from
`/usr/bin/app-sso`, and auto-login from
`/Library/Preferences/com.apple.loginwindow`.

```json
{
  "identity": {
    "users": [
      {
        "username": "jdoe",
        "realName": "J Doe",
        "uid": 501,
        "gid": 20,
        "homeDirectory": "/Users/jdoe",
        "shell": "/bin/zsh",
        "uuid": "9A0C4E71-77B2-4C15-8D31-B4E6F0A2C983",
        "isAdmin": false,
        "sshAccess": false,
        "screenSharingAccess": false,
        "autoLoginEnabled": false,
        "lastLogon": "2026-01-15T08:55:10Z",
        "failedLoginCount": 0,
        "linkedAppleId": "",
        "groupMembership": "staff,everyone",
        "isDisabled": false
      }
    ],
    "groups": [{ "name": "admin", "gid": 80 }],
    "loggedInUsers": [{ "username": "jdoe", "tty": "console", "time": "2026-01-15T08:55:10Z" }],
    "loginHistory": [],
    "directoryServices": { "nodes": ["/Local/Default"] },
    "secureTokenUsers": ["localadmin"],
    "platformSSOUsers": [],
    "summary": { "totalUsers": 2, "adminCount": 1, "loggedInCount": 1 }
  }
}
```

---

## applications

Installed apps, running processes, startup items and usage.

**Sources.** osquery `apps` (restricted to `/Applications`,
`/System/Applications` and any `*/Applications/*` path), `processes`, `launchd`,
`startup_items` and the Background Task Management data. The shell fallback
walks `.app` bundles with `find` and reads each `Info.plist` with `PlistBuddy`.
Usage comes from the watcher's SQLite database via `ApplicationUsageService`.

`source` is derived from the install path: `/System/…` is `Apple`,
`/Applications/…` is `Local`, an App Store marker gives `App Store`, anything
else is `User`.

**Usage accounting.** `applicationUsage` describes the current window;
`dailyUsageHistory` is per-day, per-app increments and is produced *only* when
the data came from the watcher — the polling fallback has no watermark, so
anything it reported would be double-counted next cycle. Each session carries a
watermark of the seconds already accepted by the server, so a still-running app
contributes only its increment. A launch is counted once, on the day it
happened, the first time its session is reported. Sessions are retired only
after the API confirms delivery.

```json
{
  "applications": {
    "installedApplications": [
      {
        "name": "Safari",
        "path": "/Applications/Safari.app",
        "bundleIdentifier": "com.apple.Safari",
        "version": "18.3",
        "buildVersion": "20621.1.15.11.10",
        "category": "public.app-category.productivity",
        "source": "Local",
        "minimumSystemVersion": "15.0",
        "developmentRegion": "en",
        "compiler": "com.apple.compilers.llvm.clang.1_0"
      }
    ],
    "runningProcesses": [{ "name": "Safari", "pid": 4211, "uid": 501 }],
    "startupPrograms": [],
    "applicationUsage": {
      "status": "ok",
      "captureMethod": "watcher",
      "generatedAt": "2026-01-15T09:30:50Z",
      "windowStart": "2026-01-15T00:00:00Z",
      "windowEnd": "2026-01-15T09:30:50Z",
      "totalLaunches": 6,
      "totalUsageSeconds": 12840,
      "activeSessions": [
        {
          "sessionId": "6f2a…",
          "name": "Safari",
          "path": "/Applications/Safari.app",
          "processId": 4211,
          "user": "jdoe",
          "startTime": "2026-01-15T08:56:02Z",
          "durationSeconds": 2088,
          "foregroundSeconds": 1450,
          "activeSeconds": 1122,
          "isActive": true
        }
      ]
    },
    "dailyUsageHistory": [
      {
        "date": "2026-01-15",
        "appName": "Safari",
        "launches": 1,
        "totalSeconds": 2088,
        "activeSeconds": 1122
      }
    ]
  }
}
```

---

## installs

Managed software state: Munki, Homebrew and the OS installer history.

**Sources.** osquery `package_install_history` and `homebrew_packages`; Munki's
`ManagedInstallReport.plist`, its `ManagedSoftwareUpdate.log` run log, its
manifest and catalogs. Newer Munki builds write structured session reports; when
those are present they replace the log slicing and the regex attribution of
messages to items, and the legacy plist path is left alone.

Per-item warnings and errors are matched back to the item they belong to by
pattern-matching Munki's message text, and items are enriched with `category`
and `developer` from the catalog. `munki.status` is derived: `Error` if there
are errors, else `Warning` if there are warnings, else `Active` if the last run
succeeded, else `Inactive`.

`runLog` is carried at the top level under the same key the Windows client uses
for Cimian, so the dashboard reads both platforms the same way.

This module is what the Munki postflight collects, and its results also drive
per-item events in the payload's `events` array.

```json
{
  "installs": {
    "installHistory": [
      { "packageId": "com.apple.pkg.Safari", "version": "18.3", "installTime": "2026-01-12T04:11:20Z" }
    ],
    "homebrewPackages": [{ "name": "jq", "version": "1.7.1" }],
    "managedInstalls": [
      {
        "name": "ExampleApp",
        "displayName": "Example App",
        "version": "4.2.0",
        "installedVersion": "4.2.0",
        "status": "Installed",
        "type": "managed_install",
        "installedSize": 184320
      }
    ],
    "pendingUpdates": [{ "name": "ExampleTool", "version": "2.9.1" }],
    "munki": {
      "isInstalled": true,
      "version": "6.6.1",
      "status": "Active",
      "lastRunSuccess": true,
      "clientIdentifier": "labs/design",
      "manifestName": "labs/design",
      "softwareRepoURL": "https://munki.example.com/repo",
      "consoleUser": "jdoe",
      "startTime": "2026-01-15T09:05:00Z",
      "endTime": "2026-01-15T09:07:41Z",
      "lastRun": "2026-01-15T09:07:41Z",
      "catalogs": ["production"],
      "newlyInstalledCount": 1,
      "newlyInstalledItems": [{ "name": "ExampleApp", "version": "4.2.0" }],
      "newlyRemovedCount": 0,
      "newlyRemovedItems": [],
      "items": [
        {
          "id": "exampleapp",
          "name": "ExampleApp",
          "displayName": "Example App",
          "version": "4.2.0",
          "installedVersion": "4.2.0",
          "status": "Installed",
          "type": "managed_install",
          "installedSize": 184320,
          "endTime": "2026-01-15T09:07:12Z",
          "lastError": "",
          "lastWarning": "",
          "pendingReason": "",
          "category": "Productivity",
          "developer": "Example Ltd"
        }
      ]
    },
    "runLog": "…"
  }
}
```

---

## management

MDM enrolment, profiles, managed policies and the estate's log roots.

**Sources.** osquery `system_info` and the macadmins extension's `mdm` table;
`/usr/libexec/mdmclient dumpManagementStatus` for supervision, user enrolment,
activation-lock policy and organisation details; `profiles -C -v` and
`system_profiler SPConfigurationProfileDataType` for installed profiles, server
and check-in URLs and SCEP payloads; and the osquery `managed_policies` table
for forced preferences.

The MDM identity certificate is resolved through the `com.apple.mdm` payload,
which names its certificate by UUID; that UUID resolves to the ACME, SCEP or
PKCS12 payload that provisions it, which carries the subject CN. Matching
keychain labels against an "MDM" substring is not used: it picks up dead
certificates from previous enrolments and cannot match identities named by bare
GUID at all.

Every one of the nine steps is isolated. A step that throws records an entry in
`_collection_errors` and returns a safe default rather than sinking the module —
a management payload that never arrives leaves the server showing the device's
previous record, so a re-enrolled Mac would report its old MDM provider
indefinitely.

`logs` is a file-system survey of the management-tool log roots
(`/Library/Managed <Tool>/logs`, the MDM agent's own log location, and
`/var/log/install.log`), reporting file inventories, error and warning counts,
capped tails and each tool's version read from its package receipt or bundle.
The Windows client emits the same shape under `management.logs`.

```json
{
  "management": {
    "mdm_enrollment": {
      "enrolled": "true",
      "server_url": "https://mdm.example.com/mdm/",
      "checkin_url": "https://mdm.example.com/checkin/",
      "user_approved": "true",
      "installed_from_dep": "true",
      "dep_capable": "true",
      "access_rights": "8191",
      "has_scep_payload": "true"
    },
    "mdm_info": { "is_supervised": "true", "org_name": "Example Org" },
    "mdm_certificate": {
      "push_topic": "com.apple.mgmt.External.0000",
      "cert_subject": "MDM Identity",
      "cert_expires": "2027-02-01T00:00:00Z",
      "mdm_provider": "Example MDM"
    },
    "ade_configuration": { "activation_record_present": true },
    "device_identifiers": { "serial_number": "MB-0001" },
    "remote_management": { "ard_enabled": false },
    "installed_profiles": [
      {
        "identifier": "com.example.reportmate.settings",
        "displayName": "ReportMate",
        "organization": "Example Org",
        "installDate": "2026-01-10T12:00:00Z"
      }
    ],
    "managed_policies": [
      { "domain": "com.github.reportmate", "name": "ApiUrl", "forced": 1 }
    ],
    "logs": {
      "platform": "macOS",
      "roots": [
        {
          "name": "Managed Reports",
          "tool": "reports",
          "version": "2026.01.15.0930",
          "errors": 0,
          "warnings": 0
        }
      ]
    }
  }
}
```

---

## peripherals

Everything attached to the Mac, in one flat set of per-category arrays. This
module also answers to `displays` and `printers`.

**Sources.** osquery `usb_devices`; `system_profiler` for `SPUSBDataType`,
`SPAudioDataType`, `SPBluetoothDataType`, `SPCameraDataType`,
`SPThunderboltDataType` and `SPPrintersDataType`; `ioreg` for a single pass over
the HID registry; and CUPS data for printers.

Input devices are classified from one HID enumeration rather than four separate
`ioreg`/`system_profiler` scrapes, and are deduplicated on name plus
vendor/product id — a device is enumerated once per HID collection it publishes,
so the same keyboard otherwise appears several times.

```json
{
  "peripherals": {
    "collectedAt": "2026-01-15T09:31:02Z",
    "usbDevices": [
      {
        "vendor": "Example Ltd",
        "vendor_id": "0x1234",
        "model": "Example Hub",
        "model_id": "0x5678",
        "serial": "EX-0001",
        "removable": 1
      }
    ],
    "inputDevices": {
      "keyboards": [{ "name": "Apple Internal Keyboard", "type": "Keyboard" }],
      "mice": [],
      "trackpads": [{ "name": "Apple Internal Trackpad" }],
      "tablets": []
    },
    "audioDevices": [{ "name": "MacBook Pro Speakers" }],
    "bluetoothDevices": [{ "name": "Example Headset", "connected": true }],
    "cameras": [{ "name": "FaceTime HD Camera" }],
    "thunderboltDevices": [],
    "printers": [
      {
        "name": "Design-Floor2",
        "status": "idle",
        "uri": "ipp://print.example.com/printers/design",
        "ppd": "Example Printer PPD",
        "driverVersion": "1.4"
      }
    ],
    "scanners": [],
    "externalStorage": [],
    "serialPorts": []
  }
}
```

---

## Where the query text lives

The SQL each module runs is written inline in its processor, not loaded from a
file. `Sources/Resources/queries.json` and
`Sources/Resources/fallback_collection.sh` exist in the tree but are not
referenced by any code path; treat them as reference material, not as the
queries actually issued.
