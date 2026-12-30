# AGENTS.md

Concise repository instructions for AI coding agents working on `Installationsassistent`.
Full documentation: [README.md](./README.md).

## Architecture Overview
- Single native macOS binary supporting both **SwiftUI GUI** and **Headless Terminal CLI**:
  - Entry point: `Installationsassistent/InstallationsassistentApp.swift` (`@main enum AppEntryPoint`).
  - CLI runner: `Installationsassistent/Services/CLIRunner.swift` (`analyze`, `build`, `keygen`, `version`, `help`, `--json`).
  - Shared build pipeline: `Installationsassistent/Services/PipelineCoordinator.swift` (7 stages; supports `skipFinderLayout: Bool`).
  - Embedded setup app source template: `Installationsassistent/Services/SetupAppSourceTemplate.swift`.
  - 5-language databases (`de`, `en`, `fr`, `pl`, `ru`): `Localizable.xcstrings`, `InfoPlist.xcstrings`, `Resources/Manual-{de,en,fr,pl,ru}.json`.

## Hard Rules & Invariants
1. **Xcode 27 project format**: Project uses `Installationsassistent.xcodeproj/project.xcproj` with synced folders (`Installationsassistent/`). There is **no** `project.pbxproj`. Do not manually edit `project.xcproj` while Xcode is open unless required.
2. **Swift concurrency**: `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` is enabled project-wide. Mark models, services, CLI structs, and caches that do not require UI access as `nonisolated` (and `Sendable`).
3. **Never deadlock `MainActor` in CLI mode**: Always dispatch async CLI work using `Task { let code = await CLIRunner.run(...); exit(code) }; dispatchMain()`. Never use `DispatchSemaphore` on the main thread.
4. **Security invariants (non-negotiable)**:
   - Never add a custom macOS admin password field in SwiftUI; always rely on `osascript ... with administrator privileges`.
   - Never accept or log raw AES-256 DMG passwords on CLI flags; use `hdiutil -stdinpass` (`--aes-password-stdin`, `--aes-password-env`, or `termios` `--aes-password-prompt`).
   - Never write plaintext product activation keys into a DMG or logs; hash with 32-byte salt + PBKDF2-HMAC-SHA256 (100,000 iterations) and compare in constant time.
5. **Compatibility**:
   - Guard all Apple Liquid Glass APIs in `SetupAppSourceTemplate.swift` with `#available(macOS 26.0, *)`.
   - Preserve macOS 13.0+ fallback support (`LSMinimumSystemVersion` floor is `13.0`).
   - Always qualify `DMGBackgroundStyle.none` when assigning to `Optional<DMGBackgroundStyle>`.
6. **Localization**:
   - Keep `STRING_CATALOG_GENERATE_SYMBOLS = NO` (dynamic `L10n` lookups; colliding keys exist).
   - Provide all 5 languages (`de`, `en`, `fr`, `pl`, `ru`) for any new key in `Localizable.xcstrings` or `Resources/Manual-*.json`.
   - Cast `Int32` values (e.g. `exitCode`) to `Int64` when passing to `%lld` format strings.
   - Use `L10n.s(...)` / `L10n.f(...)` (avoid introducing new inline 2-language strings).
7. **Preserved branding**: Keep `© 2026 Kevin Schnell` / `kevin_schnell@icloud.com`, `AboutView` `.windowLevel(.floating)`, and clickable footer link intact.

## Verification Checklist
1. Build target `Installationsassistent` with **0 errors and 0 warnings**.
2. Confirm `Contents/Resources/` contains `de.lproj`, `en.lproj`, `fr.lproj`, `pl.lproj`, `ru.lproj` (`Localizable.strings` + `InfoPlist.strings`) and `Manual-{de,en,fr,pl,ru}.json`.
3. Run CLI smoke tests: `version`, `--help`, `keygen --count 3 --json`, `analyze Installationsassistent.xcodeproj --json`, invalid option (`EXIT=2`), `--aes256` without password source on non-TTY (`EXIT=2`).
4. When modifying `SetupAppSourceTemplate.swift`, compile-test the extracted template with `swiftc -O` for both `arm64-apple-macosx13.0` and `arm64-apple-macosx26.0`.
