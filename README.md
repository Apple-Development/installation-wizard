# Installationsassistent

![Platform: macOS](https://img.shields.io/badge/platform-macOS-000000?logo=apple)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI%20%2B%20Liquid%20Glass-0A84FF)
![CLI](https://img.shields.io/badge/CLI-Headless%20%26%20JSON-34C759)
![Languages](https://img.shields.io/badge/i18n-DE%20%7C%20EN%20%7C%20FR%20%7C%20PL%20%7C%20RU-5856D6)
![Encryption](https://img.shields.io/badge/security-AES--256%20%26%20PBKDF2--SHA256-FF9500)

Nativer macOS-**Build- und DMG-Installationspaket-Generator** (SwiftUI-GUI + vollwertiges Headless-Terminal-CLI in einer einzigen Binary). Er verwandelt ein `.xcodeproj`- oder `.xcworkspace`-Projekt vollautomatisch in ein signier-/prüfbares, optional **AES-256-verschlüsseltes `.dmg`-Image** – wahlweise im klassischen Drag-&-Drop-Modus oder mit einer **eigenständig kompilierten nativen macOS-Setup-App** (inklusive Willkommen, README, Lizenzakzeptanz, optionaler Produktaktivierung, Mac-Admin-Authentifizierung und Apple Liquid Glass ab macOS 26.0 mit Fallback ab macOS 13.0).

---

## Inhaltsverzeichnis

- [Features](#features)
- [Voraussetzungen](#voraussetzungen)
- [Schnellstart (GUI & Build)](#schnellstart-gui--build)
- [Terminal / CLI-Referenz](#terminal--cli-referenz)
- [Architektur & Pipeline](#architektur--pipeline)
- [Projektstruktur](#projektstruktur)
- [Sprachdatenbanken (5 Sprachen)](#sprachdatenbanken-5-sprachen)
- [Sicherheitsarchitektur & Invarianten](#sicherheitsarchitektur--invarianten)
- [AI-Agent-Referenz (Repository Contract)](#ai-agent-referenz-repository-contract)
- [Autor, Kontakt & Urheberrecht](#autor-kontakt--urheberrecht)

---

## Features

| Bereich | Funktionsumfang |
| :--- | :--- |
| **GUI-Assistent (4 Schritte)** | Projekt wählen (Drag & Drop / `⌘O`) → Optionen & Live-Vorschau konfigurieren → 7-stufige Build-Pipeline mit Live-Log → Fertigstellung mit SHA-256 & Finder-Sprung. |
| **Eigenständige Setup-App** | Kompiliert `<App> installieren.app` direkt ins DMG (Willkommen, README, optionale Lizenz, optionale Aktivierung, Fortschrittsbalken, „App jetzt öffnen“). |
| **Apple Liquid Glass & Kompatibilität** | Automatisch aktiv ab `macOS 26.0` (`#available(macOS 26.0, *)`), sauberer Material-/Rahmen-Fallback auf `macOS 13.0–25.x`. Zielplattform wird dynamisch aus `LSMinimumSystemVersion` übernommen (Untergrenze `13.0`). |
| **Mac-Admin-Authentifizierung** | Ein einziger nativer macOS-Systemdialog (Passwort / PIN / Touch ID) via `osascript ... with administrator privileges` unmittelbar vor dem Kopieren. Niemals eigene Passwortfelder in SwiftUI. |
| **Produktaktivierung (optional)** | `XXXX-XXXX-XXXX-XXXX`-Generator (`SecRandomCopyBytes`), 32-Byte-Zufalls-Salt + **PBKDF2-HMAC-SHA256** (100.000 Iterationen), Constant-Time-Vergleich, keine Klartextschlüssel im DMG. Optionale verschlüsselte Quittung (`HKDF-SHA256` + `AES-256-GCM`, Modus `0600`). |
| **DMG-Design & Layout** | Themen: *Minimal Hell*, *Minimal Dunkel*, *Dezentes Blau*, *Kein Hintergrund*. Formate: `UDZO` (zlib), `ULFO` (LZFSE), `UDBZ` (bzip2). Optionale Kombi-Variante (Setup-App + klassisches Drag & Drop). |
| **Metadaten & Copyright** | Automatisches Auslesen aus Xcode (`NSHumanReadableCopyright`, `ORGANIZATIONNAME`, Version, Build, Bundle-ID). Schreibt erweiterte macOS-Attribute, versteckte `.metadata.plist`, optionale `INFO.txt` und Copyright-Fußzeile im Hintergrundbild. |
| **Verschlüsselung & Integrität** | Optionale **AES-256-Verschlüsselung** (`hdiutil -stdinpass`), `hdiutil verify`, schreibgeschütztes Zielimage und optionale `.sha256`-Sidecar-Datei. |
| **Mehrsprachigkeit (5 Sprachen)** | Deutsch (`de`), Englisch (`en`), Französisch (`fr`), Polnisch (`pl`), Russisch (`ru`) über `.xcstrings` und JSON-Handbuchdatenbanken; automatische macOS-Systemspracherkennung. |
| **Terminal / CLI-Modus** | Headless-Steuerung in derselben Binary (`analyze`, `build`, `keygen`, `version`, `help`), inklusive `--json`-Ausgabe, `--no-layout` für CI/SSH und sicherer Passwortübergabe. |
| **Integriertes Handbuch & About** | 8-kapiteliges Benutzerhandbuch in allen 5 Sprachen (inkl. Markdown-Export), About-Fenster (`.windowLevel(.floating)`) und direkter CLI-Befehl-Kopierbutton im Hilfe-Menü. |

---

## Voraussetzungen

- **macOS** mit installiertem **Xcode** und **Command Line Tools**:
  - `/usr/bin/xcodebuild`
  - `/usr/bin/swiftc`
  - `/usr/bin/hdiutil`
  - `/usr/bin/ditto` (von generierten Setup-Apps genutzt)
  - `/usr/bin/osascript` (für optionales Finder-Layout und native Admin-Authentifizierung)
- Ein gültiges macOS-Application-Scheme im zu verpackenden Zielprojekt.
- Optional für Finder-Icon-Positionierung: Automatisierungs-Berechtigung unter *Systemeinstellungen → Datenschutz & Sicherheit → Automation → Finder*. (Ohne Berechtigung oder mit `--no-layout` entsteht dennoch ein gültiges DMG.)

**Aktuelle Projekt-Metadaten:**
- Bundle-ID: `com.xeonios-studio.Installationsassistent`
- Version / Build: `1.00` (`R0001`)
- Host-Target im Projekt: `MACOSX_DEPLOYMENT_TARGET = 27.3` (generierte Setup-Apps unterstützen `macOS 13.0+`)
- Sandbox: `ENABLE_APP_SANDBOX = NO` (erforderlich für `xcodebuild`, `swiftc`, `hdiutil` und Finder-Automation)

---

## Schnellstart (GUI & Build)

### In Xcode bauen & starten

1. `Installationsassistent.xcodeproj` in Xcode öffnen.
2. Scheme **`Installationsassistent`** auswählen.
3. Build & Run (`⌘R`).

### Per Kommandozeile bauen

```sh
xcodebuild \
  -project Installationsassistent.xcodeproj \
  -scheme Installationsassistent \
  -configuration Release \
  -derivedDataPath ./build \
  build
```

Die fertige App liegt anschließend unter:
`./build/Build/Products/Release/Installationsassistent.app`

### Wichtige Tastaturkürzel (GUI)

| Shortcut | Aktion |
| :--- | :--- |
| `⌘O` | Xcode-Projekt oder Workspace öffnen |
| `⌘↩` | Build & DMG erstellen (in den Optionen) |
| `⌘?` | Benutzerhandbuch & Hilfe öffnen |
| `⌘Q` | Installationsassistent beenden |

---

## Terminal / CLI-Referenz

Dieselbe Binary fungiert als **GUI** (ohne CLI-Befehl) oder als **Headless-CLI** (bei expliziten Unterbefehlen/Flags). Es wird dabei kein AppKit-/WindowServer-Kontext gestartet (`Task` + `dispatchMain()`).

```sh
CLI="/Applications/Installationsassistent.app/Contents/MacOS/Installationsassistent"
# Tipp: Im GUI-Menü „Hilfe → CLI-Befehl kopieren“ liefert den exakten Pfad.
```

### Unterbefehle

| Befehl | Aliase | Beschreibung |
| :--- | :--- | :--- |
| `analyze <project> [--json]` | `--analyze` | Analysiert `.xcodeproj` / `.xcworkspace` und zeigt Schemes, Versionen, Bundle-IDs & Deployment-Targets. |
| `build <project> [options]` | `--build`, `-p <project>` | Führt die komplette 7-stufige Build- & DMG-Pipeline headless aus. |
| `keygen [--count N] [--json]` | `--generate-key` | Erzeugt `N` kryptografisch zufällige Produktschlüssel (`1–100`) im Format `XXXX-XXXX-XXXX-XXXX`. |
| `version` | `--version`, `-v` | Gibt Name, Version, Build und Copyright aus. |
| `help` | `--help`, `-h` | Zeigt die vollständige Hilfe im Terminal. |

### Exit-Codes

| Code | Bedeutung |
| :---: | :--- |
| `0` | Erfolg |
| `1` | Laufzeitfehler (Build, Analyse, `hdiutil`, Dateisystem) |
| `2` | Nutzungs-/Validierungsfehler (fehlende Argumente, ungültiges Flag, fehlende AES-Passwortquelle) |

### Alle `build`-Optionen

#### Build & DMG-Ausgabe
| Option | Standard | Beschreibung |
| :--- | :--- | :--- |
| `-p, --project <path>` | *(Pflicht)* | Pfad zu `.xcodeproj`, `.xcworkspace` oder Projektordner |
| `-s, --scheme <name>` | Standard-Scheme | Zu bauendes Xcode-Scheme |
| `-c, --configuration <name>` | `Release` | Build-Konfiguration (z. B. `Release`, `Debug`) |
| `-o, --output-dir <path>` | `~/Desktop` | Zielverzeichnis für die `.dmg`-Datei |
| `--name <filename>` | `<App>-<Version>` | Dateiname ohne `.dmg`-Endung |
| `--volume-name <name>` | `<App>` | Name des gemounteten DMG-Volumes |
| `--format <UDZO\|ULFO\|UDBZ>` | `UDZO` | Komprimierungsformat (`zlib`, `LZFSE`, `bzip2`) |
| `--theme <light\|dark\|blue\|none>` | `light` | DMG-Hintergrund- & Setup-App-Design |
| `--clean` | aus | Führt vor dem Build `clean` aus |
| `--skip-codesign` | aus | Code-Signierung überspringen (für lokale Test-Builds) |
| `--no-layout`, `--skip-finder-layout` | aus | Überspringt Finder-AppleScript (empfohlen für CI / SSH) |

#### Setup-Assistent, Admin-Auth & Produktaktivierung
| Option | Standard | Beschreibung |
| :--- | :--- | :--- |
| `--mode <wizard\|classic>` | `wizard` | Eigenständige Setup-App oder klassisches Drag & Drop |
| `--include-classic-fallback` | aus | Stellt zusätzlich App + `/Applications`-Link ins DMG |
| `--no-applications-link` | Link an | Verzichtet im `classic`-Modus auf `/Applications`-Symlink |
| `--install-dir <path>` | `/Applications` | Zielverzeichnis der Installation |
| `--no-launch-after-install` | an | Blendet „App jetzt öffnen“ nach Abschluss aus |
| `--no-license` | an | Überspringt den Lizenzschritt |
| `--license-title <text>` | lokalisiert | Eigener Titel für die Lizenzseite |
| `--license-file <path>` | Standardtext | UTF-8-Datei mit Lizenzbedingungen (aktiviert Lizenzschritt) |
| `--readme-file <path>` | Standardtext | UTF-8-Datei mit README-Inhalt |
| `--welcome <text>` | Standardtext | Eigener Begrüßungstext |
| `--admin-auth` / `--no-admin-auth` | `--admin-auth` | Nativer macOS-Admin-Dialog vor dem Kopieren |
| `--activation` | aus | Aktiviert PBKDF2-HMAC-SHA256-Produktaktivierung |
| `--activation-key <KEY>` | — | Fügt gültigen Produktschlüssel hinzu (wiederholbar) |
| `--activation-keys-file <path>` | — | Liest Schlüssel zeilenweise aus UTF-8-Datei |
| `--generate-activation-key` | aus | Erzeugt 1 Zufallsschlüssel (einmalig in Endausgabe/JSON) |
| `--activation-hint <text>` | leer | Optionaler Hinweis unter dem Eingabefeld |
| `--no-activation-receipt` | an | Speichert keine verschlüsselte `activation.enc`-Quittung |

#### Metadaten, Sicherheit & Ausgabe
| Option | Standard | Beschreibung |
| :--- | :--- | :--- |
| `--copyright <text>` | aus Projekt | Copyright-Hinweis |
| `--author <text>` | aus Projekt | Herausgeber / Autor |
| `--website <url>` | leer | Website-URL |
| `--summary <text>` | leer | Beschreibung / Finder-Kommentar (`⌘I`) |
| `--include-info-file` | aus | Legt sichtbare `INFO.txt` im DMG ab |
| `--no-bg-copyright` | an | Blendet Copyright-Zeile im Hintergrundbild aus |
| `--aes256` | aus | Aktiviert AES-256-Verschlüsselung |
| `--aes-password-stdin` | — | Liest Passwort sicher aus `stdin` (erste Zeile) |
| `--aes-password-env <VAR>` | — | Liest Passwort aus Umgebungsvariable `VAR` |
| `--aes-password-prompt` | — | Verdeckte interaktive Abfrage (2× Eingabe via `termios`) |
| `--no-verify` | an | Überspringt `hdiutil verify` |
| `--sha256-file` | aus | Erzeugt `<name>.dmg.sha256`-Prüfsummendatei |
| `-q, --quiet` | aus | Unterdrückt Fortschrittsausgaben |
| `-V, --verbose` | aus | Gibt alle `xcodebuild`-/`hdiutil`-Befehle und Logs aus |
| `--json` | aus | Strukturierte JSON-Antwort auf `stdout` (Logs auf `stderr`) |
| `--no-color` | auto (TTY) | Deaktiviert ANSI-Farben (respektiert auch `NO_COLOR`) |

### Beispiele & JSON-Schemas

```sh
# 1. Projekt analysieren (JSON)
"$CLI" analyze ./MyApp.xcodeproj --json

# 2. Release-DMG für CI/SSH bauen (ohne Finder-Automation, mit SHA-256-Datei)
"$CLI" build ./MyApp.xcodeproj -c Release -o ./dist --no-layout --sha256-file --json

# 3. AES-256-verschlüsseltes DMG (Passwort niemals als Argument übergeben!)
printf '%s\n' "$DMG_PASSWORD" | "$CLI" build ./MyApp.xcodeproj --aes-password-stdin --sha256-file

# 4. Produktaktivierung mit generiertem Einmalschlüssel
"$CLI" build ./MyApp.xcodeproj --generate-activation-key --no-layout --json

# 5. Zufällige Produktschlüssel erzeugen
"$CLI" keygen --count 3 --json
```

**`analyze --json` Antwort:**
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

**`build --json` Antwort:**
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
  "fileSizeFormatted": "12,3 MB",
  "generatedActivationKey": null,
  "installMode": "wizard",
  "integrityVerified": true,
  "layoutApplied": false,
  "sha256": "e3b0c44298fc1c149afbf4c8996fb924...",
  "success": true,
  "volumeName": "MyApp"
}
```

---

## Architektur & Pipeline

Sowohl die **GUI** (`InstallerViewModel`) als auch das **CLI** (`CLIRunner`) delegieren an dieselben `nonisolated`-Services. Es gibt **keine** duplizierte Build-Logik.

```mermaid
flowchart LR
    A["AppEntryPoint (@main)"] -->|"keine CLI-Flags"| B["InstallationsassistentApp (SwiftUI GUI)"]
    A -->|"CLI-Befehl / Flags"| C["CLIRunner (Headless / JSON)"]
    B --> D["PipelineCoordinator"]
    C --> D
    D --> E["1. XcodeBuilder"]
    E --> F["2. App-Bundle prüfen"]
    F --> G["3. DMGCreator + SetupAppBuilder + DMGBackgroundRenderer"]
    G --> H["4. Temp-DMG (UDRW)"]
    H --> I["5. Finder-Layout (optional / --no-layout)"]
    I --> J["6. hdiutil convert (optional AES-256)"]
    J --> K["7. hdiutil verify + DMGMetadataWriter + SHA-256"]
```

---

## Projektstruktur

```text
.
├── Installationsassistent.xcodeproj/
│   └── project.xcproj                  # Modernes Xcode-27-Projektformat (Synced Folder, kein project.pbxproj)
├── Installationsassistent/
│   ├── InstallationsassistentApp.swift # @main AppEntryPoint (GUI vs. CLI) & SwiftUI-Scenes
│   ├── ContentView.swift               # Einstieg der Hauptansicht
│   ├── Info.plist                      # CFBundleLocalizations: de, en, fr, pl, ru
│   ├── Localizable.xcstrings           # Zentrale Sprachdatenbank (310 vollständige 5-Sprachen-Einträge)
│   ├── InfoPlist.xcstrings             # Lokalisierte NSAppleEventsUsageDescription (5 Sprachen)
│   ├── Assets.xcassets/                # AppIcon (16–1024 px) & Farb-/Asset-Ressourcen
│   ├── Resources/
│   │   ├── Manual-de.json              # Benutzerhandbuch Deutsch (8 Kapitel)
│   │   ├── Manual-en.json              # Benutzerhandbuch Englisch (8 Kapitel)
│   │   ├── Manual-fr.json              # Benutzerhandbuch Französisch (8 Kapitel)
│   │   ├── Manual-pl.json              # Benutzerhandbuch Polnisch (8 Kapitel)
│   │   └── Manual-ru.json              # Benutzerhandbuch Russisch (8 Kapitel)
│   ├── Models/
│   │   ├── BuildStep.swift             # PipelinePhase, StepStatus, PipelineStepState, AssistantStep
│   │   ├── DMGConfiguration.swift      # DMGFormat, DMGBackgroundStyle, DMGConfiguration
│   │   ├── DMGMetadata.swift           # Copyright, Herausgeber, Website, INFO.txt & .metadata.plist
│   │   ├── DMGSecurityConfiguration.swift # AES-256-Optionen, Passwortstärke & stdinPasswordData
│   │   ├── LogEntry.swift              # Strukturierte Pipeline-Logeinträge
│   │   ├── SetupInstallerConfiguration.swift # Setup-App-Optionen, Aktivierung & Key-Generator
│   │   └── XcodeProjectInfo.swift      # XcodeContainerKind, SchemeBuildMetadata, DMGBuildResult
│   ├── Services/
│   │   ├── CLIRunner.swift             # Headless-Terminal-Modus, Argument-Parser, JSON & termios-Prompt
│   │   ├── DMGBackgroundRenderer.swift # CoreGraphics-Rendering des DMG-Hintergrundbilds
│   │   ├── DMGCreator.swift            # Staging, UDRW-Erzeugung, Finder-Layout, Konvertierung & Verify
│   │   ├── DMGMetadataWriter.swift     # Erweiterte Attribute (xattr) & Finder-Kommentare
│   │   ├── PipelineCoordinator.swift   # 7-stufige Orchestrierung (GUI & CLI)
│   │   ├── SetupAppBuilder.swift       # Kompiliert Setup-App, PBKDF2-Hashes & kopiert .lproj-DBs
│   │   ├── SetupAppSourceTemplate.swift # SwiftUI-Quelltemplate der autonomen Setup-App (Liquid Glass + 13.0+)
│   │   ├── ShellExecutor.swift         # Async Process-Wrapper (mit stdin-Unterstützung)
│   │   ├── XcodeBuilder.swift          # xcodebuild-Wrapper
│   │   └── XcodeProjectAnalyzer.swift  # xcodebuild -list/-showBuildSettings-Analyse
│   ├── Utilities/
│   │   ├── AppInfo.swift               # App-Metadaten, HelpLanguage, HelpTopic & CLI-Pfad-Helper
│   │   ├── AppLocalization.swift       # AppLanguage (de/en/fr/pl/ru) & L10n (.lproj-Lookup)
│   │   ├── FileSizeFormatter.swift     # Byte-Formatierung & SHA-256-Berechnung
│   │   └── UTType+Xcode.swift          # UTTypes für .xcodeproj / .xcworkspace
│   ├── ViewModels/
│   │   └── InstallerViewModel.swift    # Zentraler GUI-Zustand & Pipeline-Anbindung
│   └── Views/
│       ├── MainView.swift              # 4-Schritte-Shell
│       ├── AboutView.swift             # „Über“-Fenster (.windowLevel(.floating))
│       ├── HelpWindowView.swift        # JSON-gestütztes 5-Sprachen-Handbuch + Markdown-Export
│       ├── Components/                 # AppMenuCommands, LogDrawerView, SectionCard, StepIndicatorBar
│       └── Steps/                      # ProjectSelection, Configuration, DMGPreviewCard, SetupPreviewSheet, ProgressPipeline, Completion
├── AGENTS.md                           # Kompakte Arbeitsregeln für AI-Coding-Agenten
└── README.md                           # Diese Dokumentation
```

---

## Sprachdatenbanken (5 Sprachen)

Alle Texte liegen zentral in Xcode-String-Catalogs und strukturierten JSON-Dateien – **keine** verstreuten Inline-Übersetzungen für `fr`, `pl` oder `ru`:

1. **`Localizable.xcstrings`**: `sourceLanguage: "en"`, **310 vollständige 5-Sprachen-Einträge** (`de`, `en`, `fr`, `pl`, `ru`) plus auto-extrahierte Format-/Markenschlüssel (z. B. `OK`, `SHA-256`, `.dmg`). Zugriff über `L10n.s(_:fallback:)`, `L10n.s(_:in:fallback:)`, `L10n.f(_:_:)` und Kompatibilitätshelfer `L10n.t(_:_:)`.
2. **`InfoPlist.xcstrings`**: Lokalisierte System-Berechtigungsbeschreibung (`NSAppleEventsUsageDescription`) in allen 5 Sprachen.
3. **`Resources/Manual-{de,en,fr,pl,ru}.json`**: Einheitliches Schema mit `language`, `title`, `subtitle` und `topics` (8 Kapitel: `gettingStarted`, `setupWizard`, `adminAndActivation`, `dmgAndLayout`, `metadata`, `security`, `shortcuts`, `troubleshooting`) sowie Blocktypen `step`, `bullet`, `keyValue`, `code`, `note`.
4. **Eingebettete Setup-App-Sprachen**: [`SetupAppBuilder.copyLocalizationDatabases`](./Installationsassistent/Services/SetupAppBuilder.swift) kopiert alle kompilierten `.lproj/Localizable.strings` aus `Bundle.main` direkt in `<Setup>.app/Contents/Resources/`. `SetupL10n` in `SetupAppSourceTemplate.swift` löst sie zur Laufzeit automatisch nach macOS-Systemsprache auf.

---

## Sicherheitsarchitektur & Invarianten

| Invariante | Umsetzung |
| :--- | :--- |
| **Kein macOS-Admin-Passwort in der App** | Authentifizierung erfolgt ausschließlich über den nativen macOS-Systemdialog (`osascript ... with administrator privileges`). |
| **Kein AES-256-Passwort in CLI-Args / Logs** | GUI und CLI übergeben das Passwort null-terminiert über `stdin` (`hdiutil -stdinpass`). Im CLI stehen nur `--aes-password-stdin`, `--aes-password-env` und `--aes-password-prompt` (`termios`, Echo aus) bereit. |
| **Keine Klartext-Produktschlüssel im DMG** | 32-Byte-Zufalls-Salt + PBKDF2-HMAC-SHA256 (100.000 Iterationen) + Constant-Time-Vergleich. Optionale lokale Quittung: HKDF-SHA256 + AES-256-GCM in `~/Library/Application Support/<BundleID>/activation.enc` (POSIX `0600`). |
| **Integrität** | Schreibgeschütztes Ziel-DMG, `hdiutil verify` (Standard an) und optionale `.sha256`-Sidecar-Datei. |
| **Fail-fast** | Im CLI wird eine fehlende AES-256-Passwortquelle sofort mit Exit-Code `2` abgelehnt, bevor `xcodebuild` gestartet wird. |

---

## AI-Agent-Referenz (Repository Contract)

> This section is structured for autonomous AI coding agents working in this repository. See also [AGENTS.md](./AGENTS.md).

### Key Facts & Constraints
- **Xcode Project Format**: `Installationsassistent.xcodeproj/project.xcproj` (modern JSON-with-comments synced folder format — **no `project.pbxproj`**). Files added under `Installationsassistent/` are automatically included in the target. Do **not** hand-edit `project.xcproj` unless strictly required.
- **Actor Isolation**: `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` and `SWIFT_APPROACHABLE_CONCURRENCY = YES`. Mark all models, services, CLI types, and localization helpers that run outside the UI as `nonisolated` (and `Sendable` where passed across concurrency boundaries).
- **String Catalog Symbols**: Keep `STRING_CATALOG_GENERATE_SYMBOLS = NO` in target build settings. All strings are accessed dynamically via `L10n` / `SetupL10n`, and several catalog keys collide if normalized into Swift symbols (e.g., `"Done"` vs `"Done!"`, `"Background"` vs `" & background"`).
- **CLI Concurrency Rule**: Never block the main thread with a `DispatchSemaphore` in `AppEntryPoint.main()`. Always use `Task { let code = await CLIRunner.run(...); exit(code) }; dispatchMain()` so `MainActor.run` inside `SetupAppBuilder` executes without deadlocking.
- **Optional Enum Disambiguation**: When assigning `.none` to `Optional<DMGBackgroundStyle>`, write `DMGBackgroundStyle.none` explicitly (otherwise Swift resolves `Optional.none` / `nil`).
- **Localization Workflow**:
  1. Never hardcode single-language user-facing strings; use `L10n.s(...)` / `L10n.f(...)` (matching keys in `Installationsassistent/Localizable.xcstrings`).
  2. Cast `Int32` values (such as `exitCode`) to `Int64(...)` when formatting `%lld` placeholders on arm64.
  3. Update all **5 languages** (`de`, `en`, `fr`, `pl`, `ru`) in `Localizable.xcstrings` and/or `Resources/Manual-*.json` when adding strings.
- **Generated Setup App (`SetupAppSourceTemplate.swift`)**:
  - Must remain compatible with **macOS 13.0+** (`#available(macOS 26.0, *)` guards all Liquid Glass APIs).
  - Never use deprecated `onChange(of:perform:)` (use `Binding(get:set:)` or macOS 14+ two-arg form inside `#available`).
  - Keep `SetupL10n` safe when run standalone without `.lproj` files during `swiftc` smoke tests.

### Standard Verification Commands

```sh
# 1. Build the Xcode target (expect 0 errors, 0 warnings)
xcodebuild -project Installationsassistent.xcodeproj -scheme Installationsassistent -configuration Debug build

# 2. Verify CLI smoke tests
BIN="<path-to>/Installationsassistent.app/Contents/MacOS/Installationsassistent"
"$BIN" version
"$BIN" --help
"$BIN" keygen --count 3 --json
"$BIN" analyze Installationsassistent.xcodeproj --json

# 3. Verify all 5 .lproj bundles & manuals exist inside the built app
ls "<path-to>/Installationsassistent.app/Contents/Resources"

# 4. Standalone compile test of SetupAppSourceTemplate.swift for macOS 13.0 & 26.0
# Extract the template string literal and compile with:
# swiftc -O -target arm64-apple-macosx13.0 -o /tmp/setup13 /tmp/main.swift
# swiftc -O -target arm64-apple-macosx26.0 -o /tmp/setup26 /tmp/main.swift
```

---

## Autor, Kontakt & Urheberrecht

- **Autor:** Kevin Schnell
- **Kontakt:** [kevin_schnell@icloud.com](mailto:kevin_schnell@icloud.com)
- **Copyright:** © 2026 Kevin Schnell

> Hinweis: Dieses Repository enthält derzeit keine Open-Source-Lizenzdatei (`LICENSE`). Ohne ausdrückliche Lizenzvereinbarung bleiben alle Rechte beim Urheber vorbehalten.
