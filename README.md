# Installationsassistent

![Platform: macOS](https://img.shields.io/badge/platform-macOS-000000?logo=apple)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI%20%2B%20Liquid%20Glass-0A84FF)
![CLI](https://img.shields.io/badge/CLI-Headless%20%26%20JSON-34C759)
![Languages](https://img.shields.io/badge/i18n-DE%20%7C%20EN%20%7C%20FR%20%7C%20PL%20%7C%20RU-5856D6)
![Encryption](https://img.shields.io/badge/security-AES--256%20%26%20PBKDF2--SHA256-FF9500)

Native macOS **build and DMG installer generator** (SwiftUI GUI + full headless terminal CLI in a single binary). It automatically turns an `.xcodeproj` or `.xcworkspace` project into a signable, notarizable, verifiable, and optionally **AES-256-encrypted `.dmg` image** — either in classic drag-and-drop mode or with a **standalone compiled native macOS setup app** (featuring Welcome, README, license acceptance, optional product activation, Mac admin authentication, automatic permission & minimum-macOS detection, and Apple Liquid Glass on macOS 26.0+ with fallback back to macOS 13.0).

For a chronological summary of recent changes, see [UPDATE.md](./UPDATE.md).

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Quick Start (GUI & Build)](#quick-start-gui--build)
- [Terminal / CLI Reference](#terminal--cli-reference)
- [Architecture & Pipeline](#architecture--pipeline)
- [Project Structure](#project-structure)
- [Localization Databases (5 Languages)](#localization-databases-5-languages)
- [Security Architecture & Invariants](#security-architecture--invariants)
- [AI Agent Reference (Repository Contract)](#ai-agent-reference-repository-contract)
- [Author, Contact & Copyright](#author-contact--copyright)

---

## Features

| Area | Capabilities |
| :--- | :--- |
| **GUI Wizard (4 Steps)** | Select project (drag & drop / `⌘O`) → configure options with live preview (default `960×700`, minimum `840×620`, scrollable preview column) → 7-stage build pipeline with live filterable log → completion view with SHA-256 & Finder reveal. |
| **Standalone Setup App** | Compiles `<App> installieren.app` as a **Universal Binary** (`arm64` + `x86_64` via `lipo`, with host fallback & SHA-256 cache) directly into the DMG (Welcome, README, optional license, optional activation, progress bar, "Open App Now"). |
| **Auto-Detected Permissions** | Inspects built `.app` bundles (`NS*UsageDescription` + `codesign` entitlements), propagates usage descriptions into the setup app's `Info.plist`, applies safe POSIX permissions (`+x` / `u+rwX,go+rX`), registers with Launch Services (`lsregister -f`), and displays 1-click System Settings deep links without bypassing TCC/SIP. |
| **Minimum macOS Version Check** | Automatically reads `LSMinimumSystemVersion` (falling back to `MACOSX_DEPLOYMENT_TARGET`). The setup binary stays compiled at `macOS 13.0` so older Macs can still launch it, see a clear compatibility warning, click **Open Software Update**, and cannot proceed with an incompatible install. |
| **Apple Liquid Glass & Compatibility** | Automatically enabled on `macOS 26.0+` (`#available(macOS 26.0, *)`) with clean material/border fallbacks on `macOS 13.0–25.x`. |
| **Mac Admin Authentication** | Single native macOS system prompt (Password / PIN / Touch ID) via `osascript ... with administrator privileges` right before copying. Never displays custom password fields in SwiftUI. |
| **Product Activation (Optional)** | `XXXX-XXXX-XXXX-XXXX` key generator (`SecRandomCopyBytes`), 32-byte random salt + **PBKDF2-HMAC-SHA256** (100,000 iterations), constant-time comparison, no plaintext keys in the DMG. Optional encrypted local receipt (`HKDF-SHA256` + `AES-256-GCM`, mode `0600`). |
| **DMG Design & Layout** | Themes: *Minimal Light*, *Minimal Dark*, *Subtle Blue*, *No Background*. Formats: `UDZO` (zlib), `ULFO` (LZFSE), `UDBZ` (bzip2). Optional combined mode (setup app + classic drag & drop). |
| **Metadata & Copyright** | Automatically reads `NSHumanReadableCopyright`, `ORGANIZATIONNAME`, version, build number, and bundle ID from Xcode. Writes extended attributes, hidden `.metadata.plist`, optional `INFO.txt`, and subtle background copyright footer. |
| **Package Signing, Encryption & Integrity** | Optional **Developer ID signing** of the setup app (hardened runtime, **without** `--deep`) and DMG, optional **Apple notarization & stapling** (`xcrun notarytool --keychain-profile`), **AES-256 encryption** (`hdiutil -stdinpass`), `hdiutil verify`, and `.sha256` sidecar (computed **after** signing/stapling). |
| **Localization (5 Languages)** | German (`de`), English (`en`), French (`fr`), Polish (`pl`), and Russian (`ru`) via `.xcstrings` and JSON manuals; automatic macOS system language detection. |
| **Terminal / CLI Mode** | Headless automation in the same binary (`analyze`, `build`, `keygen`, `identities`, `version`, `help`), including `--json` output, `--no-layout` for CI/SSH, `--debug` logging, and secure password/Keychain handling. |
| **Built-in Manual & About** | 8-chapter user manual in all 5 languages (with Markdown export), floating About window (`.windowLevel(.floating)`), and one-click CLI path copy in the Help menu. |

---

## Requirements

- **macOS** with **Xcode** and **Command Line Tools** installed:
  - `/usr/bin/xcodebuild`
  - `/usr/bin/swiftc`
  - `/usr/bin/hdiutil`
  - `/usr/bin/codesign`
  - `/usr/bin/ditto` (used by generated setup apps)
  - `/usr/bin/osascript` (used for optional Finder layout and native admin authentication)
- A valid macOS application scheme in the target project.
- Optional for Finder icon positioning: Automation permission under *System Settings → Privacy & Security → Automation → Finder*. (Without permission or with `--no-layout`, a valid DMG is still produced.)
- Optional for notarization: a Keychain profile stored via `xcrun notarytool store-credentials`.

**Current Project Metadata:**
- Bundle ID: `com.xeonios-studio.Installationsassistent`
- Version / Build: `1.04` (`R0004`)
- Project Host Target: `MACOSX_DEPLOYMENT_TARGET = 27.3` (generated setup apps support `macOS 13.0+`)
- App Sandbox: `ENABLE_APP_SANDBOX = NO` (required for `xcodebuild`, `swiftc`, `hdiutil`, and Finder automation)

---

## Quick Start (GUI & Build)

### Build & Run in Xcode

1. Open `Installationsassistent.xcodeproj` in Xcode.
2. Select the **`Installationsassistent`** scheme.
3. Build & Run (`⌘R`).

### Build from the Command Line

```sh
xcodebuild \
  -project Installationsassistent.xcodeproj \
  -scheme Installationsassistent \
  -configuration Release \
  -derivedDataPath ./build \
  build
```

The built app bundle is written to:
`./build/Build/Products/Release/Installationsassistent.app`

### Keyboard Shortcuts (GUI)

| Shortcut | Action |
| :--- | :--- |
| `⌘O` | Open an Xcode project or workspace |
| `⌘↩` | Build & create DMG (in the Options step) |
| `⌘?` | Open User Manual & Help |
| `⌘Q` | Quit Installationsassistent |

---

## Terminal / CLI Reference

The same binary runs as a **GUI** (no CLI command) or as a **headless CLI** (when explicit subcommands/flags are provided). No AppKit/WindowServer context is started in CLI mode (`Task` + `dispatchMain()`).

```sh
CLI="/Applications/Installationsassistent.app/Contents/MacOS/Installationsassistent"
# Tip: "Help → Copy CLI Command" in the GUI copies the exact binary path.
```

### Subcommands

| Command | Aliases | Description |
| :--- | :--- | :--- |
| `analyze <project> [--json]` | `--analyze` | Analyzes `.xcodeproj` / `.xcworkspace` and prints schemes, versions, bundle IDs, and deployment targets. |
| `build <project> [options]` | `--build`, `-p <project>` | Runs the complete 7-stage build & DMG pipeline headlessly. |
| `keygen [--count N] [--json]` | `--generate-key` | Generates `N` cryptographically random product keys (`1–100`) in `XXXX-XXXX-XXXX-XXXX` format. |
| `identities [--json]` | — | Lists valid code-signing certificates from the macOS Keychain (`Developer ID Application` first). |
| `version` | `--version`, `-v` | Prints app name, version, build number, and copyright. |
| `help` | `--help`, `-h` | Displays complete terminal help. |

### Exit Codes

| Code | Meaning |
| :---: | :--- |
| `0` | Success |
| `1` | Runtime error (build, analysis, `hdiutil`, signing/notarization, filesystem) |
| `2` | Usage/validation error (missing arguments, invalid flag, `--notarize-profile` without `--sign-identity`, missing AES-256 password source) |

### All `build` Options

#### Build & DMG Output
| Option | Default | Description |
| :--- | :--- | :--- |
| `-p, --project <path>` | *(required)* | Path to `.xcodeproj`, `.xcworkspace`, or project directory |
| `-s, --scheme <name>` | default scheme | Xcode scheme to build |
| `-c, --configuration <name>` | `Release` | Build configuration (e.g., `Release`, `Debug`) |
| `-o, --output-dir <path>` | `~/Desktop` | Destination folder for the `.dmg` file |
| `--name <filename>` | `<App>-<Version>` | Output filename without `.dmg` extension |
| `--volume-name <name>` | `<App>` | Mounted DMG volume name |
| `--format <UDZO\|ULFO\|UDBZ>` | `UDZO` | Compression format (`zlib`, `LZFSE`, `bzip2`) |
| `--theme <light\|dark\|blue\|none>` | `light` | DMG background & setup app theme |
| `--clean` | off | Runs `clean` before building |
| `--skip-codesign` | off | Skips code signing (local test builds) |
| `--no-layout`, `--skip-finder-layout` | off | Skips Finder AppleScript (recommended for CI / SSH) |

#### Setup Wizard, Admin Auth & Product Activation
| Option | Default | Description |
| :--- | :--- | :--- |
| `--mode <wizard\|classic>` | `wizard` | Standalone setup app or classic drag & drop |
| `--include-classic-fallback` | off | Also places app + `/Applications` symlink in the DMG |
| `--no-applications-link` | link on | Omits the `/Applications` symlink in `classic` mode |
| `--install-dir <path>` | `/Applications` | Target installation directory |
| `--no-launch-after-install` | on | Hides "Open App Now" on completion |
| `--no-license` | on | Skips the license agreement step |
| `--license-title <text>` | localized | Custom title for the license page |
| `--license-file <path>` | default text | UTF-8 license file (enables license step) |
| `--readme-file <path>` | default text | UTF-8 README content file |
| `--welcome <text>` | default text | Custom welcome message |
| `--admin-auth` / `--no-admin-auth` | `--admin-auth` | Native macOS admin prompt before copying |
| `--activation` | off | Enables PBKDF2-HMAC-SHA256 product activation |
| `--activation-key <KEY>` | — | Adds a valid product key (repeatable) |
| `--activation-keys-file <path>` | — | Reads product keys line-by-line from a UTF-8 file |
| `--generate-activation-key` | off | Generates 1 random key (printed once in summary/JSON) |
| `--activation-hint <text>` | empty | Optional hint shown below the key input field |
| `--no-activation-receipt` | on | Disables saving the encrypted `activation.enc` receipt |

#### Metadata, Security & Output
| Option | Default | Description |
| :--- | :--- | :--- |
| `--copyright <text>` | from project | Copyright notice |
| `--author <text>` | from project | Publisher / author |
| `--website <url>` | empty | Website URL |
| `--summary <text>` | empty | Description / Finder comment (`⌘I`) |
| `--include-info-file` | off | Places a visible `INFO.txt` inside the DMG |
| `--no-bg-copyright` | on | Hides the copyright line on the DMG background |
| `--aes256` | off | Enables AES-256 encryption |
| `--aes-password-stdin` | — | Reads password securely from `stdin` (first line) |
| `--aes-password-env <VAR>` | — | Reads password from environment variable `VAR` |
| `--aes-password-prompt` | — | Hidden interactive prompt (2× entry via `termios`) |
| `--no-verify` | on | Skips `hdiutil verify` |
| `--sha256-file` | off | Writes `<name>.dmg.sha256` sidecar (after signing/stapling) |
| `--sign-identity <IDENTITY>` | off | Signs the setup app (hardened runtime, without `--deep`) and DMG (`codesign`) |
| `--notarize-profile <PROFILE>` | off | Notarizes & staples the DMG using a `notarytool` Keychain profile (requires `--sign-identity`) |
| `-q, --quiet` | off | Suppresses progress output |
| `-V, --verbose` | off | Prints all `xcodebuild`/`hdiutil` commands and logs |
| `--debug` | off | Enables detailed debug logging (also persisted in `~/Library/Logs/Installationsassistent/debug.log`) |
| `--json` | off | Structured JSON response on `stdout` (logs on `stderr`) |
| `--no-color` | auto (TTY) | Disables ANSI colors (also respects `NO_COLOR`) |

### Examples & JSON Schemas

```sh
# 1. Analyze a project (JSON)
"$CLI" analyze ./MyApp.xcodeproj --json

# 2. Build a Release DMG for CI/SSH (no Finder automation, with SHA-256 sidecar)
"$CLI" build ./MyApp.xcodeproj -c Release -o ./dist --no-layout --sha256-file --json

# 3. Build an AES-256-encrypted DMG (never pass raw passwords as CLI arguments!)
printf '%s\n' "$DMG_PASSWORD" | "$CLI" build ./MyApp.xcodeproj --aes-password-stdin --sha256-file

# 4. List signing certificates & build a signed, notarized DMG
"$CLI" identities --json
"$CLI" build ./MyApp.xcodeproj \
  --sign-identity "Developer ID Application: Example Corp (TEAMID)" \
  --notarize-profile "my-notary-profile" \
  --no-layout --sha256-file --json

# 5. Product activation with a generated one-time key
"$CLI" build ./MyApp.xcodeproj --generate-activation-key --no-layout --json

# 6. Generate random product keys
"$CLI" keygen --count 3 --json
```

**`analyze --json` response:**
```json
{
  "configurations": ["Debug", "Release"],
  "defaultConfiguration": "Release",
  "defaultScheme": "MyApp",
  "kind": "Xcode-Projekt",
  "path": "/path/to/MyApp.xcodeproj",
  "projectName": "MyApp",
  "schemes": [
    {
      "buildNumber": "1",
      "bundleIdentifier": "com.example.MyApp",
      "copyright": "© 2026 Example",
      "deploymentTarget": "13.0",
      "marketingVersion": "1.0",
      "name": "MyApp",
      "productName": "MyApp"
    }
  ]
}
```

**`build --json` response:**
```json
{
  "appName": "MyApp",
  "appVersion": "1.0",
  "bundleIdentifier": "com.example.MyApp",
  "checksumFilePath": "/path/to/dist/MyApp-1.0.dmg.sha256",
  "dmgPath": "/path/to/dist/MyApp-1.0.dmg",
  "durationSeconds": 18.42,
  "encryptedAES256": false,
  "fileSizeBytes": 12345678,
  "fileSizeFormatted": "12.3 MB",
  "generatedActivationKey": null,
  "installMode": "wizard",
  "integrityVerified": true,
  "layoutApplied": false,
  "notarized": false,
  "packageSigned": false,
  "sha256": "e3b0c44298fc1c149afbf4c8996fb924...",
  "signingIdentity": null,
  "success": true,
  "volumeName": "MyApp"
}
```

---

## Architecture & Pipeline

Both the **GUI** (`InstallerViewModel`) and the **CLI** (`CLIRunner`) delegate to the exact same `nonisolated` services. There is **no** duplicated build logic.

```mermaid
flowchart LR
    A["AppEntryPoint (@main)"] -->|"no CLI flags"| B["InstallationsassistentApp (SwiftUI GUI)"]
    A -->|"CLI command / flags"| C["CLIRunner (Headless / JSON)"]
    B --> D["PipelineCoordinator"]
    C --> D
    D --> E["1. XcodeBuilder"]
    E --> F["2. AppRequirementsInspector (min macOS & permissions)"]
    F --> G["3. DMGCreator + SetupAppBuilder + DMGBackgroundRenderer"]
    G --> H["4. Temp DMG (UDRW)"]
    H --> I["5. Finder Layout (optional / --no-layout)"]
    I --> J["6. hdiutil convert (optional AES-256) + codesign"]
    J --> K["7. notarytool / stapler + hdiutil verify + DMGMetadataWriter + SHA-256"]
```

---

## Project Structure

```text
.
├── Installationsassistent.xcodeproj/
│   └── project.xcproj                  # Modern Xcode 27 project format (synced folder, no project.pbxproj)
├── Installationsassistent/
│   ├── InstallationsassistentApp.swift # @main AppEntryPoint (GUI vs. CLI) & SwiftUI scenes
│   ├── ContentView.swift               # Main view entry wrapper
│   ├── Info.plist                      # CFBundleLocalizations: de, en, fr, pl, ru
│   ├── Localizable.xcstrings           # Central string catalog (403 entries, all UI/log keys in 5 languages)
│   ├── InfoPlist.xcstrings             # Localized NSAppleEventsUsageDescription (3 entries, 5 languages)
│   ├── Assets.xcassets/                # AppIcon (16–1024 px) & color/asset resources
│   ├── Resources/
│   │   ├── Manual-de.json              # German user manual (8 chapters)
│   │   ├── Manual-en.json              # English user manual (8 chapters)
│   │   ├── Manual-fr.json              # French user manual (8 chapters)
│   │   ├── Manual-pl.json              # Polish user manual (8 chapters)
│   │   └── Manual-ru.json              # Russian user manual (8 chapters)
│   ├── Models/
│   │   ├── BuildStep.swift             # PipelinePhase, StepStatus, PipelineStepState, AssistantStep
│   │   ├── DMGConfiguration.swift      # DMGFormat, DMGBackgroundStyle, DMGConfiguration
│   │   ├── DMGMetadata.swift           # Copyright, publisher, website, INFO.txt & .metadata.plist
│   │   ├── DMGSecurityConfiguration.swift # AES-256 options, password strength & stdinPasswordData
│   │   ├── LogEntry.swift              # Structured pipeline log entries
│   │   ├── SetupInstallerConfiguration.swift # Setup app options, activation & key generator
│   │   └── XcodeProjectInfo.swift      # XcodeContainerKind, SchemeBuildMetadata, DMGBuildResult
│   ├── Services/
│   │   ├── AppRequirementsInspector.swift # Auto-detects min macOS version, usage descriptions & entitlements
│   │   ├── CLIRunner.swift             # Headless terminal mode, arg parser, JSON & termios prompt
│   │   ├── CodeSigningService.swift    # Keychain identities, setup app/DMG signing (no --deep) & notarization
│   │   ├── DebugLogger.swift           # Persistent async debug logger (mode 0600, 2 MB rotation, redaction)
│   │   ├── DMGBackgroundRenderer.swift # CoreGraphics DMG background image renderer
│   │   ├── DMGCreator.swift            # Staging, UDRW creation, Finder layout, conversion & verify
│   │   ├── DMGMetadataWriter.swift     # Extended attributes (xattr) & Finder comments
│   │   ├── PipelineCoordinator.swift   # 7-stage orchestration (GUI & CLI)
│   │   ├── SetupAppBuilder.swift       # Universal-Binary setup app, SHA-256 cache, PBKDF2 hashes & .lproj DBs
│   │   ├── SetupAppSourceTemplate.swift # Standalone SwiftUI setup app template (Liquid Glass + macOS 13.0+)
│   │   ├── ShellExecutor.swift         # Async Process wrapper (stdin, UTF-8 byte buffer, synced pipes)
│   │   ├── XcodeBuilder.swift          # xcodebuild wrapper
│   │   └── XcodeProjectAnalyzer.swift  # xcodebuild -list/-showBuildSettings analyzer
│   ├── Utilities/
│   │   ├── AppInfo.swift               # App metadata, HelpLanguage, HelpTopic & CLI path helper
│   │   ├── AppLocalization.swift       # AppLanguage (de/en/fr/pl/ru) & L10n (.lproj lookup)
│   │   ├── FileSizeFormatter.swift     # Byte formatting & SHA-256 calculation
│   │   └── UTType+Xcode.swift          # UTTypes for .xcodeproj / .xcworkspace
│   ├── ViewModels/
│   │   └── InstallerViewModel.swift    # Central GUI state & pipeline integration
│   └── Views/
│       ├── MainView.swift              # 4-step shell with clipped step container & opaque-backed chrome
│       ├── AboutView.swift             # Floating About window (.windowLevel(.floating))
│       ├── HelpWindowView.swift        # JSON-backed 5-language manual + Markdown export
│       ├── Components/                 # AppMenuCommands, LogDrawerView (filter, search, export), SectionCard (+ FlowRow), StepIndicatorBar
│       └── Steps/                      # ProjectSelection, Configuration, DMGPreviewCard, SetupPreviewSheet, ProgressPipeline, Completion
├── AGENTS.md                           # Concise rules & invariants for AI coding agents
├── UPDATE.md                           # Detailed changelog of recent updates (English)
└── README.md                           # This documentation
```

---

## Localization Databases (5 Languages)

All user-facing copy lives in Xcode String Catalogs and structured JSON files — **no** scattered inline translations for `fr`, `pl`, or `ru`:

1. **`Localizable.xcstrings`**: `sourceLanguage: "en"`, **403 entries** (`de`, `en`, `fr`, `pl`, `ru`; all `L10n` keys translated across all 5 languages, alongside language-neutral tokens like `OK`, `SHA-256`, `.dmg`). Accessed via `L10n.s(_:fallback:)`, `L10n.s(_:in:fallback:)`, `L10n.f(_:_:)`, and compatibility helper `L10n.t(_:_:)`.
2. **`InfoPlist.xcstrings`**: **3 entries** for localized system permission descriptions (`NSAppleEventsUsageDescription`) across all 5 languages.
3. **`Resources/Manual-{de,en,fr,pl,ru}.json`**: Shared schema with `language`, `title`, `subtitle`, and `topics` (8 chapters: `gettingStarted`, `setupWizard`, `adminAndActivation`, `dmgAndLayout`, `metadata`, `security`, `shortcuts`, `troubleshooting`) plus block types `step`, `bullet`, `keyValue`, `code`, and `note`.
4. **Embedded Setup App Localizations**: [`SetupAppBuilder.copyLocalizationDatabases`](./Installationsassistent/Services/SetupAppBuilder.swift) copies all compiled `.lproj/Localizable.strings` bundles from `Bundle.main` directly into `<Setup>.app/Contents/Resources/`. `SetupL10n` inside `SetupAppSourceTemplate.swift` resolves them automatically at runtime based on macOS system language.

---

## Security Architecture & Invariants

| Invariant | Implementation |
| :--- | :--- |
| **No macOS Admin / Apple ID Password Fields** | Admin authentication uses only the native macOS dialog (`osascript ... with administrator privileges`). Notarization uses `xcrun notarytool --keychain-profile <profile>`. |
| **No AES-256 Password in CLI Args / Logs** | GUI and CLI pass passwords null-terminated over `stdin` (`hdiutil -stdinpass`). CLI accepts only `--aes-password-stdin`, `--aes-password-env`, or `--aes-password-prompt` (`termios`, echo off). |
| **No Plaintext Product Keys in DMG** | 32-byte random salt + PBKDF2-HMAC-SHA256 (100,000 iterations) + constant-time comparison. Optional local receipt: HKDF-SHA256 + AES-256-GCM in `~/Library/Application Support/<BundleID>/activation.enc` (POSIX `0600`). |
| **No `--deep` Signing & No TCC/SIP Bypass** | `codesign` never uses `--deep` on the generated setup app (preserving embedded signed target apps). Detected permissions only apply safe POSIX bits (`+x`, `u+rwX,go+rX`), `lsregister -f`, and user-consent System Settings deep links — never modifying TCC databases or target app signatures. |
| **Post-Signing Integrity & Checksums** | Final DMG `fileSize`, `sha256`, and `.sha256` sidecar are computed **after** optional DMG signing and notarization/stapling, followed by `hdiutil verify`. |
| **Fail-Fast Validation** | Passing `--notarize-profile` without `--sign-identity`, invalid CLI flags, or `--aes256` without a password source exits immediately with code `2` before running `xcodebuild`. |

---

## AI Agent Reference (Repository Contract)

> This section is structured for autonomous AI coding agents working in this repository. See also [AGENTS.md](./AGENTS.md).

### Key Facts & Constraints
- **Xcode Project Format**: `Installationsassistent.xcodeproj/project.xcproj` (modern JSON-with-comments synced folder format — **no `project.pbxproj`**). Files added under `Installationsassistent/` are automatically included in the target. Do **not** hand-edit `project.xcproj` unless strictly required.
- **Actor Isolation**: `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` and `SWIFT_APPROACHABLE_CONCURRENCY = YES`. Mark all models, services, CLI types, and localization helpers outside the UI as `nonisolated` (and `Sendable` where passed across concurrency boundaries).
- **String Catalog Symbols**: Keep `STRING_CATALOG_GENERATE_SYMBOLS = NO` in target build settings. All strings are accessed dynamically via `L10n` / `SetupL10n`, and several catalog keys collide if normalized into Swift symbols.
- **CLI Concurrency Rule**: Never block the main thread with a `DispatchSemaphore` in `AppEntryPoint.main()`. Always use `Task { let code = await CLIRunner.run(...); DebugLogger.shared.flush(); exit(code) }; dispatchMain()` so `MainActor.run` inside `SetupAppBuilder` executes without deadlocking and async logs flush cleanly.
- **Optional Enum Disambiguation**: When assigning `.none` to `Optional<DMGBackgroundStyle>`, write `DMGBackgroundStyle.none` explicitly.
- **Localization Workflow**:
  1. Never hardcode single-language user-facing strings; use `L10n.s(...)` / `L10n.f(...)` (matching keys in `Installationsassistent/Localizable.xcstrings`).
  2. Cast `Int32` values (such as `exitCode`) and integer counts to `Int64(...)` when formatting `%lld` placeholders.
  3. Provide all **5 languages** (`de`, `en`, `fr`, `pl`, `ru`) in `Localizable.xcstrings` and/or `Resources/Manual-*.json` when adding strings.
- **Generated Setup App (`SetupAppSourceTemplate.swift`)**:
  - Must remain compatible with **macOS 13.0+** (`#available(macOS 26.0, *)` guards all Liquid Glass APIs).
  - Never raise the setup binary's compile target above `13.0` — enforce target app `minimumMacOSVersion` at runtime via `SetupSystemCheck.isCompatible`.
  - Keep `SetupL10n` safe when run standalone without `.lproj` files during `swiftc` smoke tests.

### Standard Verification Commands

```sh
# 1. Build the Xcode target (expect 0 errors, 0 Swift warnings)
xcodebuild -project Installationsassistent.xcodeproj -scheme Installationsassistent -configuration Debug build

# 2. Verify CLI smoke tests
BIN="<path-to>/Installationsassistent.app/Contents/MacOS/Installationsassistent"
"$BIN" version
"$BIN" --help
"$BIN" identities --json
"$BIN" keygen --count 3 --json
"$BIN" analyze Installationsassistent.xcodeproj --json
"$BIN" build Installationsassistent.xcodeproj --notarize-profile my-profile # expect EXIT=2
"$BIN" analyze --invalid-option                                           # expect EXIT=2
"$BIN" build Installationsassistent.xcodeproj --aes256 </dev/null         # expect EXIT=2

# 3. Verify all 5 .lproj bundles & manuals exist inside the built app
ls "<path-to>/Installationsassistent.app/Contents/Resources"

# 4. Standalone compile test of SetupAppSourceTemplate.swift for macOS 13.0 (arm64/x86_64) & 26.0
# Extract the template string literal to /tmp/main.swift and compile with:
# swiftc -O -target arm64-apple-macosx13.0 -o /tmp/setup_arm13 /tmp/main.swift
# swiftc -O -target x86_64-apple-macosx13.0 -o /tmp/setup_x86_13 /tmp/main.swift
# swiftc -O -target arm64-apple-macosx26.0 -o /tmp/setup_arm26 /tmp/main.swift
```

---

## Author, Contact & Copyright

- **Author:** Kevin Schnell
- **Contact:** [kevin_schnell@icloud.com](mailto:kevin_schnell@icloud.com)
- **Copyright:** © 2026 Kevin Schnell

> Note: This repository does not currently include an open-source `LICENSE` file. All rights remain reserved by the author unless explicitly stated otherwise.
