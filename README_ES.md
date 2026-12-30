<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-README.md-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-README__PT.md-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-Actual-C60B1E?style=for-the-badge)](README_ES.md)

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
      Andamio Multiplataforma Flutter — Demo de SharedPreferences (Sin Construir)
```

---

[![Flutter](https://img.shields.io/badge/Flutter-%3E%3D3.24.0-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart%20SDK-%3E%3D3.6.1%20%3C4.0.0-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![shared_preferences](https://img.shields.io/badge/shared__preferences-2.3.5-13B9FD?style=for-the-badge)](https://pub.dev/packages/shared_preferences)
[![google_fonts](https://img.shields.io/badge/google__fonts-4.0.5-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)](https://pub.dev/packages/google_fonts)
[![Plataformas](https://img.shields.io/badge/Plataformas-Android%20|%20iOS%20|%20Web%20|%20Windows%20|%20macOS-8B5CF6?style=for-the-badge)]()
[![Estado](https://img.shields.io/badge/Estado-Solo%20Andamio-E53935?style=for-the-badge)]()

<br/>

> **Un andamio multiplataforma generado por `flutter create`, cuyo propósito declarado**
> es demostrar SharedPreferences, pero cuyo directorio de código `lib/` nunca fue escrito.

<br/>

![Archivos en lib/](https://img.shields.io/badge/Archivos%20en%20lib%2F-0-E53935?style=flat-square)
![Runners de plataforma](https://img.shields.io/badge/Runners%20de%20plataforma-5-10B981?style=flat-square)
![Deps declaradas](https://img.shields.io/badge/Dependencias%20declaradas-2-FCC624?style=flat-square)
![Archivos de prueba](https://img.shields.io/badge/Archivos%20de%20prueba-1%20(roto)-E53935?style=flat-square)

</div>

---

## 📑 Tabla de Contenidos

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ Sistema**
- [Visión General](#-visión-general)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Stack Tecnológico](#-stack-tecnológico)
- [Patrones de Diseño](#-patrones-de-diseño-aplicados)
- [Estructura del Proyecto](#-estructura-del-proyecto)

**📦 Módulos**
- [Runner Android](#-runner-android--mainactivitykt)
- [Runner iOS](#-runner-ios--appdelegateswift)
- [Runner macOS](#-runner-macos--appdelegateswift)
- [Runner Windows](#-runner-windows--flutter_windowcpp)
- [Runner Web](#-runner-web--indexhtml--manifestjson)
- [Prueba de Widget](#-prueba-de-widget--widget_testdart)
- [Capa lib/ Ausente](#-capa-lib-ausente)

</td>
<td valign="top" width="50%">

**💼 Negocio**
- [Reglas de Negocio](#-reglas-de-negocio)
- [Requisitos Funcionales](#-requisitos-funcionales)
- [Requisitos No Funcionales](#-requisitos-no-funcionales)

**📐 Diseño**
- [Modelo de Datos](#-modelo-de-datos)
- [Flujos del Sistema](#-flujos-del-sistema)

**🔐 Seguridad & Operaciones**
- [Seguridad](#-seguridad)
- [Instalación & Ejecución](#-instalación--ejecución)
- [Pruebas Automatizadas](#-pruebas-automatizadas)
- [Métricas & Monitoreo](#-métricas--monitoreo)
- [Limitaciones Conocidas](#-limitaciones-conocidas)

</td>
</tr>
</table>

---

</details>

## 🌟 Visión General

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

**Projeto-Fluter-3** (nombre del paquete `projeto_3`) es un proyecto Flutter cuyo `pubspec.yaml` declara su propósito en una línea: *"A new Flutter project to demonstrate SharedPreferences."* El manifiesto declara `shared_preferences: ^2.2.2` y `google_fonts: ^4.0.4` como dependencias directas, junto con la dependencia de desarrollo estándar `flutter_test`.

Sin embargo, el repositorio, tal como está hoy, **no contiene ningún directorio `lib/`**. No existe `main.dart`, no existe un widget `MyApp`, no existe ninguna pantalla, no hay uso de `SharedPreferences.getInstance()` ni de `GoogleFonts`. Lo que existe es exactamente lo que produce `flutter create --platforms=android,ios,web,windows,macos` antes de agregar una sola línea de código de aplicación: los runners nativos por plataforma (`android/`, `ios/`, `macos/`, `windows/`, `web/`), el andamiaje de compilación Gradle/Xcode/CMake que los envuelve, y un único archivo de prueba generado, `test/widget_test.dart`, que aún importa la plantilla del contador (`package:projeto_3/main.dart`), la cual no existe en este repositorio.

Este README documenta el proyecto **tal como realmente existe en disco**: un andamio multiplataforma con una intención declarada pero no implementada. Cada sección a continuación que normalmente describiría el comportamiento de la aplicación describe en su lugar, o bien el andamiaje real de los runners nativos que acompaña a todo proyecto Flutter, o bien el comportamiento planificado de SharedPreferences/Google Fonts implícito en `pubspec.yaml`, marcado explícitamente como **no implementado**.

### 🎯 Objetivos del Sistema

| Objetivo | Descripción |
|-----------|-------------|
| 📦 **Intención declarada** | Descripción de `pubspec.yaml`: demostrar la persistencia con `SharedPreferences` en Flutter |
| 🗄️ **Persistencia planificada** | Almacenamiento local clave-valor vía `shared_preferences: ^2.2.2` (resuelto 2.3.5) — declarado, sin usar |
| 🔤 **Tipografía planificada** | Fuentes personalizadas vía `google_fonts: ^4.0.4` (resuelto 4.0.5) — declarado, sin usar |
| 🤖 **Runner Android** | Activity de lanzamiento basada en `FlutterActivity`, paquete `com.example.projeto_3` |
| 🍏 **Runner iOS** | Lanzador basado en `FlutterAppDelegate`, workspace de Xcode en `ios/` |
| 🖥️ **Runner macOS** | Lanzador `FlutterAppDelegate` (`FlutterMacOS`), proyecto Xcode en `macos/` |
| 🪟 **Runner Windows** | Host `FlutterWindow` Win32 en C++ en `windows/runner/` |
| 🌐 **Runner Web** | `index.html` estático + `manifest.json` PWA en `web/` |
| 🧪 **Prueba generada** | `test/widget_test.dart`, la prueba de contador sin editar de `flutter create` |
| ⚠️ **Núcleo ausente** | Sin directorio `lib/`, sin `main.dart`, sin widgets, sin lógica de negocio en ningún lugar del repositorio |

---

</details>

## 🏗️ Arquitectura del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Diagrama de Módulos

```mermaid
flowchart TB
    subgraph MISSING["❌  AUSENTE — CAPA DE APLICACIÓN DART/FLUTTER (lib/)"]
        direction LR
        NOMAIN["🚫 lib/main.dart\n─────────────\nNo existe\nSin widget MyApp\nSin llamada runApp()"]
        NOSTATE["🚫 Estado / Pantallas\n─────────────\nSin StatefulWidget\nSin navegación\nSin UI más allá del predeterminado"]
    end

    subgraph DECLARED["📦  DEPENDENCIAS DECLARADAS  (pubspec.yaml, sin usar)"]
        direction LR
        SP["🗄️ shared_preferences\n^2.2.2 (resuelto 2.3.5)\n─────────────\nAlmacenamiento previsto\nNunca importado"]
        GF["🔤 google_fonts\n^4.0.4 (resuelto 4.0.5)\n─────────────\nTipografía prevista\nNunca importado"]
    end

    subgraph RUNNERS["🤖  RUNNERS DE PLATAFORMA  (reales, generados por flutter create)"]
        direction LR
        AND["🤖 Android\nMainActivity.kt\n─────────────\nFlutterActivity\ncom.example.projeto_3"]
        IOS["🍏 iOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        MAC["🖥️ macOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        WIN["🪟 Windows\nflutter_window.cpp\n─────────────\nWin32 FlutterWindow\nBuild CMake"]
        WEB["🌐 Web\nindex.html\n─────────────\nflutter_bootstrap.js\nPWA manifest.json"]
    end

    subgraph FWK["⚙️  MOTOR/SDK FLUTTER  (externo, no es código del proyecto)"]
        ENGINE["Flutter Engine\n─────────────\nRuntime Dart\nRenderizador Skia / Impeller\nRegistro de plugins"]
    end

    subgraph TEST["🧪  CAPA DE PRUEBAS"]
        WT["test/widget_test.dart\n─────────────\nimporta package:projeto_3/main.dart\nFALLA — archivo ausente"]
    end

    AND --> ENGINE
    IOS --> ENGINE
    MAC --> ENGINE
    WIN --> ENGINE
    WEB --> ENGINE
    ENGINE -.->|"cargaría"| NOMAIN
    NOMAIN -.->|"importaría"| SP
    NOMAIN -.->|"importaría"| GF
    WT -.->|"importa (roto)"| NOMAIN

    style MISSING fill:#3a1a1a,color:#fff,stroke:#e57373
    style DECLARED fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style RUNNERS fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style FWK fill:#1a3a1a,color:#fff,stroke:#4caf50
    style TEST fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Capas de Arquitectura

```mermaid
flowchart LR
    subgraph L1["🤖 Runners Nativos"]
        A1["Android · iOS · macOS\nHosts Windows · Web"]
    end
    subgraph L2["⚙️ Flutter Engine"]
        B1["Dart VM + Renderizador\n(SDK externo)"]
    end
    subgraph L3["❌ Aplicación (ausente)"]
        C1["lib/main.dart\nNo existe"]
    end
    subgraph L4["🗄️ Persistencia Prevista"]
        D1["SharedPreferences\nDeclarado, sin usar"]
    end

    L1 --> L2 --> L3 --> L4

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#B71C1C,color:#fff
    style L4 fill:#BF360C,color:#fff
```

> [!IMPORTANT]
> Los recuadros `L3`/`AUSENTE` anteriores no son una simplificación: son literales. `find . -type f` sobre este repositorio devuelve cero archivos bajo `lib/`, porque el directorio no existe.

---

</details>

## 🛠️ Stack Tecnológico

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

<table>
<thead>
<tr>
<th>Capa</th>
<th>Tecnología</th>
<th>Versión</th>
<th>Propósito</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2"><strong>🧠 Lenguaje / SDK</strong></td>
<td>Dart SDK</td>
<td>&gt;=3.6.1 &lt;4.0.0</td>
<td>Restricción declarada en <code>pubspec.yaml</code> <code>environment.sdk</code></td>
</tr>
<tr>
<td>Flutter SDK</td>
<td>&gt;=3.24.0 (de <code>pubspec.lock</code> <code>sdks.flutter</code>)</td>
<td>Framework y herramienta usados para compilar/ejecutar el proyecto</td>
</tr>
<tr>
<td rowspan="5"><strong>🤖 Runners de Plataforma</strong></td>
<td>Android (Kotlin + Gradle)</td>
<td>Gradle wrapper en <code>android/gradle/wrapper</code></td>
<td><code>MainActivity.kt</code>, <code>app/build.gradle</code>, namespace <code>com.example.projeto_3</code></td>
</tr>
<tr>
<td>iOS (Swift + Xcode)</td>
<td>Proyecto Xcode</td>
<td><code>AppDelegate.swift</code>, <code>Runner.xcodeproj</code>, configs <code>Flutter/</code> listas para CocoaPods</td>
</tr>
<tr>
<td>macOS (Swift + Xcode)</td>
<td>Proyecto Xcode</td>
<td><code>AppDelegate.swift</code> (FlutterMacOS), <code>Runner.xcworkspace</code></td>
</tr>
<tr>
<td>Windows (C++ + CMake)</td>
<td>Build CMake</td>
<td><code>flutter_window.cpp</code>, <code>win32_window.cpp</code>, <code>runner.exe.manifest</code></td>
</tr>
<tr>
<td>Web (HTML/JS)</td>
<td>PWA</td>
<td><code>index.html</code>, <code>manifest.json</code>, conjunto de íconos en <code>web/icons/</code></td>
</tr>
<tr>
<td rowspan="2"><strong>📦 Dependencias Declaradas (sin usar)</strong></td>
<td>shared_preferences</td>
<td>^2.2.2 declarado → 2.3.5 resuelto</td>
<td>Persistencia local clave-valor prevista — no se encontró ningún import en el repositorio</td>
</tr>
<tr>
<td>google_fonts</td>
<td>^4.0.4 declarado → 4.0.5 resuelto</td>
<td>Tipografía personalizada prevista — no se encontró ningún import en el repositorio</td>
</tr>
<tr>
<td rowspan="4"><strong>🔗 Transitivas (vía shared_preferences)</strong></td>
<td>shared_preferences_android</td>
<td>2.4.1</td>
<td>Implementación del canal de plataforma Android</td>
</tr>
<tr>
<td>shared_preferences_foundation</td>
<td>2.5.4</td>
<td>Implementación del canal de plataforma iOS/macOS</td>
</tr>
<tr>
<td>shared_preferences_windows / _linux</td>
<td>2.4.1 / 2.4.1</td>
<td>Implementaciones de escritorio basadas en archivos</td>
</tr>
<tr>
<td>shared_preferences_web</td>
<td>2.4.2</td>
<td>Implementación vía <code>window.localStorage</code> del navegador</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Pruebas</strong></td>
<td>flutter_test</td>
<td>Empaquetado con el SDK</td>
<td>Dependencia de desarrollo declarada; respalda el único archivo de prueba presente</td>
</tr>
<tr>
<td rowspan="1"><strong>🧹 Lint</strong></td>
<td>flutter_lints</td>
<td>referenciado en <code>analysis_options.yaml</code></td>
<td>Conjunto base de reglas del analyzer (no fijado en <code>pubspec.yaml</code> — ver Limitaciones Conocidas)</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Patrones de Diseño Aplicados

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

Dado que no hay código de aplicación, ninguno de los patrones clásicos de UI/gestión de estado (BLoC, Provider, MVVM, Repository, etc.) puede observarse. La tabla a continuación documenta los patrones estructurales que **sí** están realmente presentes en el andamio generado, además de los que la intención declarada implica una vez que se escriba `lib/`.

| Patrón | Dónde | Justificación |
|---------|-------|-----------|
| 🏭 **Salida de Plantilla / Generador** | Estructura completa del repositorio | Todo lo presente coincide literalmente con la plantilla predeterminada de `flutter create`, por plataforma |
| 🧩 **Puente de Canal de Plataforma** | Paquetes transitivos `shared_preferences_android`, `_foundation`, `_windows`, `_web` | Patrón de plugin federado: una API Dart, N backends específicos de plataforma |
| 🪟 **Host de Ventana Nativa** | `windows/runner/flutter_window.cpp`, `win32_window.cpp` | Envuelve el motor Flutter dentro de un bucle de mensajes Win32 nativo |
| 🏛️ **Delegate** | `ios/Runner/AppDelegate.swift`, `macos/Runner/AppDelegate.swift` | Subclase `FlutterAppDelegate` que posee los callbacks del ciclo de vida de la app |
| 🎬 **Host de Activity** | `android/.../MainActivity.kt` | Subclase `FlutterActivity` que aloja la vista Flutter dentro del ciclo de vida de Activity de Android |
| ⚙️ **Registro de Plugin Generado** | `GeneratedPluginRegistrant.java`, `GeneratedPluginRegistrant.swift`, `generated_plugin_registrant.cc` | Codegen en tiempo de compilación que conecta cada plugin declarado a cada runner nativo |
| ⬜ **Planificado: Instancia Singleton de Preferencias** | Estaría en `lib/main.dart` vía `SharedPreferences.getInstance()` | El patrón idiomático de acceso a la dependencia declarada — ausente |
| ⬜ **Planificado: UI Declarativa (árbol de widgets)** | Estaría en `lib/main.dart` vía `MyApp extends StatelessWidget` | Composición estándar de Flutter — ausente |

---

</details>

## 📁 Estructura del Proyecto

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

```
Projeto-Fluter-3/
│
├── 📄 pubspec.yaml                       # Manifiesto: nombre projeto_3, 2 deps declaradas, sin entrypoint lib/ garantizado
├── 📄 pubspec.lock                       # Grafo de dependencias resuelto (shared_preferences 2.3.5, google_fonts 4.0.5)
├── 📄 analysis_options.yaml              # Incluye package:flutter_lints/flutter.yaml, sin reglas personalizadas
├── 📄 .gitignore                         # Ignores estándar de Flutter
├── 📄 projeto_3.iml                      # Archivo de módulo IntelliJ/Android Studio
│
├── ❌ lib/                                # NO EXISTE — sin main.dart, sin código de aplicación alguno
│
├── 📂 test/
│   └── 📄 widget_test.dart               # ★ Prueba de contador generada — importa package:projeto_3/main.dart ausente
│
├── 📂 android/
│   ├── 📄 build.gradle                   # Script de build Gradle raíz
│   ├── 📄 settings.gradle                # Inclusión de módulos
│   ├── 📄 gradle.properties              # Flags AndroidX / JVM
│   ├── 📄 local.properties               # Ruta local del SDK (específica de la máquina)
│   ├── 📄 gradlew / gradlew.bat          # Lanzadores del Gradle wrapper
│   ├── 📂 gradle/wrapper/                # gradle-wrapper.jar + .properties
│   └── 📂 app/
│       ├── 📄 build.gradle               # Build del módulo: namespace com.example.projeto_3, minSdk=flutter.minSdkVersion
│       └── 📂 src/
│           ├── 📂 main/
│           │   ├── 📄 AndroidManifest.xml        # Declara MainActivity + intent filter LAUNCHER
│           │   ├── 📂 java/io/flutter/plugins/
│           │   │   └── GeneratedPluginRegistrant.java  # Autogenerado, conecta plugins
│           │   ├── 📂 kotlin/com/example/projeto_3/
│           │   │   └── MainActivity.kt               # ★ Runner Android completo (5 líneas)
│           │   └── 📂 res/                            # Fondo de lanzamiento, íconos mipmap, styles
│           ├── 📂 debug/AndroidManifest.xml      # Overlay de manifest del flavor debug
│           └── 📂 profile/AndroidManifest.xml    # Overlay de manifest del flavor profile
│
├── 📂 ios/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Runner iOS completo (13 líneas)
│   │   └── 📂 Assets.xcassets/           # Conjunto de íconos de la app
│   └── 📂 Flutter/                       # Archivos xcconfig, script de exportación de plugins
│
├── 📂 macos/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Runner macOS completo (13 líneas)
│   │   ├── 📄 MainFlutterWindow.swift    # Host NSWindow para la vista Flutter
│   │   └── 📂 Assets.xcassets/           # Conjunto de íconos de la app
│   ├── 📂 RunnerTests/
│   │   └── RunnerTests.swift             # Placeholder XCTest generado
│   └── 📂 Runner.xcodeproj/, Runner.xcworkspace/
│
├── 📂 windows/
│   ├── 📄 CMakeLists.txt                 # Build CMake de nivel superior
│   └── 📂 runner/
│       ├── 📄 flutter_window.cpp/.h      # ★ Host Win32 que embebe la vista Flutter
│       ├── 📄 main.cpp                   # Entrypoint de Windows (WinMain)
│       ├── 📄 win32_window.cpp/.h        # Clase base genérica de ventana Win32
│       └── 📄 Runner.rc, resources/      # Ícono de la app, recurso de versión
│
├── 📂 web/
│   ├── 📄 index.html                     # ★ Shell completo del runner web — carga flutter_bootstrap.js
│   ├── 📄 manifest.json                  # Manifiesto PWA (nombre projeto_3, tema #0175C2)
│   ├── 📄 favicon.png
│   └── 📂 icons/                         # Íconos PWA 192/512 + variantes maskable
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

---

</details>

## 📦 Módulos del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

Dado que `lib/` está ausente, no hay módulos de aplicación Dart que documentar. Las subsecciones a continuación cubren cada archivo fuente **real** del repositorio: los cinco runners de plataforma, el único archivo de prueba y — explícitamente — la capa ausente que debería existir.

### 🤖 Runner Android — `MainActivity.kt`

```kotlin
package com.example.projeto_3

import io.flutter.embedding.android.FlutterActivity

class MainActivity: FlutterActivity()
```

| Responsabilidad | Detalle |
|-----------------|--------|
| Clase | `MainActivity`, extiende `FlutterActivity`, cero overrides |
| Paquete | `com.example.projeto_3` |
| Registro en el manifest | `AndroidManifest.xml`, launch mode `singleTop`, `flutterEmbedding=2` |
| Total de líneas | 5 |

---

### 🍏 Runner iOS — `AppDelegate.swift`

| Responsabilidad | Detalle |
|-----------------|--------|
| Clase | `AppDelegate`, extiende `FlutterAppDelegate`, entrypoint `@main` |
| Override | `application(_:didFinishLaunchingWithOptions:)` — registra plugins generados, luego delega a `super` |
| Proyecto | `ios/Runner.xcodeproj`, configs en `ios/Flutter/*.xcconfig` |
| Total de líneas | 13 |

---

### 🖥️ Runner macOS — `AppDelegate.swift`

| Responsabilidad | Detalle |
|-----------------|--------|
| Clase | `AppDelegate`, extiende `FlutterAppDelegate` (FlutterMacOS) |
| Overrides | `applicationShouldTerminateAfterLastWindowClosed` → `true`; `applicationSupportsSecureRestorableState` → `true` |
| Archivo compañero | `MainFlutterWindow.swift` — la subclase `NSWindow` que realmente aloja la vista Flutter |
| Total de líneas | 13 |

---

### 🪟 Runner Windows — `flutter_window.cpp`

| Responsabilidad | Detalle |
|-----------------|--------|
| Clase | `FlutterWindow`, extiende `Win32Window` |
| `OnCreate()` | Construye `flutter::FlutterViewController`, registra plugins, muestra la ventana en el primer frame |
| `MessageHandler()` | Reenvía mensajes de Win32 al controller de Flutter; recarga fuentes del sistema en `WM_FONTCHANGE` |
| Entrypoint | `windows/runner/main.cpp` (`wWinMain`) |
| Total de líneas | 65 |

---

### 🌐 Runner Web — `index.html` + `manifest.json`

| Responsabilidad | Detalle |
|-----------------|--------|
| Bootstrap | `<script src="flutter_bootstrap.js" async>` — generado en tiempo de compilación, no versionado |
| Título / descripción | `projeto_3` / *"A new Flutter project."* (predeterminado de la plantilla, sin actualizar) |
| Manifiesto PWA | Visualización `standalone`, tema `#0175C2`, cuatro tamaños de ícono incluyendo variantes maskable |
| Shell de la app | Ningún HTML personalizado más allá del punto de montaje de Flutter — el resto es generado por el framework |

---

### 🧪 Prueba de Widget — `widget_test.dart`

| Responsabilidad | Detalle |
|-----------------|--------|
| Ubicación | `test/widget_test.dart` |
| Imports | `package:flutter/material.dart`, `package:flutter_test/flutter_test.dart`, **`package:projeto_3/main.dart`** |
| Cuerpo de la prueba | `pumpWidget(const MyApp())`, espera `'0'`, toca `Icons.add`, espera `'1'` — el smoke test de contador sin editar de `flutter create` |
| Estado real | **No compila.** `package:projeto_3/main.dart` no existe en este repositorio, por lo que `flutter test` falla en la etapa de análisis/compilación antes de que se ejecute ninguna aserción |

---

### ❌ Capa `lib/` Ausente

| Qué debería estar aquí | Por qué importa |
|----------------------|-----------------|
| `lib/main.dart` | Entrypoint; sin él, `flutter run` falla de inmediato con "Target file lib/main.dart not found" |
| Un widget `MyApp` (`StatelessWidget`/`StatefulWidget`) | Referenciado por nombre en `test/widget_test.dart`; no existe |
| Un punto de llamada a `SharedPreferences.getInstance()` | Cumpliría la dependencia declarada en `pubspec.yaml` y la descripción declarada del proyecto |
| Un uso de `GoogleFonts.<family>()` | Cumpliría la segunda dependencia declarada |
| Cualquier pantalla, formulario o contador/configuración persistida | No existe ninguno; el objetivo "demostrar SharedPreferences" está completamente incumplido en el código |

---

</details>

## 💼 Reglas de Negocio

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

No hay lógica de negocio en este repositorio: ningún archivo fuente Dart evalúa una regla, valida entradas o ramifica según estado almacenado, porque no existe ningún archivo fuente Dart fuera de la prueba rota. La tabla a continuación documenta lo que hoy cumple el papel de "reglas" (restricciones de empaquetado/compilación) y lo que la intención declarada implica una vez implementada.

### 📦 Restricciones Reales (presentes hoy)

| # | Regla | Aplicación |
|---|------|-------------|
| RN-01 | El nombre del paquete es fijo en `projeto_3` | Campo `name:` de `pubspec.yaml`; referenciado por el import de `test/widget_test.dart` |
| RN-02 | El SDK de Dart debe satisfacer `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk`, aplicado por `pub get` / `flutter pub get` |
| RN-03 | `shared_preferences` debe resolverse a `2.2.2 <= versión < 3.0.0` | Restricción caret `^2.2.2`; fijado en `2.3.5` en `pubspec.lock` |
| RN-04 | `google_fonts` debe resolverse a `4.0.4 <= versión < 5.0.0` | Restricción caret `^4.0.4`; fijado en `4.0.5` en `pubspec.lock` |
| RN-05 | La app no se publica | `publish_to: 'none'` en `pubspec.yaml` |

### ⬜ Reglas Planificadas (implícitas por la descripción de `pubspec.yaml`, no implementadas)

| # | Regla | Aplicación |
|---|------|-------------|
| RN-06 | Una preferencia/contador del usuario debería persistir entre reinicios de la app | Requeriría `SharedPreferences.setX()` / `getX()` en `lib/main.dart` — ausente |
| RN-07 | La UI debería renderizarse con una tipografía de Google Fonts en lugar de la predeterminada del sistema | Requeriría `GoogleFonts.<family>TextTheme()` conectado a un tema `MaterialApp` — ausente |

---

</details>

## ✅ Requisitos Funcionales

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

| ID | Requisito | Prioridad | Estado |
|----|-------------|----------|--------|
| **RF-01** | El proyecto debe declarar un manifiesto Flutter válido | 🔴 Alta | ✅ Implementado |
| **RF-02** | El proyecto debe resolver un grafo de dependencias consistente vía `pubspec.lock` | 🔴 Alta | ✅ Implementado |
| **RF-03** | El proyecto debe proveer una activity de lanzamiento Android | 🔴 Alta | ✅ Implementado |
| **RF-04** | El proyecto debe proveer un app delegate iOS | 🔴 Alta | ✅ Implementado |
| **RF-05** | El proyecto debe proveer un app delegate y host de ventana macOS | 🟡 Media | ✅ Implementado |
| **RF-06** | El proyecto debe proveer un host de ventana nativa Windows | 🟡 Media | ✅ Implementado |
| **RF-07** | El proyecto debe proveer un shell PWA web con manifiesto e íconos | 🟡 Media | ✅ Implementado |
| **RF-08** | El proyecto debe proveer un entrypoint `lib/main.dart` | 🔴 Alta | ⬜ Planificado |
| **RF-09** | La aplicación debe definir un widget raíz `MaterialApp`/`MyApp` | 🔴 Alta | ⬜ Planificado |
| **RF-10** | La aplicación debe renderizar al menos una pantalla | 🔴 Alta | ⬜ Planificado |
| **RF-11** | La aplicación debe leer un valor de `SharedPreferences` al iniciar | 🔴 Alta | ⬜ Planificado |
| **RF-12** | La aplicación debe escribir un valor en `SharedPreferences` ante una acción del usuario | 🔴 Alta | ⬜ Planificado |
| **RF-13** | La aplicación debe persistir el valor entre reinicios de la app | 🔴 Alta | ⬜ Planificado |
| **RF-14** | La aplicación debe aplicar una tipografía de Google Fonts a su tema | 🟡 Media | ⬜ Planificado |
| **RF-15** | La prueba de widget incluida debe compilar y pasar | 🔴 Alta | ⚠️ Parcial — el archivo existe, no compila |
| **RF-16** | El proyecto debe pasar el lint bajo `flutter_lints` | 🟡 Media | ⬜ Planificado — no verificable, sin código fuente para el lint |
| **RF-17** | El proyecto debe compilar un APK debug vía `flutter build apk --debug` | 🔴 Alta | ⬜ Planificado — falla sin `lib/main.dart` |
| **RF-18** | El proyecto debe compilar un paquete web de release vía `flutter build web` | 🟡 Media | ⬜ Planificado — falla sin `lib/main.dart` |
| **RF-19** | El proyecto debe exponer un ícono de app en cada plataforma objetivo | 🟢 Baja | ✅ Implementado (assets de ícono predeterminados de Flutter presentes) |
| **RF-20** | El proyecto no debe requerir permisos de red para demostrar persistencia local | 🟢 Baja | ✅ Implementado (ningún permiso `INTERNET` declarado) |

---

</details>

## ⚡ Requisitos No Funcionales

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

| ID | Categoría | Requisito | Objetivo |
|----|----------|-------------|--------|
| **RNF-01** | 🔧 Compilabilidad | `flutter pub get` debe tener éxito | 0 errores de resolución (verificado: `pubspec.lock` presente y consistente) |
| **RNF-02** | 🔧 Compilabilidad | `flutter run` debe iniciar la app | ⬜ Falla actualmente: "Target file lib/main.dart not found" |
| **RNF-03** | 🧪 Testeabilidad | `flutter test` debe compilar la suite de pruebas | ⬜ Falla actualmente en la etapa de análisis |
| **RNF-04** | 📦 Huella | Las dependencias directas declaradas permanecen mínimas | 2 (shared_preferences, google_fonts) — cumplido |
| **RNF-05** | 📱 Compatibilidad | Soportar 5 plataformas objetivo vía runners generados | Android, iOS, macOS, Windows, Web — todos presentes |
| **RNF-06** | 🔐 Privacidad | Ningún permiso de red declarado en Android | `INTERNET` ausente de `AndroidManifest.xml` — cumplido |
| **RNF-07** | 🧱 Mantenibilidad | La base de código debe permanecer pequeña y de propósito único, según su descripción | Actualmente 0 líneas de código de aplicación Dart |
| **RNF-08** | 🧹 Calidad de Código | El análisis estático debe pasar bajo `flutter_lints` | ⬜ No verificable — sin `lib/` para analizar |
| **RNF-09** | 🌍 Internacionalización | Las cadenas de la UI deberían ser externalizables | ⬜ N/A — no existe ninguna UI |
| **RNF-10** | ♿ Accesibilidad | Los widgets deberían llevar etiquetas semánticas | ⬜ N/A — no existe ningún widget |
| **RNF-11** | 🔁 Reproducibilidad | Las versiones de dependencias deben fijarse vía lockfile | `pubspec.lock` presente, 40 paquetes resueltos — cumplido |
| **RNF-12** | 🖥️ Paridad de Escritorio | Los runners Windows/macOS deben compilar contra el mismo entrypoint `lib/` que móvil | ⬜ No verificable — entrypoint ausente |
| **RNF-13** | 🌐 Paridad Web | El build web debe inicializar la misma app que los objetivos nativos | ⬜ No verificable — entrypoint ausente |

---

</details>

## 🗄️ Modelo de Datos

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

No hay base de datos, API ni modelo en memoria en este repositorio, porque no hay código de aplicación. Los únicos artefactos con forma de datos son el **grafo de dependencias resuelto** (`pubspec.lock`) y el almacenamiento clave-valor de SharedPreferences **previsto pero no implementado**, implícito en `pubspec.yaml`. Ambos se modelan a continuación, el segundo marcado explícitamente como planificado.

### Diagrama Entidad-Relación

```mermaid
erDiagram
    PUBSPEC ||--o{ RESOLVED_PACKAGE : "fija"
    RESOLVED_PACKAGE ||--o| PLATFORM_IMPL : "federa a"
    PUBSPEC ||--|| INTENDED_PREFS_STORE : "implica (no implementado)"

    PUBSPEC {
        string name "projeto_3"
        string description "A new Flutter project to demonstrate SharedPreferences."
        string version "1.0.0+1"
        string sdkConstraint ">=3.6.1 <4.0.0"
    }

    RESOLVED_PACKAGE {
        string name "shared_preferences | google_fonts | 38 transitivos"
        string versionConstraint "rango caret declarado en pubspec.yaml"
        string resolvedVersion "valor fijado en pubspec.lock"
        string source "hosted (pub.dev) | sdk"
    }

    PLATFORM_IMPL {
        string package "shared_preferences_android | _foundation | _windows | _linux | _web"
        string version "2.4.1 | 2.5.4 | 2.4.1 | 2.4.1 | 2.4.2"
    }

    INTENDED_PREFS_STORE {
        string key "no definida en ningún archivo fuente"
        string valueType "no definido en ningún archivo fuente"
        string status "PLANIFICADO — no existe lib/main.dart"
    }
```

### Instantánea de Dependencias Resueltas (de `pubspec.lock`)

| Paquete | Restricción | Resuelto | Fuente |
|---------|-----------|----------|--------|
| `shared_preferences` | `^2.2.2` | `2.3.5` | hosted, direct main |
| `google_fonts` | `^4.0.4` | `4.0.5` | hosted, direct main |
| `shared_preferences_android` | transitiva | `2.4.1` | hosted |
| `shared_preferences_foundation` | transitiva | `2.5.4` | hosted |
| `shared_preferences_web` | transitiva | `2.4.2` | hosted |
| `shared_preferences_windows` | transitiva | `2.4.1` | hosted |
| `shared_preferences_linux` | transitiva | `2.4.1` | hosted |
| `flutter` / `flutter_test` | SDK | `0.0.0` (empaquetado con el SDK) | sdk |
| Piso del SDK Dart / Flutter | `>=3.6.1 <4.0.0` / `>=3.24.0` | — | bloque `sdks:` |

### Forma Clave-Valor Prevista para SharedPreferences (planificado, no implementado)

| Campo | Tipo planificado | Estado |
|-------|-------------|--------|
| cualquier clave de preferencia | `String` | ⬜ No existe ningún nombre de clave en ninguna parte del repositorio |
| cualquier valor de preferencia | `bool` \| `int` \| `double` \| `String` \| `List<String>` | ⬜ No existe ninguna llamada `SharedPreferences.setX()` |
| backend de persistencia | Singleton `SharedPreferences` | ⬜ No existe ninguna llamada `SharedPreferences.getInstance()` |

---

</details>

## 🔄 Flujos del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

Ningún flujo a nivel de aplicación (navegación, cambio de estado, ciclo de persistencia) puede diagramarse a partir de comportamiento real, porque ninguno existe. Los flujos a continuación diagraman las dos cosas que realmente ocurren al interactuar con este repositorio: el intento de compilación/lanzamiento (y por qué falla), y la resolución de dependencias, que sí tiene éxito.

### Flujo de Intento de Lanzamiento de la App (`flutter run`)

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 Desarrollador
    participant CLI as 🛠️ CLI flutter
    participant PUB as 📦 pub (resolver)
    participant ENG as ⚙️ Flutter Engine
    participant LIB as ❌ lib/main.dart

    U->>CLI: flutter run
    CLI->>PUB: resolver dependencias (pubspec.lock)
    PUB-->>CLI: OK — 40 paquetes resueltos
    CLI->>ENG: localizar archivo objetivo lib/main.dart
    ENG->>LIB: intentar leer el entrypoint
    LIB-->>ENG: Archivo no encontrado
    ENG-->>CLI: Error — "Target file \"lib/main.dart\" not found"
    CLI-->>U: Build abortado, ninguna app lanzada
```

### Flujo de Resolución de Dependencias (`flutter pub get`) — exitoso

```mermaid
flowchart TD
    START([flutter pub get]) --> READ[Leer pubspec.yaml]
    READ --> CHECKSDK{SDK Dart\nen rango 3.6.1-4.0.0?}
    CHECKSDK -- No --> FAIL1([Abortar: SDK incompatible])
    CHECKSDK -- Sí --> RESOLVE[Resolver shared_preferences ^2.2.2\n+ google_fonts ^4.0.4\n+ grafo transitivo]
    RESOLVE --> LOCK[Escribir / verificar pubspec.lock]
    LOCK --> DONE([Éxito — 40 paquetes disponibles])

    style START fill:#1565C0,color:#fff
    style DONE fill:#2E7D32,color:#fff
    style FAIL1 fill:#B71C1C,color:#fff
```

### Ciclo Planificado de SharedPreferences (no implementado — estado objetivo)

```mermaid
stateDiagram-v2
    [*] --> AppStart
    AppStart --> LoadingPrefs: SharedPreferences.getInstance()
    LoadingPrefs --> Idle: valor leído (o predeterminado)
    Idle --> Saving: acción del usuario dispara setX()
    Saving --> Idle: escritura confirmada
    Idle --> AppRestart: proceso terminado
    AppRestart --> LoadingPrefs: el valor persiste en disco
    note right of LoadingPrefs
        Totalmente planificado.
        No existe lib/main.dart
        para implementar esta máquina de estados.
    end note
```

---

</details>

## 🔐 Seguridad

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Controles Implementados

| Control | Implementación | Efecto |
|---------|---------------|--------|
| 🌐 **Ningún permiso de red declarado** | `INTERNET` ausente de `android/app/src/main/AndroidManifest.xml` | El runner Android no puede hacer llamadas de red incluso después de agregar código, a menos que se agregue el permiso |
| 🔒 **Ningún SDK de terceros de analítica/anuncios** | Solo `shared_preferences` y `google_fonts` declarados en `pubspec.yaml` | Superficie de ataque / fuga de datos mínima por defecto |
| 📦 **Grafo de dependencias fijado** | `pubspec.lock` fija cada versión resuelta, incluyendo transitivas | Builds reproducibles; sin desviación silenciosa de versión |
| 🚫 **`publish_to: 'none'`** | `pubspec.yaml` | Evita la publicación accidental de este andamio en pub.dev |
| 🧾 **`.gitignore` estándar de Flutter** | `.gitignore` raíz | Mantiene `build/`, `.dart_tool/` y rutas locales del SDK fuera del control de versiones |

### Limitaciones de Seguridad Conocidas

> [!WARNING]
> Como la capa de aplicación no existe, la mayoría de las preocupaciones de seguridad convencionales (validación de entrada, autenticación, datos en tránsito) aún no son aplicables, pero la ausencia misma, junto con los archivos locales presentes, conlleva advertencias reales.

| Limitación | Riesgo | Ruta de mitigación |
|------------|------|-----------------|
| 🧑‍💻 **`android/local.properties` presente en el árbol de trabajo** | Contiene una ruta local del SDK específica de la máquina; si se llegara a confirmar, filtra la estructura local de archivos | Confirmar que permanece listado en `.gitignore` (lo está, por la plantilla predeterminada de Flutter) y que nunca se agrega a la fuerza |
| 🗄️ **El almacenamiento planificado de SharedPreferences no está cifrado por diseño** | `shared_preferences` persiste valores en texto plano en el dispositivo (o `localStorage` en web); inadecuado para secretos | Usar `flutter_secure_storage` en su lugar si algún valor futuro es sensible |
| 📛 **`applicationId` / `namespace` usan ambos el placeholder `com.example.projeto_3`** | Publicar bajo `com.example.*` es rechazado tanto por Play Store como por App Store | Cambiar el applicationId/bundle identifier antes de cualquier lanzamiento real |
| 🔓 **Android `exported="true"` en `MainActivity`** | Necesario para el intent filter de lanzamiento, pero combinado con futuros intent filters de deep-link podría ampliar la superficie de ataque | Revisar los componentes exportados nuevamente una vez que se agreguen `lib/` y cualquier manejo de intents |
| 🧪 **CI ejecuta análisis, pruebas y build, pero aún no puede pasar** | El workflow ejecuta `flutter analyze`, `flutter test` y build web; la falta de `lib/main.dart` interrumpe estos pasos | Implementar el entry point antes de considerar la CI lista para release |
| 🧬 **La dependencia del analizador usa un rango** | `flutter_lints: ^5.0.0` está declarado en `dev_dependencies`; el lockfile registra la versión resuelta | Revisar el lockfile al actualizar el SDK/toolchain |

---

</details>

## 🚀 Instalación & Ejecución

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Requisitos Previos

```bash
# Flutter SDK >= 3.24.0 (según pubspec.lock sdks.flutter)
flutter --version

# Dart SDK >=3.6.1 <4.0.0 viene empaquetado con el Flutter SDK correspondiente
dart --version

# Verificar la salud del toolchain para cada plataforma objetivo pretendida
flutter doctor -v
```

### Compilación

> [!WARNING]
> Cada comando a continuación fallará actualmente en la etapa de "localizar entrypoint", porque `lib/main.dart` no existe. Se documentan como los comandos reales y correctos para esta forma de proyecto — la corrección es agregar `lib/main.dart`, no cambiar estos comandos.

```bash
# Obtener y fijar dependencias — este paso tiene éxito hoy
flutter pub get

# Análisis estático — actualmente no reporta lib/ para analizar
flutter analyze

# APK Android debug — actualmente falla: "Target file lib/main.dart not found"
flutter build apk --debug

# Paquete web de release — mismo modo de falla
flutter build web

# Build de escritorio Windows — mismo modo de falla
flutter build windows

# Build de escritorio macOS (en un host Mac) — mismo modo de falla
flutter build macos
```

### Ejecución

```bash
# Listar dispositivos/emuladores disponibles
flutter devices

# Ejecutar en un dispositivo o emulador conectado — actualmente falla al buscar el entrypoint
flutter run

# Ejecutar en Chrome para depuración web — mismo modo de falla
flutter run -d chrome

# Ejecutar contra un archivo objetivo específico explícitamente (aún falla, archivo ausente)
flutter run -t lib/main.dart
```

**Para que este proyecto sea realmente ejecutable**, cree `lib/main.dart` con un `MaterialApp` mínimo (compatible con el nombre `MyApp` ya referenciado por `test/widget_test.dart`), y luego ejecute nuevamente los comandos anteriores.

### Objetivos de Plataforma / Scripts

| Objetivo | Propósito |
|--------|---------|
| `flutter pub get` | Resuelve y fija dependencias (funciona hoy) |
| `flutter analyze` | Ejecuta análisis estático contra `lib/` y `test/` (sin `lib/` para analizar hoy) |
| `flutter test` | Ejecuta la suite de pruebas de widget (falla en la compilación hoy) |
| `flutter build apk` / `appbundle` | Artefactos de release Android (bloqueado por la ausencia del entrypoint) |
| `flutter build ios` | Build de release iOS, requiere macOS + Xcode (bloqueado por la ausencia del entrypoint) |
| `flutter build web` | Paquete web estático en `build/web` (bloqueado por la ausencia del entrypoint) |
| `flutter build windows` | `.exe` de Windows vía CMake/MSBuild (bloqueado por la ausencia del entrypoint) |
| `flutter build macos` | `.app` de macOS vía Xcode (bloqueado por la ausencia del entrypoint) |

### Configuración de Compilación

| Ajuste | Valor | Declarado en |
|---------|-------|-------------|
| `name` | `projeto_3` | `pubspec.yaml` |
| `version` | `1.0.0+1` | `pubspec.yaml` |
| Rango del SDK Dart | `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk` |
| Piso del SDK Flutter | `>=3.24.0` | `pubspec.lock` `sdks.flutter` |
| `applicationId` / `namespace` Android | `com.example.projeto_3` | `android/app/build.gradle` |
| `compileSdk` / `minSdk` / `targetSdk` Android | Predeterminados provistos por Flutter (`flutter.compileSdkVersion`, etc.) | `android/app/build.gradle` |
| `sourceCompatibility` / `targetCompatibility` Android | Java 8 | `android/app/build.gradle` `compileOptions` |
| Firma Android (release) | Usa la configuración de firma debug | `android/app/build.gradle` `buildTypes.release` |

---

</details>

## 🧪 Pruebas Automatizadas

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Arquitectura de Pruebas

```mermaid
flowchart TB
    subgraph SUITE["🧪 test/ — el único conjunto de pruebas fuente presente"]
        WT["widget_test.dart\n─────────────\ntestWidgets 'Counter increments smoke test'\nimporta package:projeto_3/main.dart"]
    end
    subgraph MISSING["❌ Objetivo ausente"]
        MAIN["lib/main.dart\n─────────────\nNo existe"]
    end
    subgraph RESULT["🚫 Resultado"]
        FAIL["flutter test\n─────────────\nFalla en tiempo de compilación\n0 pruebas realmente ejecutadas"]
    end

    WT -->|importa| MAIN
    MAIN -.->|ausente| FAIL

    style SUITE fill:#1e3a5f,color:#fff
    style MISSING fill:#3a1a1a,color:#fff
    style RESULT fill:#B71C1C,color:#fff
```

| Conjunto fuente | Ubicación | Runtime | Estado |
|------------|----------|---------|--------|
| Prueba de widget | `test/widget_test.dart` | `flutter_test` en la Dart VM | ⚠️ Presente pero no compila — importa el `package:projeto_3/main.dart` ausente |
| Pruebas unitarias | — | — | ⬜ Ninguna presente |
| Pruebas de integración | — | — | ⬜ Ninguna presente, sin directorio `integration_test/` |
| Pruebas nativas de plataforma | `macos/RunnerTests/RunnerTests.swift` | XCTest (solo macOS) | Placeholder generado, no relacionado con la lógica de aplicación Dart |

### Ejecutando las Pruebas

```bash
# Intentar ejecutar la suite de pruebas de widget
flutter test
# Resultado esperado hoy: error de análisis/compilación —
# "Error: Error when reading 'lib/main.dart': No such file or directory"

# Una vez que existan lib/main.dart y MyApp, este se convierte en el comando correcto para verificarlos:
flutter test test/widget_test.dart -r expanded
```

### Lista de Verificación de Aceptación Manual

Dado que la app no puede compilarse ni lanzarse hoy, esta lista funciona también como la **definición de terminado** para un primer `lib/main.dart` funcional.

| # | Escenario | Resultado esperado |
|---|----------|-----------------|
| 1 | Ejecutar `flutter pub get` | Se completa con 0 errores (ya verdadero hoy) |
| 2 | Ejecutar `flutter analyze` tras agregar `lib/main.dart` | 0 problemas, o solo advertencias de lint |
| 3 | Ejecutar `flutter run -d chrome` | La app se lanza en una pestaña del navegador sin el error "target file not found" |
| 4 | Ejecutar `flutter test` | `widget_test.dart` compila y sus dos aserciones pasan |
| 5 | Reiniciar la app en frío dos veces seguidas | Un valor escrito en `SharedPreferences` en la ejecución 1 es legible en la ejecución 2 |
| 6 | Inspeccionar el texto renderizado | Al menos un widget `Text` usa un estilo `GoogleFonts.*`, no el predeterminado de la plataforma |
| 7 | Compilar `flutter build apk --debug` | Produce `app-debug.apk` sin errores |
| 8 | Compilar `flutter build web` | Produce un paquete `build/web` que se sirve sin errores de consola |

---

</details>

## 📊 Métricas & Monitorización

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Métricas del Código Base

| Métrica | Valor |
|--------|-------|
| Archivos de aplicación Dart (`lib/`) | **0** |
| Archivos de prueba Dart | 1 (`test/widget_test.dart`, no compila) |
| Líneas de código de aplicación Dart | 0 |
| Líneas de código de prueba Dart | 31 |
| Dependencias directas declaradas | 2 (`shared_preferences`, `google_fonts`) |
| Total de paquetes resueltos (`pubspec.lock`) | 40 |
| Archivos fuente de runner de plataforma | 5 (`MainActivity.kt`, `AppDelegate.swift` iOS, `AppDelegate.swift` macOS, `flutter_window.cpp`, `index.html`) |
| Plataformas objetivo con andamio | 5 (Android, iOS, macOS, Windows, Web) |
| Assets de ícono de app declarados | 5 densidades mipmap de Android + conjuntos de íconos iOS/macOS/web |

### Señales de Runtime

| Señal | Fuente | Dónde observar |
|--------|--------|------------------|
| Resultado de la resolución de dependencias | `flutter pub get` | Código de salida + output de la terminal |
| Error de entrypoint ausente | `flutter run`, `flutter build *` | "Target file \"lib/main.dart\" not found" en el output de la terminal |
| Falla de compilación de prueba | `flutter test` | Error del analyzer Dart referenciando `package:projeto_3/main.dart` |
| Salud del toolchain | `flutter doctor -v` | Marcas de correcto/incorrecto por plataforma |

### Comandos de Diagnóstico Útiles

```bash
# Confirmar que lib/ realmente no existe (PowerShell)
Test-Path .\lib

# Confirmar que lib/ realmente no existe (bash)
[ -d lib ] && echo "lib/ existe" || echo "lib/ está ausente"

# Contar archivos Dart en cualquier lugar del repositorio
Get-ChildItem -Recurse -Filter *.dart | Measure-Object | Select-Object -ExpandProperty Count

# Inspeccionar el árbol completo de dependencias resueltas
flutter pub deps

# Verificar dependencias desactualizadas / actualizaciones disponibles para las dos dependencias directas
flutter pub outdated
```

### Códigos de Resultado Estandarizados (intentos de build/prueba)

| Código / Señal | Significado |
|------|---------|
| `0` (de `flutter pub get`) | Resolución de dependencias exitosa |
| Distinto de cero (de `flutter run` / `flutter build *`) | Abortado — entrypoint objetivo `lib/main.dart` no encontrado |
| Distinto de cero (de `flutter test`) | Abortado — el analyzer no puede resolver `package:projeto_3/main.dart` |
| `flutter doctor` `[✓]` | Componente del toolchain saludable |
| `flutter doctor` `[✗]` | Componente del toolchain ausente o mal configurado |

---

</details>

## ⚠️ Limitaciones Conocidas

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

> [!IMPORTANT]
> Este repositorio es un **andamio Flutter, no una aplicación funcional**. Su directorio `lib/`, que debería contener cada línea de código de aplicación Dart, no existe. Este es el hecho más importante sobre el proyecto y se declara aquí de forma directa: `flutter run`, `flutter build *` y `flutter test` fallan todos hoy por esta razón.

| Categoría | Problema | Estado |
|----------|-------|--------|
| 🚫 **Entrypoint ausente** | Sin `lib/main.dart`, la app no puede lanzarse en ninguna plataforma | ⚠️ Abierto — máxima prioridad |
| 🧪 **Suite de pruebas rota** | `test/widget_test.dart` importa `package:projeto_3/main.dart`, que no existe; `flutter test` falla en tiempo de compilación | ⚠️ Abierto |
| 🗄️ **Dependencia declarada sin usar** | `shared_preferences` se resuelve (`2.3.5`) pero nunca se importa en ninguna parte del repositorio | ⚠️ Abierto |
| 🔤 **Dependencia declarada sin usar** | `google_fonts` se resuelve (`4.0.5`) pero nunca se importa en ninguna parte del repositorio | ⚠️ Abierto |
| 📛 **ID de aplicación de marcador de posición** | `com.example.projeto_3` se usa tanto para el `applicationId` de Android como para el andamio del bundle iOS; la publicación en tiendas requeriría cambiarlo | ⚠️ Abierto |
| 🧹 **`flutter_lints` no fijado** | `analysis_options.yaml` incluye `package:flutter_lints/flutter.yaml`, pero el paquete está ausente de `pubspec.yaml` `dev_dependencies` | ⚠️ Abierto |
| 🌐 **Metadatos web genéricos** | `web/index.html` y `web/manifest.json` aún llevan la descripción predeterminada `"A new Flutter project."`, no la descripción de demo de SharedPreferences de `pubspec.yaml` | ⚠️ Abierto |
| 🔐 **Firma debug usada en builds Android de release** | `android/app/build.gradle` establece `signingConfig = signingConfigs.debug` para el tipo de build `release` | ⚠️ Abierto — debe reemplazarse antes de cualquier lanzamiento real |
| 🧾 **Ninguna configuración de CI presente** | No se encontró ningún `.github/workflows/` ni otra definición de CI en el repositorio | ⚠️ Abierto |
| 📄 **La documentación anterior exageraba la funcionalidad** | Revisiones anteriores de este README describían pantallas y reglas de negocio basadas en SharedPreferences que no existen en el código fuente; esta revisión reemplaza esas afirmaciones por el estado verificado anterior | ✅ Corregido (en esta revisión) |
| 🖥️ **Artefactos de build de escritorio/web excluidos intencionalmente** | `build/`, `.dart_tool/` y los directorios `ephemeral/` de plataforma están en `.gitignore` | ➕ Intencional — práctica estándar de Flutter |

> [!TIP]
> El siguiente paso de mayor valor es escribir `lib/main.dart`: un `MaterialApp` mínimo envuelto en un widget `MyApp` (para satisfacer el import de prueba ya existente), leyendo y escribiendo un valor vía `SharedPreferences.getInstance()`, y estilizando al menos un widget `Text` con `GoogleFonts`. Ese único archivo convertiría cada requisito ⬜ Planificado anterior en un ✅ o ⚠️ verificable, y haría que `flutter run`, `flutter test` y cada comando `flutter build *` tuvieran éxito realmente.

</details>

---

<div align="center">

---

### 📦 Projeto-Fluter-3

*Un andamio a la espera de su primera línea de Dart*

[![Flutter](https://img.shields.io/badge/Construido%20con-flutter%20create-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Lenguaje-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev/)
[![Estado](https://img.shields.io/badge/lib%2F-Ausente-E53935?style=flat-square)]()
[![Intención](https://img.shields.io/badge/Intenci%C3%B3n-Demo%20SharedPreferences-13B9FD?style=flat-square)]()

<br/>

```
"Un manifiesto es una promesa, no una prueba.
 Este todavía espera el código que la cumpla."
```

</div>
