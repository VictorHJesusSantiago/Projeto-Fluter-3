<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-Current-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-README__PT.md-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-README__ES.md-C60B1E?style=for-the-badge)](README_ES.md)

</div>

---

<div align="center">

```
██████╗ ██████╗  ██████╗      ██╗███████╗████████╗ ██████╗
██╔══██╗██╔══██╗██╔═══██╗     ██║██╔════╝╚══██╔══╝██╔═══██╗
██████╔╝██████╔╝██║   ██║     ██║█████╗     ██║   ██║   ██║
██╔═══╝ ██╔══██╗██║   ██║██   ██║██╔══╝     ██║   ██║   ██║
██║     ██║  ██║╚██████╔╝╚█████╔╝███████╗   ██║   ╚██████╔╝
╚═╝     ╚═╝  ╚═╝ ╚═════╝  ╚════╝ ╚══════╝   ╚═╝    ╚═════╝
             Flutter Multi-Platform Scaffold — SharedPreferences Demo (Unbuilt)
```

---

[![Flutter](https://img.shields.io/badge/Flutter-%3E%3D3.24.0-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart%20SDK-%3E%3D3.6.1%20%3C4.0.0-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![shared_preferences](https://img.shields.io/badge/shared__preferences-2.3.5-13B9FD?style=for-the-badge)](https://pub.dev/packages/shared_preferences)
[![google_fonts](https://img.shields.io/badge/google__fonts-4.0.5-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)](https://pub.dev/packages/google_fonts)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20|%20iOS%20|%20Web%20|%20Windows%20|%20macOS-8B5CF6?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Scaffold%20Only-E53935?style=for-the-badge)]()

<br/>

> **A `flutter create`-generated multi-platform scaffold whose declared purpose**
> is to demonstrate SharedPreferences, but whose `lib/` source directory was never written.

<br/>

![lib/ files](https://img.shields.io/badge/lib%2F%20source%20files-0-E53935?style=flat-square)
![Platform runners](https://img.shields.io/badge/Platform%20runners-5-10B981?style=flat-square)
![Declared deps](https://img.shields.io/badge/Declared%20dependencies-2-FCC624?style=flat-square)
![Test files](https://img.shields.io/badge/Test%20files-1%20(broken)-E53935?style=flat-square)

</div>

---

## 📑 Table of Contents

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ System**
- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Design Patterns](#-design-patterns-applied)
- [Project Structure](#-project-structure)

**📦 Modules**
- [Android Runner](#-android-runner--mainactivitykt)
- [iOS Runner](#-ios-runner--appdelegateswift)
- [macOS Runner](#-macos-runner--appdelegateswift)
- [Windows Runner](#-windows-runner--flutter_windowcpp)
- [Web Runner](#-web-runner--indexhtml--manifestjson)
- [Widget Test](#-widget-test--widget_testdart)
- [Missing lib/ Layer](#-missing-lib-layer)

</td>
<td valign="top" width="50%">

**💼 Business**
- [Business Rules](#-business-rules)
- [Functional Requirements](#-functional-requirements)
- [Non-Functional Requirements](#-non-functional-requirements)

**📐 Design**
- [Data Model](#-data-model)
- [System Flows](#-system-flows)

**🔐 Security & Ops**
- [Security](#-security)
- [Installation & Execution](#-installation--execution)
- [Automated Tests](#-automated-tests)
- [Metrics & Monitoring](#-metrics--monitoring)
- [Known Limitations](#-known-limitations)

</td>
</tr>
</table>

---

</details>

## 🌟 Overview

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

**Projeto-Fluter-3** (package name `projeto_3`) is a Flutter project whose `pubspec.yaml` states its purpose in one line: *"A new Flutter project to demonstrate SharedPreferences."* The manifest declares `shared_preferences: ^2.2.2` and `google_fonts: ^4.0.4` as direct dependencies, alongside the standard `flutter_test` dev dependency.

However, the repository as it stands contains **no `lib/` directory at all**. There is no `main.dart`, no `MyApp` widget, no screen, no use of `SharedPreferences.getInstance()`, and no use of `GoogleFonts`. What exists is exactly what `flutter create --platforms=android,ios,web,windows,macos` produces before a single line of application code is added: the per-platform native runners (`android/`, `ios/`, `macos/`, `windows/`, `web/`), the Gradle/Xcode/CMake build plumbing that wraps them, and a single generated test file, `test/widget_test.dart`, that still imports the counter-app template (`package:projeto_3/main.dart`) which does not exist in this repo.

This README documents the project **as it actually exists on disk**: a cross-platform scaffold with a declared but unimplemented intent. Every section below that would normally describe application behavior instead describes either the real native-runner plumbing that ships with every Flutter project, or the planned SharedPreferences/Google Fonts behavior implied by `pubspec.yaml`, explicitly marked as **not implemented**.

### 🎯 System Objectives

| Objective | Description |
|-----------|-------------|
| 📦 **Stated intent** | `pubspec.yaml` description: demonstrate `SharedPreferences` persistence in Flutter |
| 🗄️ **Planned persistence** | Local key-value storage via `shared_preferences: ^2.2.2` (resolved 2.3.5) — declared, unused |
| 🔤 **Planned typography** | Custom fonts via `google_fonts: ^4.0.4` (resolved 4.0.5) — declared, unused |
| 🤖 **Android runner** | `FlutterActivity`-based launcher activity, package `com.example.projeto_3` |
| 🍏 **iOS runner** | `FlutterAppDelegate`-based launcher, Xcode workspace under `ios/` |
| 🖥️ **macOS runner** | `FlutterAppDelegate` (`FlutterMacOS`) launcher, Xcode project under `macos/` |
| 🪟 **Windows runner** | Win32 `FlutterWindow` host in C++ under `windows/runner/` |
| 🌐 **Web runner** | Static `index.html` + PWA `manifest.json` under `web/` |
| 🧪 **Generated test** | `test/widget_test.dart`, the unedited `flutter create` counter-app smoke test |
| ⚠️ **Missing core** | No `lib/` directory, no `main.dart`, no widgets, no business logic anywhere in the repo |

---

</details>

## 🏗️ System Architecture

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Module Diagram

```mermaid
flowchart TB
    subgraph MISSING["❌  MISSING — DART/FLUTTER APPLICATION LAYER (lib/)"]
        direction LR
        NOMAIN["🚫 lib/main.dart\n─────────────\nDoes not exist\nNo MyApp widget\nNo runApp() call"]
        NOSTATE["🚫 State / Screens\n─────────────\nNo StatefulWidget\nNo navigation\nNo UI beyond default"]
    end

    subgraph DECLARED["📦  DECLARED DEPENDENCIES  (pubspec.yaml, unused)"]
        direction LR
        SP["🗄️ shared_preferences\n^2.2.2 (resolved 2.3.5)\n─────────────\nIntended key-value store\nNever imported"]
        GF["🔤 google_fonts\n^4.0.4 (resolved 4.0.5)\n─────────────\nIntended typography\nNever imported"]
    end

    subgraph RUNNERS["🤖  PLATFORM RUNNERS  (real, generated by flutter create)"]
        direction LR
        AND["🤖 Android\nMainActivity.kt\n─────────────\nFlutterActivity\ncom.example.projeto_3"]
        IOS["🍏 iOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        MAC["🖥️ macOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        WIN["🪟 Windows\nflutter_window.cpp\n─────────────\nWin32 FlutterWindow\nCMake build"]
        WEB["🌐 Web\nindex.html\n─────────────\nflutter_bootstrap.js\nPWA manifest.json"]
    end

    subgraph FWK["⚙️  FLUTTER ENGINE / SDK  (external, not project code)"]
        ENGINE["Flutter Engine\n─────────────\nDart runtime\nSkia / Impeller renderer\nPlugin registrant"]
    end

    subgraph TEST["🧪  TEST LAYER"]
        WT["test/widget_test.dart\n─────────────\nimports package:projeto_3/main.dart\nFAILS — file absent"]
    end

    AND --> ENGINE
    IOS --> ENGINE
    MAC --> ENGINE
    WIN --> ENGINE
    WEB --> ENGINE
    ENGINE -.->|"would load"| NOMAIN
    NOMAIN -.->|"would import"| SP
    NOMAIN -.->|"would import"| GF
    WT -.->|"imports (broken)"| NOMAIN

    style MISSING fill:#3a1a1a,color:#fff,stroke:#e57373
    style DECLARED fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style RUNNERS fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style FWK fill:#1a3a1a,color:#fff,stroke:#4caf50
    style TEST fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Architecture Layers

```mermaid
flowchart LR
    subgraph L1["🤖 Native Runners"]
        A1["Android · iOS · macOS\nWindows · Web hosts"]
    end
    subgraph L2["⚙️ Flutter Engine"]
        B1["Dart VM + Renderer\n(external SDK)"]
    end
    subgraph L3["❌ Application (missing)"]
        C1["lib/main.dart\nDoes not exist"]
    end
    subgraph L4["🗄️ Intended Persistence"]
        D1["SharedPreferences\nDeclared, unused"]
    end

    L1 --> L2 --> L3 --> L4

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#B71C1C,color:#fff
    style L4 fill:#BF360C,color:#fff
```

> [!IMPORTANT]
> The `L3`/`MISSING` boxes above are not a simplification — they are literal. `find . -type f` over this repository returns zero files under `lib/`, because the directory does not exist.

---

</details>

## 🛠️ Technology Stack

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

<table>
<thead>
<tr>
<th>Layer</th>
<th>Technology</th>
<th>Version</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2"><strong>🧠 Language / SDK</strong></td>
<td>Dart SDK</td>
<td>&gt;=3.6.1 &lt;4.0.0</td>
<td>Constraint declared in <code>pubspec.yaml</code> <code>environment.sdk</code></td>
</tr>
<tr>
<td>Flutter SDK</td>
<td>&gt;=3.24.0 (from <code>pubspec.lock</code> <code>sdks.flutter</code>)</td>
<td>Framework and tool used to build/run the project</td>
</tr>
<tr>
<td rowspan="5"><strong>🤖 Platform Runners</strong></td>
<td>Android (Kotlin + Gradle)</td>
<td>Gradle wrapper in <code>android/gradle/wrapper</code></td>
<td><code>MainActivity.kt</code>, <code>app/build.gradle</code>, namespace <code>com.example.projeto_3</code></td>
</tr>
<tr>
<td>iOS (Swift + Xcode)</td>
<td>Xcode project</td>
<td><code>AppDelegate.swift</code>, <code>Runner.xcodeproj</code>, CocoaPods-ready <code>Flutter/</code> configs</td>
</tr>
<tr>
<td>macOS (Swift + Xcode)</td>
<td>Xcode project</td>
<td><code>AppDelegate.swift</code> (FlutterMacOS), <code>Runner.xcworkspace</code></td>
</tr>
<tr>
<td>Windows (C++ + CMake)</td>
<td>CMake build</td>
<td><code>flutter_window.cpp</code>, <code>win32_window.cpp</code>, <code>runner.exe.manifest</code></td>
</tr>
<tr>
<td>Web (HTML/JS)</td>
<td>PWA</td>
<td><code>index.html</code>, <code>manifest.json</code>, icon set under <code>web/icons/</code></td>
</tr>
<tr>
<td rowspan="2"><strong>📦 Declared Dependencies (unused)</strong></td>
<td>shared_preferences</td>
<td>^2.2.2 declared → 2.3.5 resolved</td>
<td>Intended local key-value persistence — no import found in the repo</td>
</tr>
<tr>
<td>google_fonts</td>
<td>^4.0.4 declared → 4.0.5 resolved</td>
<td>Intended custom typography — no import found in the repo</td>
</tr>
<tr>
<td rowspan="4"><strong>🔗 Transitive (via shared_preferences)</strong></td>
<td>shared_preferences_android</td>
<td>2.4.1</td>
<td>Android platform channel implementation</td>
</tr>
<tr>
<td>shared_preferences_foundation</td>
<td>2.5.4</td>
<td>iOS/macOS platform channel implementation</td>
</tr>
<tr>
<td>shared_preferences_windows / _linux</td>
<td>2.4.1 / 2.4.1</td>
<td>Desktop file-backed implementations</td>
</tr>
<tr>
<td>shared_preferences_web</td>
<td>2.4.2</td>
<td>Browser <code>window.localStorage</code> implementation</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Testing</strong></td>
<td>flutter_test</td>
<td>SDK-bundled</td>
<td>Declared dev dependency; backs the one test file present</td>
</tr>
<tr>
<td rowspan="1"><strong>🧹 Linting</strong></td>
<td>flutter_lints</td>
<td>referenced in <code>analysis_options.yaml</code></td>
<td>Base analyzer rule set (not pinned in <code>pubspec.yaml</code> — see Known Limitations)</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Design Patterns Applied

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

Because there is no application code, none of the classic UI/state-management patterns (BLoC, Provider, MVVM, Repository, etc.) can be observed. The table below documents the structural patterns that **are** actually present in the generated scaffold, plus the ones the stated intent implies once `lib/` is written.

| Pattern | Where | Rationale |
|---------|-------|-----------|
| 🏭 **Template / Generator output** | Entire repository structure | Everything present matches `flutter create`'s default template verbatim, per-platform |
| 🧩 **Platform Channel bridging** | `shared_preferences_android`, `_foundation`, `_windows`, `_web` transitive packages | Federated plugin pattern: one Dart API, N platform-specific backends |
| 🪟 **Native Window Host** | `windows/runner/flutter_window.cpp`, `win32_window.cpp` | Wraps the Flutter engine inside a native Win32 message loop |
| 🏛️ **Delegate** | `ios/Runner/AppDelegate.swift`, `macos/Runner/AppDelegate.swift` | `FlutterAppDelegate` subclass owning app lifecycle callbacks |
| 🎬 **Activity Host** | `android/.../MainActivity.kt` | `FlutterActivity` subclass hosting the Flutter view inside Android's Activity lifecycle |
| ⚙️ **Generated Plugin Registrant** | `GeneratedPluginRegistrant.java`, `GeneratedPluginRegistrant.swift`, `generated_plugin_registrant.cc` | Build-time codegen wiring every declared plugin into each native runner |
| ⬜ **Planned: Singleton Preferences Instance** | Would live in `lib/main.dart` via `SharedPreferences.getInstance()` | The idiomatic access pattern for the declared dependency — not present |
| ⬜ **Planned: Declarative UI (Widget tree)** | Would live in `lib/main.dart` via `MyApp extends StatelessWidget` | Standard Flutter composition — not present |

---

</details>

## 📁 Project Structure

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

```
Projeto-Fluter-3/
│
├── 📄 pubspec.yaml                       # Manifest: name projeto_3, 2 declared deps, no lib/ entrypoint enforced
├── 📄 pubspec.lock                       # Resolved dependency graph (shared_preferences 2.3.5, google_fonts 4.0.5)
├── 📄 analysis_options.yaml              # Includes package:flutter_lints/flutter.yaml, no custom rules
├── 📄 .gitignore                         # Standard Flutter ignores
├── 📄 projeto_3.iml                      # IntelliJ/Android Studio module file
│
├── ❌ lib/                                # DOES NOT EXIST — no main.dart, no application source at all
│
├── 📂 test/
│   └── 📄 widget_test.dart               # ★ Generated counter-app test — imports missing package:projeto_3/main.dart
│
├── 📂 android/
│   ├── 📄 build.gradle                   # Root Gradle build script
│   ├── 📄 settings.gradle                # Module inclusion
│   ├── 📄 gradle.properties              # AndroidX / JVM flags
│   ├── 📄 local.properties               # Local SDK path (machine-specific)
│   ├── 📄 gradlew / gradlew.bat          # Gradle wrapper launchers
│   ├── 📂 gradle/wrapper/                # gradle-wrapper.jar + .properties
│   └── 📂 app/
│       ├── 📄 build.gradle               # Module build: namespace com.example.projeto_3, minSdk=flutter.minSdkVersion
│       └── 📂 src/
│           ├── 📂 main/
│           │   ├── 📄 AndroidManifest.xml        # Declares MainActivity + LAUNCHER intent filter
│           │   ├── 📂 java/io/flutter/plugins/
│           │   │   └── GeneratedPluginRegistrant.java  # Auto-generated, wires plugins
│           │   ├── 📂 kotlin/com/example/projeto_3/
│           │   │   └── MainActivity.kt               # ★ Entire Android runner (5 lines)
│           │   └── 📂 res/                            # Launch background, mipmap icons, styles
│           ├── 📂 debug/AndroidManifest.xml      # Debug-flavor manifest overlay
│           └── 📂 profile/AndroidManifest.xml    # Profile-flavor manifest overlay
│
├── 📂 ios/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Entire iOS runner (13 lines)
│   │   └── 📂 Assets.xcassets/           # App icon set
│   └── 📂 Flutter/                       # xcconfig files, plugin export script
│
├── 📂 macos/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Entire macOS runner (13 lines)
│   │   ├── 📄 MainFlutterWindow.swift    # NSWindow host for the Flutter view
│   │   └── 📂 Assets.xcassets/           # App icon set
│   ├── 📂 RunnerTests/
│   │   └── RunnerTests.swift             # Generated XCTest placeholder
│   └── 📂 Runner.xcodeproj/, Runner.xcworkspace/
│
├── 📂 windows/
│   ├── 📄 CMakeLists.txt                 # Top-level CMake build
│   └── 📂 runner/
│       ├── 📄 flutter_window.cpp/.h      # ★ Win32 host that embeds the Flutter view
│       ├── 📄 main.cpp                   # Windows entrypoint (WinMain)
│       ├── 📄 win32_window.cpp/.h        # Generic Win32 window base class
│       └── 📄 Runner.rc, resources/      # App icon, version resource
│
├── 📂 web/
│   ├── 📄 index.html                     # ★ Entire web runner shell — loads flutter_bootstrap.js
│   ├── 📄 manifest.json                  # PWA manifest (name projeto_3, theme #0175C2)
│   ├── 📄 favicon.png
│   └── 📂 icons/                         # 192/512 + maskable PWA icons
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

---

</details>

## 📦 System Modules

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

Since `lib/` is absent, there are no Dart application modules to document. The subsections below cover every **real** source file in the repository: the five platform runners, the one test file, and — explicitly — the missing layer that should exist.

### 🤖 Android Runner — `MainActivity.kt`

```kotlin
package com.example.projeto_3

import io.flutter.embedding.android.FlutterActivity

class MainActivity: FlutterActivity()
```

| Responsibility | Detail |
|-----------------|--------|
| Class | `MainActivity`, extends `FlutterActivity`, zero overrides |
| Package | `com.example.projeto_3` |
| Manifest registration | `AndroidManifest.xml`, `singleTop` launch mode, `flutterEmbedding=2` |
| Total lines | 5 |

---

### 🍏 iOS Runner — `AppDelegate.swift`

| Responsibility | Detail |
|-----------------|--------|
| Class | `AppDelegate`, extends `FlutterAppDelegate`, `@main` entrypoint |
| Override | `application(_:didFinishLaunchingWithOptions:)` — registers generated plugins, then defers to `super` |
| Project | `ios/Runner.xcodeproj`, configs in `ios/Flutter/*.xcconfig` |
| Total lines | 13 |

---

### 🖥️ macOS Runner — `AppDelegate.swift`

| Responsibility | Detail |
|-----------------|--------|
| Class | `AppDelegate`, extends `FlutterAppDelegate` (FlutterMacOS) |
| Overrides | `applicationShouldTerminateAfterLastWindowClosed` → `true`; `applicationSupportsSecureRestorableState` → `true` |
| Companion file | `MainFlutterWindow.swift` — the `NSWindow` subclass that actually hosts the Flutter view |
| Total lines | 13 |

---

### 🪟 Windows Runner — `flutter_window.cpp`

| Responsibility | Detail |
|-----------------|--------|
| Class | `FlutterWindow`, extends `Win32Window` |
| `OnCreate()` | Builds `flutter::FlutterViewController`, registers plugins, shows the window on first frame |
| `MessageHandler()` | Forwards Win32 messages to the Flutter controller; reloads system fonts on `WM_FONTCHANGE` |
| Entrypoint | `windows/runner/main.cpp` (`wWinMain`) |
| Total lines | 65 |

---

### 🌐 Web Runner — `index.html` + `manifest.json`

| Responsibility | Detail |
|-----------------|--------|
| Bootstrap | `<script src="flutter_bootstrap.js" async>` — generated at build time, not checked in |
| Title / description | `projeto_3` / *"A new Flutter project."* (template default, not updated) |
| PWA manifest | `standalone` display, theme `#0175C2`, four icon sizes including maskable variants |
| App shell | No custom HTML beyond the Flutter mount point — everything else is framework-generated |

---

### 🧪 Widget Test — `widget_test.dart`

| Responsibility | Detail |
|-----------------|--------|
| Location | `test/widget_test.dart` |
| Imports | `package:flutter/material.dart`, `package:flutter_test/flutter_test.dart`, **`package:projeto_3/main.dart`** |
| Test body | `pumpWidget(const MyApp())`, expects `'0'`, taps `Icons.add`, expects `'1'` — the unedited `flutter create` counter smoke test |
| Actual status | **Cannot compile.** `package:projeto_3/main.dart` does not exist in this repository, so `flutter test` fails at analysis/compile time before any assertion runs |

---

### ❌ Missing `lib/` Layer

| What should be here | Why it matters |
|----------------------|-----------------|
| `lib/main.dart` | Entrypoint; without it, `flutter run` fails immediately with "Target file lib/main.dart not found" |
| A `MyApp` widget (`StatelessWidget`/`StatefulWidget`) | Referenced by name in `test/widget_test.dart`; does not exist |
| A `SharedPreferences.getInstance()` call site | Would fulfill the dependency declared in `pubspec.yaml` and the project's stated description |
| A `GoogleFonts.<family>()` usage | Would fulfill the second declared dependency |
| Any screen, form, or persisted counter/setting | None exists; the "demonstrate SharedPreferences" goal is entirely unmet in code |

---

</details>

## 💼 Business Rules

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

There is no business logic in this repository: no Dart source file evaluates a rule, validates input, or branches on stored state, because there is no Dart source file at all outside of the broken test. The table below documents what plays the role of "rules" today (packaging/build constraints) and what the stated intent implies once implemented.

### 📦 Actual Constraints (present today)

| # | Rule | Enforcement |
|---|------|-------------|
| BR-01 | The package name is fixed to `projeto_3` | `pubspec.yaml` `name:` field; referenced by `test/widget_test.dart`'s import |
| BR-02 | The Dart SDK must satisfy `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk`, enforced by `pub get` / `flutter pub get` |
| BR-03 | `shared_preferences` must resolve to `2.2.2 <= version < 3.0.0` | Caret constraint `^2.2.2`; locked to `2.3.5` in `pubspec.lock` |
| BR-04 | `google_fonts` must resolve to `4.0.4 <= version < 5.0.0` | Caret constraint `^4.0.4`; locked to `4.0.5` in `pubspec.lock` |
| BR-05 | The app is not published | `publish_to: 'none'` in `pubspec.yaml` |

### ⬜ Planned Rules (implied by `pubspec.yaml` description, not implemented)

| # | Rule | Enforcement |
|---|------|-------------|
| BR-06 | A user preference/counter should persist across app restarts | Would require `SharedPreferences.setX()` / `getX()` in `lib/main.dart` — absent |
| BR-07 | The UI should render with a Google Fonts typeface rather than the system default | Would require `GoogleFonts.<family>TextTheme()` wired into a `MaterialApp` theme — absent |

---

</details>

## ✅ Functional Requirements

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| **RF-01** | The project shall declare a valid Flutter package manifest | 🔴 High | ✅ Implemented |
| **RF-02** | The project shall resolve a consistent dependency graph via `pubspec.lock` | 🔴 High | ✅ Implemented |
| **RF-03** | The project shall provide an Android launcher activity | 🔴 High | ✅ Implemented |
| **RF-04** | The project shall provide an iOS app delegate | 🔴 High | ✅ Implemented |
| **RF-05** | The project shall provide a macOS app delegate and window host | 🟡 Medium | ✅ Implemented |
| **RF-06** | The project shall provide a Windows native window host | 🟡 Medium | ✅ Implemented |
| **RF-07** | The project shall provide a web PWA shell with manifest and icons | 🟡 Medium | ✅ Implemented |
| **RF-08** | The project shall provide a `lib/main.dart` entrypoint | 🔴 High | ⬜ Planned |
| **RF-09** | The application shall define a root `MaterialApp`/`MyApp` widget | 🔴 High | ⬜ Planned |
| **RF-10** | The application shall render at least one screen | 🔴 High | ⬜ Planned |
| **RF-11** | The application shall read a value from `SharedPreferences` on startup | 🔴 High | ⬜ Planned |
| **RF-12** | The application shall write a value to `SharedPreferences` on user action | 🔴 High | ⬜ Planned |
| **RF-13** | The application shall persist the value across app restarts | 🔴 High | ⬜ Planned |
| **RF-14** | The application shall apply a Google Fonts typeface to its theme | 🟡 Medium | ⬜ Planned |
| **RF-15** | The included widget test shall compile and pass | 🔴 High | ⚠️ Partial — file exists, cannot compile |
| **RF-16** | The project shall lint cleanly under `flutter_lints` | 🟡 Medium | ⬜ Planned — not verified, no source to lint |
| **RF-17** | The project shall build a debug APK via `flutter build apk --debug` | 🔴 High | ⬜ Planned — fails without `lib/main.dart` |
| **RF-18** | The project shall build a release web bundle via `flutter build web` | 🟡 Medium | ⬜ Planned — fails without `lib/main.dart` |
| **RF-19** | The project shall expose an app icon on every target platform | 🟢 Low | ✅ Implemented (default Flutter icon assets present) |
| **RF-20** | The project shall not require network permissions to demonstrate local persistence | 🟢 Low | ✅ Implemented (no `INTERNET` permission declared) |

---

</details>

## ⚡ Non-Functional Requirements

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| **RNF-01** | 🔧 Buildability | `flutter pub get` must succeed | 0 resolution errors (verified: `pubspec.lock` present and consistent) |
| **RNF-02** | 🔧 Buildability | `flutter run` must launch the app | ⬜ Currently fails: "Target file lib/main.dart not found" |
| **RNF-03** | 🧪 Testability | `flutter test` must compile the test suite | ⬜ Currently fails at analysis stage |
| **RNF-04** | 📦 Footprint | Declared direct dependencies stay minimal | 2 (shared_preferences, google_fonts) — met |
| **RNF-05** | 📱 Compatibility | Support 5 target platforms via generated runners | Android, iOS, macOS, Windows, Web — all present |
| **RNF-06** | 🔐 Privacy | No network permission declared on Android | `INTERNET` absent from `AndroidManifest.xml` — met |
| **RNF-07** | 🧱 Maintainability | Codebase should stay small and single-purpose per its description | Currently 0 lines of Dart application code |
| **RNF-08** | 🧹 Code Quality | Static analysis should pass under `flutter_lints` | ⬜ Not verifiable — no `lib/` to analyze |
| **RNF-09** | 🌍 Internationalization | UI strings should be externalizable | ⬜ N/A — no UI exists |
| **RNF-10** | ♿ Accessibility | Widgets should carry semantic labels | ⬜ N/A — no widgets exist |
| **RNF-11** | 🔁 Reproducibility | Dependency versions must be pinned via lockfile | `pubspec.lock` present, 40 packages resolved — met |
| **RNF-12** | 🖥️ Desktop parity | Windows/macOS runners must compile against the same `lib/` entrypoint as mobile | ⬜ Cannot be verified — entrypoint absent |
| **RNF-13** | 🌐 Web parity | Web build must bootstrap the same app as native targets | ⬜ Cannot be verified — entrypoint absent |

---

</details>

## 🗄️ Data Model

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

There is no database, no API, and no in-memory model in this repository, because there is no application code. The only data-shaped artifacts are the **resolved dependency graph** (`pubspec.lock`) and the **intended-but-unimplemented** SharedPreferences key-value store implied by `pubspec.yaml`. Both are modeled below, the latter explicitly marked as planned.

### Entity-Relationship Diagram

```mermaid
erDiagram
    PUBSPEC ||--o{ RESOLVED_PACKAGE : "locks"
    RESOLVED_PACKAGE ||--o| PLATFORM_IMPL : "federates to"
    PUBSPEC ||--|| INTENDED_PREFS_STORE : "implies (unimplemented)"

    PUBSPEC {
        string name "projeto_3"
        string description "A new Flutter project to demonstrate SharedPreferences."
        string version "1.0.0+1"
        string sdkConstraint ">=3.6.1 <4.0.0"
    }

    RESOLVED_PACKAGE {
        string name "shared_preferences | google_fonts | 38 transitive"
        string versionConstraint "declared caret range in pubspec.yaml"
        string resolvedVersion "locked value in pubspec.lock"
        string source "hosted (pub.dev) | sdk"
    }

    PLATFORM_IMPL {
        string package "shared_preferences_android | _foundation | _windows | _linux | _web"
        string version "2.4.1 | 2.5.4 | 2.4.1 | 2.4.1 | 2.4.2"
    }

    INTENDED_PREFS_STORE {
        string key "not defined in any source file"
        string valueType "not defined in any source file"
        string status "PLANNED — no lib/main.dart exists"
    }
```

### Resolved Dependency Snapshot (from `pubspec.lock`)

| Package | Constraint | Resolved | Source |
|---------|-----------|----------|--------|
| `shared_preferences` | `^2.2.2` | `2.3.5` | hosted, direct main |
| `google_fonts` | `^4.0.4` | `4.0.5` | hosted, direct main |
| `shared_preferences_android` | transitive | `2.4.1` | hosted |
| `shared_preferences_foundation` | transitive | `2.5.4` | hosted |
| `shared_preferences_web` | transitive | `2.4.2` | hosted |
| `shared_preferences_windows` | transitive | `2.4.1` | hosted |
| `shared_preferences_linux` | transitive | `2.4.1` | hosted |
| `flutter` / `flutter_test` | SDK | `0.0.0` (SDK-bundled) | sdk |
| Dart / Flutter SDK floor | `>=3.6.1 <4.0.0` / `>=3.24.0` | — | `sdks:` block |

### Intended SharedPreferences Key-Value Shape (planned, not implemented)

| Field | Planned type | Status |
|-------|-------------|--------|
| any preference key | `String` | ⬜ No key name exists anywhere in the repository |
| any preference value | `bool` \| `int` \| `double` \| `String` \| `List<String>` | ⬜ No `SharedPreferences.setX()` call exists |
| persistence backend | `SharedPreferences` singleton | ⬜ No `SharedPreferences.getInstance()` call exists |

---

</details>

## 🔄 System Flows

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

No application-level flow (navigation, state change, persistence round-trip) can be diagrammed from real behavior, because none exists. The flows below diagram the two things that genuinely happen when someone interacts with this repository: the build/launch attempt (and why it fails), and the dependency resolution that does succeed.

### Attempted App Launch Flow (`flutter run`)

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 Developer
    participant CLI as 🛠️ flutter CLI
    participant PUB as 📦 pub (resolver)
    participant ENG as ⚙️ Flutter Engine
    participant LIB as ❌ lib/main.dart

    U->>CLI: flutter run
    CLI->>PUB: resolve dependencies (pubspec.lock)
    PUB-->>CLI: OK — 40 packages resolved
    CLI->>ENG: locate target file lib/main.dart
    ENG->>LIB: attempt to read entrypoint
    LIB-->>ENG: File not found
    ENG-->>CLI: Error — "Target file \"lib/main.dart\" not found"
    CLI-->>U: Build aborted, no app launched
```

### Dependency Resolution Flow (`flutter pub get`) — succeeds

```mermaid
flowchart TD
    START([flutter pub get]) --> READ[Read pubspec.yaml]
    READ --> CHECKSDK{Dart SDK\nin range 3.6.1-4.0.0?}
    CHECKSDK -- No --> FAIL1([Abort: SDK mismatch])
    CHECKSDK -- Yes --> RESOLVE[Resolve shared_preferences ^2.2.2\n+ google_fonts ^4.0.4\n+ transitive graph]
    RESOLVE --> LOCK[Write / verify pubspec.lock]
    LOCK --> DONE([Success — 40 packages available])

    style START fill:#1565C0,color:#fff
    style DONE fill:#2E7D32,color:#fff
    style FAIL1 fill:#B71C1C,color:#fff
```

### Planned SharedPreferences Round-Trip (not implemented — target state)

```mermaid
stateDiagram-v2
    [*] --> AppStart
    AppStart --> LoadingPrefs: SharedPreferences.getInstance()
    LoadingPrefs --> Idle: value read (or default)
    Idle --> Saving: user action triggers setX()
    Saving --> Idle: write confirmed
    Idle --> AppRestart: process killed
    AppRestart --> LoadingPrefs: value persists on disk
    note right of LoadingPrefs
        Entirely planned.
        No lib/main.dart exists
        to implement this state machine.
    end note
```

---

</details>

## 🔐 Security

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Implemented Controls

| Control | Implementation | Effect |
|---------|---------------|--------|
| 🌐 **No network permission declared** | `INTERNET` absent from `android/app/src/main/AndroidManifest.xml` | The Android runner cannot make network calls even once code is added, unless the permission is added |
| 🔒 **No third-party analytics/ad SDKs** | Only `shared_preferences` and `google_fonts` declared in `pubspec.yaml` | Minimal attack surface / data-egress surface by default |
| 📦 **Locked dependency graph** | `pubspec.lock` pins every resolved version, including transitives | Reproducible builds; no silent version drift |
| 🚫 **`publish_to: 'none'`** | `pubspec.yaml` | Prevents accidental publication of this scaffold to pub.dev |
| 🧾 **Standard Flutter `.gitignore`** | Root `.gitignore` | Keeps `build/`, `.dart_tool/`, and local SDK paths out of version control |

### Known Security Limitations

> [!WARNING]
> Because the application layer does not exist, most conventional security concerns (input validation, auth, data-in-transit) are not yet applicable — but the absence itself, plus the local files that are present, carry real caveats.

| Limitation | Risk | Mitigation path |
|------------|------|-----------------|
| 🧑‍💻 **`android/local.properties` is present in the working tree** | Contains a machine-local SDK path; if ever committed it leaks local filesystem layout | Confirm it stays listed in `.gitignore` (it is, by default Flutter template) and is never force-added |
| 🗄️ **Planned SharedPreferences storage is unencrypted by design** | `shared_preferences` persists plain-text values on-device (or `localStorage` on web); unsuitable for secrets | Use `flutter_secure_storage` instead if any future value is sensitive |
| 📛 **`applicationId` / `namespace` both use the placeholder `com.example.projeto_3`** | Shipping under `com.example.*` is rejected by both the Play Store and App Store | Change the applicationId/bundle identifier before any real release |
| 🔓 **Android `exported="true"` on `MainActivity`** | Required for the launcher intent filter, but combined with future deep-link intent filters could widen the attack surface | Review exported components again once `lib/` and any intent handling is added |
| 🧪 **CI analyzes and tests, but cannot pass yet** | The workflow runs `flutter analyze`, `flutter test`, and a web build; missing `lib/main.dart` breaks these steps | Implement the app entry point before treating CI as release-ready |
| 🧬 **Analyzer dependency uses a version range** | `flutter_lints: ^5.0.0` is declared in `dev_dependencies`; the lockfile records the resolved version | Revisit the lockfile during SDK/toolchain upgrades |

---

</details>

## 🚀 Installation & Execution

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Prerequisites

```bash
# Flutter SDK >= 3.24.0 (per pubspec.lock sdks.flutter)
flutter --version

# Dart SDK >=3.6.1 <4.0.0 ships bundled with the matching Flutter SDK
dart --version

# Verify toolchain health for every target platform you intend to build
flutter doctor -v
```

### Build

> [!WARNING]
> Every command below will currently fail at the "locating entrypoint" step, because `lib/main.dart` does not exist. They are documented as the real, correct commands for this project shape — the fix is to add `lib/main.dart`, not to change these commands.

```bash
# Fetch and lock dependencies — this step succeeds today
flutter pub get

# Static analysis — currently reports no lib/ to analyze
flutter analyze

# Debug Android APK — currently fails: "Target file lib/main.dart not found"
flutter build apk --debug

# Release web bundle — same failure mode
flutter build web

# Windows desktop build — same failure mode
flutter build windows

# macOS desktop build (on a Mac host) — same failure mode
flutter build macos
```

### Execution

```bash
# List available devices/emulators
flutter devices

# Run on a connected device or emulator — currently fails at entrypoint lookup
flutter run

# Run in Chrome for web debugging — same failure mode
flutter run -d chrome

# Run against a specific target file explicitly (still fails, file absent)
flutter run -t lib/main.dart
```

**To make this project actually runnable**, create `lib/main.dart` with a minimal `MaterialApp` (matching the `MyApp` name already referenced by `test/widget_test.dart`), then re-run the commands above.

### Platform / Script Targets

| Target | Purpose |
|--------|---------|
| `flutter pub get` | Resolve and lock dependencies (works today) |
| `flutter analyze` | Run static analysis against `lib/` and `test/` (no `lib/` to analyze today) |
| `flutter test` | Run the widget test suite (fails to compile today) |
| `flutter build apk` / `appbundle` | Android release artifacts (blocked on missing entrypoint) |
| `flutter build ios` | iOS release build, requires macOS + Xcode (blocked on missing entrypoint) |
| `flutter build web` | Static web bundle under `build/web` (blocked on missing entrypoint) |
| `flutter build windows` | Windows `.exe` via CMake/MSBuild (blocked on missing entrypoint) |
| `flutter build macos` | macOS `.app` via Xcode (blocked on missing entrypoint) |

### Build Configuration

| Setting | Value | Declared in |
|---------|-------|-------------|
| `name` | `projeto_3` | `pubspec.yaml` |
| `version` | `1.0.0+1` | `pubspec.yaml` |
| Dart SDK range | `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk` |
| Flutter SDK floor | `>=3.24.0` | `pubspec.lock` `sdks.flutter` |
| Android `applicationId` / `namespace` | `com.example.projeto_3` | `android/app/build.gradle` |
| Android `compileSdk` / `minSdk` / `targetSdk` | Flutter-provided defaults (`flutter.compileSdkVersion` etc.) | `android/app/build.gradle` |
| Android `sourceCompatibility` / `targetCompatibility` | Java 8 | `android/app/build.gradle` `compileOptions` |
| Android signing (release) | Uses debug signing config | `android/app/build.gradle` `buildTypes.release` |

---

</details>

## 🧪 Automated Tests

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Test Architecture

```mermaid
flowchart TB
    subgraph SUITE["🧪 test/ — the only test source set present"]
        WT["widget_test.dart\n─────────────\ntestWidgets 'Counter increments smoke test'\nimports package:projeto_3/main.dart"]
    end
    subgraph MISSING["❌ Missing target"]
        MAIN["lib/main.dart\n─────────────\nDoes not exist"]
    end
    subgraph RESULT["🚫 Outcome"]
        FAIL["flutter test\n─────────────\nCompile-time failure\n0 tests actually executed"]
    end

    WT -->|imports| MAIN
    MAIN -.->|absent| FAIL

    style SUITE fill:#1e3a5f,color:#fff
    style MISSING fill:#3a1a1a,color:#fff
    style RESULT fill:#B71C1C,color:#fff
```

| Source set | Location | Runtime | Status |
|------------|----------|---------|--------|
| Widget test | `test/widget_test.dart` | `flutter_test` on the Dart VM | ⚠️ Present but does not compile — imports the absent `package:projeto_3/main.dart` |
| Unit tests | — | — | ⬜ None present |
| Integration tests | — | — | ⬜ None present, no `integration_test/` directory |
| Native platform tests | `macos/RunnerTests/RunnerTests.swift` | XCTest (macOS only) | Generated placeholder, unrelated to Dart application logic |

### Running the Tests

```bash
# Attempt to run the widget test suite
flutter test
# Expected result today: analysis/compile error —
# "Error: Error when reading 'lib/main.dart': No such file or directory"

# Once lib/main.dart and MyApp exist, this becomes the correct command to verify them:
flutter test test/widget_test.dart -r expanded
```

### Manual Acceptance Checklist

Since the app cannot be built or launched today, this checklist doubles as the **definition of done** for a first working `lib/main.dart`.

| # | Scenario | Expected result |
|---|----------|-----------------|
| 1 | Run `flutter pub get` | Completes with 0 errors (already true today) |
| 2 | Run `flutter analyze` after adding `lib/main.dart` | 0 issues, or only lint warnings |
| 3 | Run `flutter run -d chrome` | App launches in a browser tab without the "target file not found" error |
| 4 | Run `flutter test` | `widget_test.dart` compiles and its two assertions pass |
| 5 | Cold-start the app twice in a row | A value written to `SharedPreferences` on run 1 is readable on run 2 |
| 6 | Inspect the rendered text | At least one `Text` widget uses a `GoogleFonts.*` style, not the platform default |
| 7 | Build `flutter build apk --debug` | Produces `app-debug.apk` without errors |
| 8 | Build `flutter build web` | Produces a `build/web` bundle that serves without console errors |

---

</details>

## 📊 Metrics & Monitoring

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Codebase Metrics

| Metric | Value |
|--------|-------|
| Dart application files (`lib/`) | **0** |
| Dart test files | 1 (`test/widget_test.dart`, does not compile) |
| Lines of Dart application code | 0 |
| Lines of Dart test code | 31 |
| Direct dependencies declared | 2 (`shared_preferences`, `google_fonts`) |
| Total resolved packages (`pubspec.lock`) | 40 |
| Platform runner source files | 5 (`MainActivity.kt`, iOS `AppDelegate.swift`, macOS `AppDelegate.swift`, `flutter_window.cpp`, `index.html`) |
| Target platforms scaffolded | 5 (Android, iOS, macOS, Windows, Web) |
| Declared app icon assets | 5 Android mipmap densities + iOS/macOS/web icon sets |

### Runtime Signals

| Signal | Source | Where to observe |
|--------|--------|------------------|
| Dependency resolution outcome | `flutter pub get` | Exit code + terminal output |
| Missing entrypoint error | `flutter run`, `flutter build *` | "Target file \"lib/main.dart\" not found" in terminal output |
| Test compile failure | `flutter test` | Dart analyzer error referencing `package:projeto_3/main.dart` |
| Toolchain health | `flutter doctor -v` | Per-platform checkmarks/crosses |

### Useful Diagnostic Commands

```bash
# Confirm lib/ truly does not exist (PowerShell)
Test-Path .\lib

# Confirm lib/ truly does not exist (bash)
[ -d lib ] && echo "lib/ exists" || echo "lib/ is absent"

# Count Dart files anywhere in the repo
Get-ChildItem -Recurse -Filter *.dart | Measure-Object | Select-Object -ExpandProperty Count

# Inspect the full resolved dependency tree
flutter pub deps

# Check for outdated / available upgrades on the two direct dependencies
flutter pub outdated
```

### Standardized Outcome Codes (build/test attempts)

| Code / Signal | Meaning |
|------|---------|
| `0` (from `flutter pub get`) | Dependency resolution succeeded |
| Non-zero (from `flutter run` / `flutter build *`) | Aborted — target entrypoint `lib/main.dart` not found |
| Non-zero (from `flutter test`) | Aborted — analyzer cannot resolve `package:projeto_3/main.dart` |
| `flutter doctor` `[✓]` | Toolchain component healthy |
| `flutter doctor` `[✗]` | Toolchain component missing or misconfigured |

---

</details>

## ⚠️ Known Limitations

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

> [!IMPORTANT]
> This repository is a **Flutter scaffold, not a working application**. Its `lib/` directory, which should hold every line of Dart application code, does not exist. This is the single most important fact about the project and it is stated here plainly: `flutter run`, `flutter build *`, and `flutter test` all fail today because of it.

| Category | Issue | Status |
|----------|-------|--------|
| 🚫 **Missing entrypoint** | No `lib/main.dart`, so the app cannot launch on any platform | ⚠️ Open — highest priority |
| 🧪 **Broken test suite** | `test/widget_test.dart` imports `package:projeto_3/main.dart`, which does not exist; `flutter test` fails at compile time | ⚠️ Open |
| 🗄️ **Unused declared dependency** | `shared_preferences` is resolved (`2.3.5`) but never imported anywhere in the repository | ⚠️ Open |
| 🔤 **Unused declared dependency** | `google_fonts` is resolved (`4.0.5`) but never imported anywhere in the repository | ⚠️ Open |
| 📛 **Placeholder application ID** | `com.example.projeto_3` is used for both Android `applicationId` and iOS bundle scaffolding; store submission would require changing it | ⚠️ Open |
| 🧹 **`flutter_lints` not pinned** | `analysis_options.yaml` includes `package:flutter_lints/flutter.yaml` but the package is absent from `pubspec.yaml` `dev_dependencies` | ⚠️ Open |
| 🌐 **Generic web metadata** | `web/index.html` and `web/manifest.json` still carry the default `"A new Flutter project."` description, not the SharedPreferences-demo description from `pubspec.yaml` | ⚠️ Open |
| 🔐 **Debug signing used for release Android builds** | `android/app/build.gradle` sets `signingConfig = signingConfigs.debug` for the `release` build type | ⚠️ Open — must be replaced before any real release |
| 🧾 **No CI configuration present** | No `.github/workflows/`, no other CI definition found in the repository | ⚠️ Open |
| 📄 **Documentation previously overstated functionality** | Earlier revisions of this README described SharedPreferences-based screens and business rules that do not exist in the source; this revision replaces those claims with the verified state above | ✅ Fixed (in this revision) |
| 🖥️ **Desktop/web build artifacts intentionally excluded** | `build/`, `.dart_tool/`, and platform `ephemeral/` directories are git-ignored | ➕ Intentional — standard Flutter practice |

> [!TIP]
> The single highest-value next step is writing `lib/main.dart`: a minimal `MaterialApp` wrapped in a `MyApp` widget (to satisfy the existing test import), reading and writing one value through `SharedPreferences.getInstance()`, and styling at least one `Text` widget with `GoogleFonts`. That one file would turn every ⬜ Planned requirement above into a verifiable ✅ or ⚠️, and would make `flutter run`, `flutter test`, and every `flutter build *` command actually succeed.

</details>

---

<div align="center">

---

### 📦 Projeto-Fluter-3

*A scaffold waiting for its first line of Dart*

[![Flutter](https://img.shields.io/badge/Built%20with-flutter%20create-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Language-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev/)
[![Status](https://img.shields.io/badge/lib%2F-Missing-E53935?style=flat-square)]()
[![Intent](https://img.shields.io/badge/Intent-SharedPreferences%20Demo-13B9FD?style=flat-square)]()

<br/>

```
"A manifest is a promise, not a proof.
 This one still waits for the code that keeps it."
```

</div>
