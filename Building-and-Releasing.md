# Building and Releasing

`build.sh` is the whole build system. It compiles the Swift package, assembles
the app bundle, writes the LaunchDaemon plists and install scripts, and produces
a pkg, a zip and a dmg. The Makefile is a thin set of shortcuts over it.

## Prerequisites

- macOS 14+ with Xcode command line tools.
- Swift 6 toolchain.
- Homebrew bash 5. `build.sh` starts with `#!/opt/homebrew/bin/bash`; system
  bash 3.2 will not run it.

```
brew install bash
```

## Building

```
./build.sh
```

Common variants:

```
./build.sh --clean --version 2026.01.15.0930
```

```
./build.sh --skip-pkg --skip-zip --skip-dmg
```

### Flags

| Flag | Effect |
|---|---|
| `--version <v>` | Version to stamp. Defaults to `YYYY.MM.DD.HHMM` |
| `--debug` / `--release` | Build configuration; release is the default |
| `--clean` | Remove build artifacts first |
| `--skip-build` | Skip the Swift compile |
| `--skip-pkg`, `--skip-zip`, `--skip-dmg` | Skip that output |
| `--sign` | Code sign the binaries |
| `--distribution` | Sign with Developer ID for distribution; with `--sign`, also `productsign` the pkg |
| `--notarize` | Submit to notarytool, wait, staple and validate |
| `--api-url <url>` | Bake a default `ApiUrl` into the postinstall, written only if the key is absent |
| `--install` | Install the built package locally |
| `--create-tag` | Create and push a git tag |
| `--create-release` | Create a GitHub release (needs `gh`) |
| `--verbose` | Verbose output |
| `--help` | Usage |

### Make targets

| Target | Runs |
|---|---|
| `make build` | Debug build, no packaging |
| `make release` | Release build, no packaging |
| `make test` | `swift test` |
| `make package` | Full build with packaging |
| `make sign` | Package and sign |
| `make notarize` | Package, sign and notarize (also the default target) |
| `make install` | Copy the release binary to `/usr/local/reportmate` |
| `make clean` | `swift package clean` and remove `build/` and `.build/` |
| `make dev-setup` | Install osquery via Homebrew if missing |
| `make format` / `make lint` | swift-format / SwiftLint, if installed |

## Versioning

Versions are `YYYY.MM.DD.HHMM`. `build.sh` generates `Sources/Core/AppVersion.swift`
with the version compiled in, and restores the `"YYYY.MM.DD.HHMM"` placeholder
on exit — so the file is generated, never hand-edited, and the working tree stays
clean. The build also needs full git history (`fetch-depth: 0` in CI) because it
derives per-module versions from it.

## Signing and notarization

Credentials come from a `.env` beside `build.sh`, which is not committed. See
`.env.example` for the full set:

| Variable | Purpose |
|---|---|
| `TEAM_ID` | Apple Developer Team ID |
| `SIGNING_IDENTITY_APP` | Identity for the binaries and app bundle |
| `SIGNING_IDENTITY_INSTALLER` | Identity for `productsign` |
| `SIGNING_TIMESTAMP` | Add `--timestamp`; default true |
| `SIGNING_KEYCHAIN` | Non-default keychain path |
| `NOTARIZATION_KEYCHAIN_PROFILE` | Stored notarytool profile — preferred |
| `NOTARIZATION_APPLE_ID`, `NOTARIZATION_PASSWORD` | Legacy Apple ID + app-specific password |

There are no defaults for any of these; the repo is public and ships no signing
material.

Prefer the keychain profile. An app-specific password kept in a file is revoked
whenever the Apple ID's password changes, and notarytool reports that as a bare
`HTTP 401 … not allowed for primary authentication` with no hint that the
credential is simply dead.

```
xcrun notarytool store-credentials "notarization_credentials" --apple-id you@example.com --team-id XXXXXXXXXX --password xxxx-xxxx-xxxx-xxxx
```

The bundled macadmins extension is re-signed with `--options runtime` when
signing is on: the upstream binary ships without a hardened runtime, and
notarization rejects the package otherwise.

## Outputs

Everything lands in `release/`.

| Artifact | Notes |
|---|---|
| `ReportMate-<version>.pkg` | `pkgbuild` with identifier `com.github.reportmate`, the preinstall/postinstall scripts, and a component plist that blocks bundle relocation |
| `ReportMate-<version>.zip` | The bare CLI binary |
| `ReportMate-<version>.dmg` | Disk image |

## CI

`.github/workflows/ci.yml` runs on pushes and PRs to `main` that touch
`Sources/`, `Package.swift`, `build.sh` or the workflow itself. It installs
Homebrew bash and runs `./build.sh --skip-pkg --skip-zip --skip-dmg` on
`macos-14`. Compile validation only — no packaging, signing or tests.

`.github/workflows/release.yml` runs on `v*` tags, on `YYYY.MM.DD.HHMM` tags, and
on manual dispatch. It builds with `--skip-zip --skip-dmg`, verifies the pkg
name matches the expected version pattern, generates a SHA-256 sidecar, and
publishes both as a GitHub release with auto-generated notes.

**The released pkg is unsigned and unnotarized.** No Apple Developer ID material
is held in this repository. Sign and notarize the artifact with your own
identities before deploying it, exactly as the release notes describe:

```
codesign --force --options runtime --timestamp --sign "Developer ID Application: <Org> (<TeamID>)" "/Applications/Utilities/Managed Reports Runner.app"
```

```
productsign --timestamp --sign "Developer ID Installer: <Org> (<TeamID>)" ReportMate-<version>.pkg ReportMate-<version>-signed.pkg
```

```
xcrun notarytool submit ReportMate-<version>-signed.pkg --apple-id <apple-id> --team-id <TeamID> --password <app-specific-password> --wait
```

```
xcrun stapler staple ReportMate-<version>-signed.pkg
```
