# Updates

All notable updates and improvements made to **Installationsassistent**.

## Unreleased — App Requirements Auto-Detection & macOS Compatibility Guard

### Auto-Detection of Required App Permissions
- Added [`AppRequirementsInspector.swift`](Installationsassistent/Services/AppRequirementsInspector.swift) (`nonisolated`, `Sendable`) to inspect built `.app` bundles during Stage 2 (`locateApp`) of the build pipeline:
  - Reads all `NS*UsageDescription` keys from `Contents/Info.plist`.
  - Reads embedded code-signing entitlements safely via `/usr/bin/codesign -d --entitlements - --xml <appURL>` (gracefully skips unsigned apps).
  - Maps detected usage descriptions and entitlements (Camera, Microphone, Automation, Accessibility, Screen Recording, Location Services, Contacts, Calendars, Reminders, Photos, Bluetooth, Local Network, Speech Recognition, Files & Folders, Full Disk Access, and USB Devices) to deduplicated, localized permission entries with SF Symbols and macOS System Settings deep links.
- Updated [`PipelineCoordinator.swift`](Installationsassistent/Services/PipelineCoordinator.swift) and [`DMGCreator.swift`](Installationsassistent/Services/DMGCreator.swift) to log detected permissions during the build and forward the inspection report to the setup app builder.
- Updated [`SetupAppBuilder.swift`](Installationsassistent/Services/SetupAppBuilder.swift) to:
  - Always include `NSAppleEventsUsageDescription` in the generated setup app's `Info.plist`.
  - Propagate additional `NS*UsageDescription` entries from the target app without overwriting existing setup app keys.
  - Embed the detected `requiredPermissions` list in `setup-config.json`.
- Updated [`SetupAppSourceTemplate.swift`](Installationsassistent/Services/SetupAppSourceTemplate.swift) to:
  - Apply safe POSIX permissions after installation (`+x` on non-executable regular files in `Contents/MacOS`, `Contents/Helpers`, and `Contents/Library/LoginItems`, plus `u+rwX,go+rX` in privileged installs) without modifying code signatures or the target app's `Info.plist`.
  - Register the installed app bundle with Launch Services (`lsregister -f`).
  - Show a compact detected-permissions summary capsule (with tooltip) on the Welcome screen.
  - Display a **Required Permissions** card with 1-click **Open Settings** buttons (`x-apple.systempreferences:com.apple.preference.security?Privacy_*`) on the Finished screen when user-consent permissions are detected.
  - Never bypass macOS TCC, Gatekeeper, or SIP.

### Auto-Detection & Pre-Install Check for Minimum macOS Version
- `AppRequirementsInspector` automatically resolves the target app's minimum macOS version from `Contents/Info.plist` (`LSMinimumSystemVersion`), falling back to the project's `MACOSX_DEPLOYMENT_TARGET` when absent.
- The generated setup binary continues to compile with a `macOS 13.0` deployment target so older Macs can still launch the wizard cleanly, reuse the cached Universal Binary, and display a clear incompatibility warning instead of failing silently.
- Added runtime version verification (`SetupSystemCheck.isCompatible(minimumVersion:)` via `ProcessInfo.isOperatingSystemAtLeast`) in [`SetupAppSourceTemplate.swift`](Installationsassistent/Services/SetupAppSourceTemplate.swift):
  - Displays a **System Requirements** row in the Welcome info card with a green `Compatible` badge or red warning state.
  - Shows a warning banner listing both required and installed macOS versions together with an **Open Software Update** button (`x-apple.systempreferences:com.apple.Software-Update-Settings.extension`) when the Mac does not meet the minimum version.
  - Disables the **Continue** button on the Welcome screen and enforces a defense-in-depth guard inside `goNext()` and `startInstallation()`.
- Preserved backwards compatibility for older `setup-config.json` payloads via `decodeIfPresent`.

### Localization (5 Languages)
- Added 28 new keys across all 5 supported languages (`de`, `en`, `fr`, `pl`, `ru`) in [`Localizable.xcstrings`](Installationsassistent/Localizable.xcstrings) (403 total keys), covering permission titles, inspector logs, macOS compatibility warnings, and System Settings deep-link actions.
- Cast integer counts passed to `%lld` format specifiers explicitly to `Int64`.

---

## Previous Updates

### Package Signing & Notarization
- Added Developer ID code-signing support for the generated setup app (without `--deep` to avoid disturbing embedded signed target apps) and the final `.dmg`.
- Added optional Apple notarization and stapling via `xcrun notarytool --keychain-profile <profile>` and `xcrun stapler staple`.
- Ensured final DMG `fileSize`, `sha256`, and `.sha256` sidecar files are computed **after** signing and notarization/stapling.
- Added fail-fast CLI validation so passing `--notarize-profile` without `--sign-identity` exits immediately with code `2` before running `xcodebuild`.
- Added `identities [--json]` CLI subcommand and GUI signing identity selector backed by Keychain lookup.

### UI/UX Polish & Layout Bug Fixes
- Refined layout and visual hierarchy across `MainView`, `StepIndicatorBar`, `SectionCard`, `ProjectSelectionView`, `ConfigurationView`, `DMGPreviewCard`, `ProgressPipelineView`, `CompletionView`, `LogDrawerView`, `AboutView`, and `HelpWindowView`.
- Verified real Light and Dark Mode snapshots via Xcode `RenderPreview` and fixed:
  - `StepIndicatorBar` step label truncation using `.fixedSize(horizontal: true, vertical: true)` and `.layoutPriority(1)`.
  - `ProjectSelectionView` vertical clipping of the *Recently Used* list by tightening drop-zone spacing.
  - `AboutView` single-line truncated description and badges using `.fixedSize(horizontal: false, vertical: true)` and a new `FlowRow: Layout`.
  - Segmented filter picker width in `LogDrawerView` (`maxWidth: 380`).
  - Replaced `HierarchicalShapeStyle.opacity` errors with `Color.primary` / `Color.secondary` in `StepIndicatorBar`.

### Security, Debugging & Universal Binary Infrastructure
- Added persistent rotating debug logger (`~/Library/Logs/Installationsassistent/debug.log`, mode `0600`, 2 MB rotation, async serial queue with secret redaction) and `--debug` CLI flag.
- Compiled generated setup apps as **Universal Binaries** (`arm64` + `x86_64` via `lipo`) with host-architecture fallback and SHA-256 caching in `~/Library/Caches/Installationsassistent/SetupInstallerCache/`.
- Preserved security invariants: no custom admin or Apple ID password fields, no raw AES-256 passwords via CLI flags (`hdiutil -stdinpass` only), and PBKDF2-HMAC-SHA256 (100,000 iterations) with constant-time comparison for product activation keys.
