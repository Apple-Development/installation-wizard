# AGENTS.md

Concise repository instructions for AI coding agents working on `Installationsassistent`.
Full documentation: [README.md](./README.md). Recent changes: [UPDATE.md](./UPDATE.md).

## Architecture Overview
- Single native macOS binary supporting both **SwiftUI GUI** and **Headless Terminal CLI**:
  - Entry point: `Installationsassistent/InstallationsassistentApp.swift` (`@main enum AppEntryPoint`).
  - CLI runner: `Installationsassistent/Services/CLIRunner.swift` (`analyze`, `build`, `keygen`, `identities`, `version`, `help`, `--json`, `--debug`).
  - Shared build pipeline: `Installationsassistent/Services/PipelineCoordinator.swift` (7 stages; supports `skipFinderLayout: Bool`).
  - App requirements inspector: `Installationsassistent/Services/AppRequirementsInspector.swift` (auto-detects `LSMinimumSystemVersion` / `MACOSX_DEPLOYMENT_TARGET`, `NS*UsageDescription` keys, and `codesign` entitlements).
  - Code signing & notarization: `Installationsassistent/Services/CodeSigningService.swift` (Keychain identity listing, hardened-runtime `codesign` without `--deep`, DMG signing, `xcrun notarytool --keychain-profile` + `stapler`).
  - Persistent rotating debug logger: `Installationsassistent/Services/DebugLogger.swift` (`~/Library/Logs/Installationsassistent/debug.log`, mode `0600`, 2 MB rotation, async serial queue + secret redaction).
  - Setup app builder: `Installationsassistent/Services/SetupAppBuilder.swift` (Universal Binary `arm64` + `x86_64` via `lipo` with host fallback + SHA-256 binary cache in `~/Library/Caches/Installationsassistent/SetupInstallerCache/`).
  - Embedded setup app source template: `Installationsassistent/Services/SetupAppSourceTemplate.swift`.
  - 5-language databases (`de`, `en`, `fr`, `pl`, `ru`): `Localizable.xcstrings` (403 keys), `InfoPlist.xcstrings` (3 keys), `Resources/Manual-{de,en,fr,pl,ru}.json`.

## Hard Rules & Invariants
1. **Xcode 27 project format**: Project uses `Installationsassistent.xcodeproj/project.xcproj` with synced folders (`Installationsassistent/`). There is **no** `project.pbxproj`. Do not manually edit `project.xcproj` while Xcode is open unless required.
2. **Swift concurrency**: `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` is enabled project-wide. Mark models, services, CLI structs, caches, and background helpers (including `ensureBundlePermissionsAndRegister` inside `SetupController`) as `nonisolated` (and `Sendable` where crossing isolation boundaries).
3. **Never deadlock `MainActor` in CLI mode**: Always dispatch async CLI work using `Task { let code = await CLIRunner.run(...); DebugLogger.shared.flush(); exit(code) }; dispatchMain()`. Never use `DispatchSemaphore` on the main thread.
4. **Security invariants (non-negotiable)**:
   - Never add a custom macOS admin password field or Apple ID password field in SwiftUI; rely on `osascript ... with administrator privileges` and `xcrun notarytool --keychain-profile <profile>`.
   - Never accept or log raw AES-256 DMG passwords on CLI flags; use `hdiutil -stdinpass` (`--aes-password-stdin`, `--aes-password-env`, or `termios` `--aes-password-prompt`).
   - Never write plaintext product activation keys into a DMG or logs; hash with 32-byte salt + PBKDF2-HMAC-SHA256 (100,000 iterations) and compare in constant time.
   - Never pass `--deep` to `codesign` (ad-hoc or Developer ID) on the generated setup app (would disturb an embedded signed target app).
   - Never bypass macOS TCC/SIP or modify the target app's `Info.plist`/signed bytes. Only apply safe POSIX bits (`+x`, `u+rwX,go+rX`), propagate `NS*UsageDescription` into the **setup app's** `Info.plist`, register with `lsregister -f`, and link to System Settings privacy panes for user consent.
   - Compute final DMG `fileSize`, `sha256`, and `.sha256` sidecar **after** optional DMG signing and notarization/stapling.
5. **Compatibility & Layout**:
   - Guard all Apple Liquid Glass APIs in `SetupAppSourceTemplate.swift` with `#available(macOS 26.0, *)`.
   - Keep `SetupAppBuilder`'s `swiftc -target` at `13.0` (`LSMinimumSystemVersion` floor is `13.0`) so older Macs can open the wizard and reuse the cached Universal Binary; enforce target app `minimumMacOSVersion` at runtime via `SetupSystemCheck.isCompatible`.
   - Always qualify `DMGBackgroundStyle.none` when assigning to `Optional<DMGBackgroundStyle>`.
   - Keep `MainView` window sizing safe (`defaultSize` `960×700`, `minWidth: 840, minHeight: 620`), content `ZStack` `.clipped()`, opaque-backed header/footer chrome with `.fixedSize(horizontal: false, vertical: true)` + `.layoutPriority(2)`, uniform `.controlSize(.large)` footer buttons, and scrollable columns in `ConfigurationView` (`.scrollBounceBehavior(.basedOnSize)`).
6. **Localization**:
   - Keep `STRING_CATALOG_GENERATE_SYMBOLS = NO` (dynamic `L10n` lookups; colliding keys exist).
   - Provide all 5 languages (`de`, `en`, `fr`, `pl`, `ru`) for any new key in `Localizable.xcstrings` or `Resources/Manual-*.json`.
   - Cast `Int32` values (e.g. `exitCode`) and integer counts to `Int64` when passing to `%lld` format strings.
   - Use `L10n.s(...)` / `L10n.f(...)` (avoid introducing new inline 2-language strings).
7. **Preserved branding**: Keep `© 2026 Kevin Schnell` / `kevin_schnell@icloud.com`, `AboutView` `.windowLevel(.floating)`, and clickable footer link intact.

## Verification Checklist
1. Build target `Installationsassistent` with **0 errors and 0 Swift warnings**.
2. Confirm `Contents/Resources/` contains `de.lproj`, `en.lproj`, `fr.lproj`, `pl.lproj`, `ru.lproj` (`Localizable.strings` + `InfoPlist.strings`) and `Manual-{de,en,fr,pl,ru}.json`.
3. Run CLI smoke tests: `version`, `--help`, `identities [--json]`, `keygen --count 3 --json`, `analyze Installationsassistent.xcodeproj --json`, `build Installationsassistent.xcodeproj --notarize-profile my-profile` (`EXIT=2`), `analyze --invalid-option` (`EXIT=2`), `build Installationsassistent.xcodeproj --aes256` without password source on non-TTY (`EXIT=2`).
4. When modifying `SetupAppSourceTemplate.swift`, compile-test the extracted template (as `main.swift`, without `-parse-as-library`) with `swiftc -O` for `arm64-apple-macosx13.0`, `x86_64-apple-macosx13.0`, and `arm64-apple-macosx26.0`.
