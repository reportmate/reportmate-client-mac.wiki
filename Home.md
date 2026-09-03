# ReportMate macOS Client

`reportmate-client-mac` is the macOS endpoint agent for ReportMate. It is a
native Swift 6 package that collects device telemetry — hardware, system,
security, network, identity, applications, managed installs, MDM state and
peripherals — and POSTs it as a single JSON payload to the ReportMate API.

Data comes from osquery (with the macadmins osquery extension) wherever a table
exists, and from `system_profiler`, `ioreg`, `dscl`, `profiles`, `mdmclient` and
other command-line tools where it does not. Every module falls back to shell
collection when osquery is unavailable, so a Mac without osquery still reports.

Collection is scheduled by LaunchDaemons on staggered intervals, plus a Munki
postflight hook that reports managed installs immediately after every
`managedsoftwareupdate` run.

## What ships in the package

| Component | Path | Role |
|---|---|---|
| `managedreportsrunner` | `/Applications/Utilities/Managed Reports Runner.app/Contents/MacOS/` | CLI collector; must run as root |
| `ReportMateApp` | same bundle | SwiftUI settings and run GUI |
| `ReportMateHelper` | same bundle | Privileged XPC helper the GUI uses to run collections and write system preferences |
| `reportmate-appusage` | `/usr/local/reportmate/` | Persistent watcher recording application launches and focus time |
| `macadmins_extension.ext` | `/usr/local/reportmate/` | Bundled macadmins osquery extension |

## Pages

| Page | Contents |
|---|---|
| [[Getting Started]] | Install, point at an API, verify a check-in |
| [[Installation]] | Package layout, LaunchDaemons, privacy profile, Munki integration |
| [[Configuration]] | Every preference key, defaults, precedence, MDM profile delivery |
| [[Modules]] | Every collection module, its sources and its output shape |
| [[Architecture]] | Targets, collection flow, payload format, caching |
| [[Command Line Reference]] | Every flag on every binary |
| [[Logging]] | Log files, rotation, verbosity levels |
| [[Building and Releasing]] | `build.sh`, signing, notarization, CI |
| [[Troubleshooting]] | Failure modes visible in the code and their fixes |
| [[Development]] | Clone, build, test, run locally |

## Other ReportMate repos

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [reportmate-mcp](https://github.com/reportmate/reportmate-mcp) | MCP server exposing the fleet to AI agents |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |
