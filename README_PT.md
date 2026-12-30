<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-README.md-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-Atual-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-README__ES.md-C60B1E?style=for-the-badge)](README_ES.md)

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
        Scaffold Multi-Plataforma Flutter — Demo de SharedPreferences (Não Construído)
```

---

[![Flutter](https://img.shields.io/badge/Flutter-%3E%3D3.24.0-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart%20SDK-%3E%3D3.6.1%20%3C4.0.0-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![shared_preferences](https://img.shields.io/badge/shared__preferences-2.3.5-13B9FD?style=for-the-badge)](https://pub.dev/packages/shared_preferences)
[![google_fonts](https://img.shields.io/badge/google__fonts-4.0.5-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white)](https://pub.dev/packages/google_fonts)
[![Plataformas](https://img.shields.io/badge/Plataformas-Android%20|%20iOS%20|%20Web%20|%20Windows%20|%20macOS-8B5CF6?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Apenas%20Scaffold-E53935?style=for-the-badge)]()

<br/>

> **Um scaffold multi-plataforma gerado por `flutter create`, cujo propósito declarado**
> é demonstrar SharedPreferences, mas cujo diretório de código `lib/` nunca foi escrito.

<br/>

![lib/ arquivos](https://img.shields.io/badge/arquivos%20em%20lib%2F-0-E53935?style=flat-square)
![Runners de plataforma](https://img.shields.io/badge/Runners%20de%20plataforma-5-10B981?style=flat-square)
![Deps declaradas](https://img.shields.io/badge/Depend%C3%AAncias%20declaradas-2-FCC624?style=flat-square)
![Arquivos de teste](https://img.shields.io/badge/Arquivos%20de%20teste-1%20(quebrado)-E53935?style=flat-square)

</div>

---

## 📑 Índice

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ Sistema**
- [Visão Geral](#-visão-geral)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)
- [Stack Tecnológica](#-stack-tecnológica)
- [Padrões de Projeto](#-padrões-de-projeto-aplicados)
- [Estrutura do Projeto](#-estrutura-do-projeto)

**📦 Módulos**
- [Runner Android](#-runner-android--mainactivitykt)
- [Runner iOS](#-runner-ios--appdelegateswift)
- [Runner macOS](#-runner-macos--appdelegateswift)
- [Runner Windows](#-runner-windows--flutter_windowcpp)
- [Runner Web](#-runner-web--indexhtml--manifestjson)
- [Teste de Widget](#-teste-de-widget--widget_testdart)
- [Camada lib/ Ausente](#-camada-lib-ausente)

</td>
<td valign="top" width="50%">

**💼 Negócio**
- [Regras de Negócio](#-regras-de-negócio)
- [Requisitos Funcionais](#-requisitos-funcionais)
- [Requisitos Não Funcionais](#-requisitos-não-funcionais)

**📐 Design**
- [Modelo de Dados](#-modelo-de-dados)
- [Fluxos do Sistema](#-fluxos-do-sistema)

**🔐 Segurança & Operações**
- [Segurança](#-segurança)
- [Instalação & Execução](#-instalação--execução)
- [Testes Automatizados](#-testes-automatizados)
- [Métricas & Monitoramento](#-métricas--monitoramento)
- [Limitações Conhecidas](#-limitações-conhecidas)

</td>
</tr>
</table>

---

</details>

## 🌟 Visão Geral

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

**Projeto-Fluter-3** (nome do pacote `projeto_3`) é um projeto Flutter cujo `pubspec.yaml` declara seu propósito em uma linha: *"A new Flutter project to demonstrate SharedPreferences."* O manifesto declara `shared_preferences: ^2.2.2` e `google_fonts: ^4.0.4` como dependências diretas, além da dependência de desenvolvimento padrão `flutter_test`.

Entretanto, o repositório, como está hoje, **não contém nenhum diretório `lib/`**. Não existe `main.dart`, não existe widget `MyApp`, não existe tela, não há uso de `SharedPreferences.getInstance()` e não há uso de `GoogleFonts`. O que existe é exatamente o que `flutter create --platforms=android,ios,web,windows,macos` produz antes de qualquer linha de código de aplicação ser adicionada: os runners nativos por plataforma (`android/`, `ios/`, `macos/`, `windows/`, `web/`), a infraestrutura de build Gradle/Xcode/CMake que os envolve, e um único arquivo de teste gerado, `test/widget_test.dart`, que ainda importa o template do contador (`package:projeto_3/main.dart`), o qual não existe neste repositório.

Este README documenta o projeto **como ele realmente existe em disco**: um scaffold multi-plataforma com uma intenção declarada, porém não implementada. Cada seção abaixo que normalmente descreveria comportamento de aplicação, descreve em vez disso ou a infraestrutura real dos runners nativos que acompanha todo projeto Flutter, ou o comportamento planejado de SharedPreferences/Google Fonts implícito em `pubspec.yaml`, explicitamente marcado como **não implementado**.

### 🎯 Objetivos do Sistema

| Objetivo | Descrição |
|-----------|-------------|
| 📦 **Intenção declarada** | Descrição do `pubspec.yaml`: demonstrar persistência com `SharedPreferences` no Flutter |
| 🗄️ **Persistência planejada** | Armazenamento local chave-valor via `shared_preferences: ^2.2.2` (resolvido 2.3.5) — declarado, não usado |
| 🔤 **Tipografia planejada** | Fontes customizadas via `google_fonts: ^4.0.4` (resolvido 4.0.5) — declarado, não usado |
| 🤖 **Runner Android** | Activity de lançamento baseada em `FlutterActivity`, pacote `com.example.projeto_3` |
| 🍏 **Runner iOS** | Lançador baseado em `FlutterAppDelegate`, workspace Xcode em `ios/` |
| 🖥️ **Runner macOS** | Lançador `FlutterAppDelegate` (`FlutterMacOS`), projeto Xcode em `macos/` |
| 🪟 **Runner Windows** | Host `FlutterWindow` Win32 em C++ em `windows/runner/` |
| 🌐 **Runner Web** | `index.html` estático + `manifest.json` PWA em `web/` |
| 🧪 **Teste gerado** | `test/widget_test.dart`, o teste de contador não editado do `flutter create` |
| ⚠️ **Núcleo ausente** | Sem diretório `lib/`, sem `main.dart`, sem widgets, sem lógica de negócio em lugar algum do repositório |

---

</details>

## 🏗️ Arquitetura do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Diagrama de Módulos

```mermaid
flowchart TB
    subgraph MISSING["❌  AUSENTE — CAMADA DE APLICAÇÃO DART/FLUTTER (lib/)"]
        direction LR
        NOMAIN["🚫 lib/main.dart\n─────────────\nNão existe\nSem widget MyApp\nSem chamada runApp()"]
        NOSTATE["🚫 Estado / Telas\n─────────────\nSem StatefulWidget\nSem navegação\nSem UI além do padrão"]
    end

    subgraph DECLARED["📦  DEPENDÊNCIAS DECLARADAS  (pubspec.yaml, não usadas)"]
        direction LR
        SP["🗄️ shared_preferences\n^2.2.2 (resolvido 2.3.5)\n─────────────\nArmazenamento pretendido\nNunca importado"]
        GF["🔤 google_fonts\n^4.0.4 (resolvido 4.0.5)\n─────────────\nTipografia pretendida\nNunca importado"]
    end

    subgraph RUNNERS["🤖  RUNNERS DE PLATAFORMA  (reais, gerados pelo flutter create)"]
        direction LR
        AND["🤖 Android\nMainActivity.kt\n─────────────\nFlutterActivity\ncom.example.projeto_3"]
        IOS["🍏 iOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        MAC["🖥️ macOS\nAppDelegate.swift\n─────────────\nFlutterAppDelegate\nRunner.xcodeproj"]
        WIN["🪟 Windows\nflutter_window.cpp\n─────────────\nWin32 FlutterWindow\nBuild CMake"]
        WEB["🌐 Web\nindex.html\n─────────────\nflutter_bootstrap.js\nPWA manifest.json"]
    end

    subgraph FWK["⚙️  ENGINE/SDK FLUTTER  (externo, não é código do projeto)"]
        ENGINE["Flutter Engine\n─────────────\nRuntime Dart\nRenderizador Skia / Impeller\nRegistro de plugins"]
    end

    subgraph TEST["🧪  CAMADA DE TESTE"]
        WT["test/widget_test.dart\n─────────────\nimporta package:projeto_3/main.dart\nFALHA — arquivo ausente"]
    end

    AND --> ENGINE
    IOS --> ENGINE
    MAC --> ENGINE
    WIN --> ENGINE
    WEB --> ENGINE
    ENGINE -.->|"carregaria"| NOMAIN
    NOMAIN -.->|"importaria"| SP
    NOMAIN -.->|"importaria"| GF
    WT -.->|"importa (quebrado)"| NOMAIN

    style MISSING fill:#3a1a1a,color:#fff,stroke:#e57373
    style DECLARED fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style RUNNERS fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style FWK fill:#1a3a1a,color:#fff,stroke:#4caf50
    style TEST fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Camadas de Arquitetura

```mermaid
flowchart LR
    subgraph L1["🤖 Runners Nativos"]
        A1["Android · iOS · macOS\nHosts Windows · Web"]
    end
    subgraph L2["⚙️ Flutter Engine"]
        B1["Dart VM + Renderizador\n(SDK externo)"]
    end
    subgraph L3["❌ Aplicação (ausente)"]
        C1["lib/main.dart\nNão existe"]
    end
    subgraph L4["🗄️ Persistência Pretendida"]
        D1["SharedPreferences\nDeclarado, não usado"]
    end

    L1 --> L2 --> L3 --> L4

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#B71C1C,color:#fff
    style L4 fill:#BF360C,color:#fff
```

> [!IMPORTANT]
> As caixas `L3`/`AUSENTE` acima não são uma simplificação — são literais. `find . -type f` sobre este repositório retorna zero arquivos sob `lib/`, porque o diretório não existe.

---

</details>

## 🛠️ Stack Tecnológica

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

<table>
<thead>
<tr>
<th>Camada</th>
<th>Tecnologia</th>
<th>Versão</th>
<th>Propósito</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2"><strong>🧠 Linguagem / SDK</strong></td>
<td>Dart SDK</td>
<td>&gt;=3.6.1 &lt;4.0.0</td>
<td>Restrição declarada em <code>pubspec.yaml</code> <code>environment.sdk</code></td>
</tr>
<tr>
<td>Flutter SDK</td>
<td>&gt;=3.24.0 (de <code>pubspec.lock</code> <code>sdks.flutter</code>)</td>
<td>Framework e ferramenta usados para construir/executar o projeto</td>
</tr>
<tr>
<td rowspan="5"><strong>🤖 Runners de Plataforma</strong></td>
<td>Android (Kotlin + Gradle)</td>
<td>Gradle wrapper em <code>android/gradle/wrapper</code></td>
<td><code>MainActivity.kt</code>, <code>app/build.gradle</code>, namespace <code>com.example.projeto_3</code></td>
</tr>
<tr>
<td>iOS (Swift + Xcode)</td>
<td>Projeto Xcode</td>
<td><code>AppDelegate.swift</code>, <code>Runner.xcodeproj</code>, configs <code>Flutter/</code> prontas para CocoaPods</td>
</tr>
<tr>
<td>macOS (Swift + Xcode)</td>
<td>Projeto Xcode</td>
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
<td><code>index.html</code>, <code>manifest.json</code>, conjunto de ícones em <code>web/icons/</code></td>
</tr>
<tr>
<td rowspan="2"><strong>📦 Dependências Declaradas (não usadas)</strong></td>
<td>shared_preferences</td>
<td>^2.2.2 declarado → 2.3.5 resolvido</td>
<td>Persistência local chave-valor pretendida — nenhum import encontrado no repositório</td>
</tr>
<tr>
<td>google_fonts</td>
<td>^4.0.4 declarado → 4.0.5 resolvido</td>
<td>Tipografia customizada pretendida — nenhum import encontrado no repositório</td>
</tr>
<tr>
<td rowspan="4"><strong>🔗 Transitivas (via shared_preferences)</strong></td>
<td>shared_preferences_android</td>
<td>2.4.1</td>
<td>Implementação do canal de plataforma Android</td>
</tr>
<tr>
<td>shared_preferences_foundation</td>
<td>2.5.4</td>
<td>Implementação do canal de plataforma iOS/macOS</td>
</tr>
<tr>
<td>shared_preferences_windows / _linux</td>
<td>2.4.1 / 2.4.1</td>
<td>Implementações desktop baseadas em arquivo</td>
</tr>
<tr>
<td>shared_preferences_web</td>
<td>2.4.2</td>
<td>Implementação via <code>window.localStorage</code> do navegador</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Testes</strong></td>
<td>flutter_test</td>
<td>Empacotado com o SDK</td>
<td>Dependência de dev declarada; suporta o único arquivo de teste presente</td>
</tr>
<tr>
<td rowspan="1"><strong>🧹 Lint</strong></td>
<td>flutter_lints</td>
<td>referenciado em <code>analysis_options.yaml</code></td>
<td>Conjunto base de regras do analyzer (não fixado em <code>pubspec.yaml</code> — ver Limitações Conhecidas)</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Padrões de Projeto Aplicados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Como não há código de aplicação, nenhum dos padrões clássicos de UI/gerenciamento de estado (BLoC, Provider, MVVM, Repository etc.) pode ser observado. A tabela abaixo documenta os padrões estruturais que **estão** realmente presentes no scaffold gerado, além dos que a intenção declarada implica uma vez que `lib/` seja escrito.

| Padrão | Onde | Justificativa |
|---------|-------|-----------|
| 🏭 **Saída de Template / Gerador** | Estrutura inteira do repositório | Tudo o que existe corresponde literalmente ao template padrão do `flutter create`, por plataforma |
| 🧩 **Ponte de Canal de Plataforma** | Pacotes transitivos `shared_preferences_android`, `_foundation`, `_windows`, `_web` | Padrão de plugin federado: uma API Dart, N backends específicos de plataforma |
| 🪟 **Host de Janela Nativa** | `windows/runner/flutter_window.cpp`, `win32_window.cpp` | Envolve o Flutter engine dentro de um loop de mensagens Win32 nativo |
| 🏛️ **Delegate** | `ios/Runner/AppDelegate.swift`, `macos/Runner/AppDelegate.swift` | Subclasse `FlutterAppDelegate` que possui os callbacks de ciclo de vida do app |
| 🎬 **Host de Activity** | `android/.../MainActivity.kt` | Subclasse `FlutterActivity` que hospeda a view Flutter dentro do ciclo de vida de Activity do Android |
| ⚙️ **Registro de Plugin Gerado** | `GeneratedPluginRegistrant.java`, `GeneratedPluginRegistrant.swift`, `generated_plugin_registrant.cc` | Codegen em tempo de build que conecta cada plugin declarado a cada runner nativo |
| ⬜ **Planejado: Instância Singleton de Preferências** | Estaria em `lib/main.dart` via `SharedPreferences.getInstance()` | O padrão idiomático de acesso à dependência declarada — ausente |
| ⬜ **Planejado: UI Declarativa (árvore de widgets)** | Estaria em `lib/main.dart` via `MyApp extends StatelessWidget` | Composição padrão do Flutter — ausente |

---

</details>

## 📁 Estrutura do Projeto

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

```
Projeto-Fluter-3/
│
├── 📄 pubspec.yaml                       # Manifesto: nome projeto_3, 2 deps declaradas, sem entrypoint lib/ garantido
├── 📄 pubspec.lock                       # Grafo de dependências resolvido (shared_preferences 2.3.5, google_fonts 4.0.5)
├── 📄 analysis_options.yaml              # Inclui package:flutter_lints/flutter.yaml, sem regras customizadas
├── 📄 .gitignore                         # Ignores padrão do Flutter
├── 📄 projeto_3.iml                      # Arquivo de módulo IntelliJ/Android Studio
│
├── ❌ lib/                                # NÃO EXISTE — sem main.dart, sem código de aplicação algum
│
├── 📂 test/
│   └── 📄 widget_test.dart               # ★ Teste de contador gerado — importa package:projeto_3/main.dart ausente
│
├── 📂 android/
│   ├── 📄 build.gradle                   # Script de build Gradle raiz
│   ├── 📄 settings.gradle                # Inclusão de módulos
│   ├── 📄 gradle.properties              # Flags AndroidX / JVM
│   ├── 📄 local.properties               # Caminho local do SDK (específico da máquina)
│   ├── 📄 gradlew / gradlew.bat          # Launchers do Gradle wrapper
│   ├── 📂 gradle/wrapper/                # gradle-wrapper.jar + .properties
│   └── 📂 app/
│       ├── 📄 build.gradle               # Build do módulo: namespace com.example.projeto_3, minSdk=flutter.minSdkVersion
│       └── 📂 src/
│           ├── 📂 main/
│           │   ├── 📄 AndroidManifest.xml        # Declara MainActivity + intent filter LAUNCHER
│           │   ├── 📂 java/io/flutter/plugins/
│           │   │   └── GeneratedPluginRegistrant.java  # Auto-gerado, conecta plugins
│           │   ├── 📂 kotlin/com/example/projeto_3/
│           │   │   └── MainActivity.kt               # ★ Runner Android inteiro (5 linhas)
│           │   └── 📂 res/                            # Fundo de lançamento, ícones mipmap, styles
│           ├── 📂 debug/AndroidManifest.xml      # Overlay de manifest do flavor debug
│           └── 📂 profile/AndroidManifest.xml    # Overlay de manifest do flavor profile
│
├── 📂 ios/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Runner iOS inteiro (13 linhas)
│   │   └── 📂 Assets.xcassets/           # Conjunto de ícones do app
│   └── 📂 Flutter/                       # Arquivos xcconfig, script de export de plugins
│
├── 📂 macos/
│   ├── 📂 Runner/
│   │   ├── 📄 AppDelegate.swift          # ★ Runner macOS inteiro (13 linhas)
│   │   ├── 📄 MainFlutterWindow.swift    # Host NSWindow para a view Flutter
│   │   └── 📂 Assets.xcassets/           # Conjunto de ícones do app
│   ├── 📂 RunnerTests/
│   │   └── RunnerTests.swift             # Placeholder XCTest gerado
│   └── 📂 Runner.xcodeproj/, Runner.xcworkspace/
│
├── 📂 windows/
│   ├── 📄 CMakeLists.txt                 # Build CMake de nível superior
│   └── 📂 runner/
│       ├── 📄 flutter_window.cpp/.h      # ★ Host Win32 que embute a view Flutter
│       ├── 📄 main.cpp                   # Entrypoint do Windows (WinMain)
│       ├── 📄 win32_window.cpp/.h        # Classe base genérica de janela Win32
│       └── 📄 Runner.rc, resources/      # Ícone do app, resource de versão
│
├── 📂 web/
│   ├── 📄 index.html                     # ★ Shell inteiro do runner web — carrega flutter_bootstrap.js
│   ├── 📄 manifest.json                  # Manifesto PWA (nome projeto_3, tema #0175C2)
│   ├── 📄 favicon.png
│   └── 📂 icons/                         # Ícones PWA 192/512 + variantes maskable
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

---

</details>

## 📦 Módulos do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Como `lib/` está ausente, não há módulos de aplicação Dart para documentar. As subseções abaixo cobrem todo arquivo-fonte **real** do repositório: os cinco runners de plataforma, o único arquivo de teste e — explicitamente — a camada ausente que deveria existir.

### 🤖 Runner Android — `MainActivity.kt`

```kotlin
package com.example.projeto_3

import io.flutter.embedding.android.FlutterActivity

class MainActivity: FlutterActivity()
```

| Responsabilidade | Detalhe |
|-----------------|--------|
| Classe | `MainActivity`, estende `FlutterActivity`, zero overrides |
| Pacote | `com.example.projeto_3` |
| Registro no manifest | `AndroidManifest.xml`, launch mode `singleTop`, `flutterEmbedding=2` |
| Total de linhas | 5 |

---

### 🍏 Runner iOS — `AppDelegate.swift`

| Responsabilidade | Detalhe |
|-----------------|--------|
| Classe | `AppDelegate`, estende `FlutterAppDelegate`, entrypoint `@main` |
| Override | `application(_:didFinishLaunchingWithOptions:)` — registra plugins gerados, depois delega para `super` |
| Projeto | `ios/Runner.xcodeproj`, configs em `ios/Flutter/*.xcconfig` |
| Total de linhas | 13 |

---

### 🖥️ Runner macOS — `AppDelegate.swift`

| Responsabilidade | Detalhe |
|-----------------|--------|
| Classe | `AppDelegate`, estende `FlutterAppDelegate` (FlutterMacOS) |
| Overrides | `applicationShouldTerminateAfterLastWindowClosed` → `true`; `applicationSupportsSecureRestorableState` → `true` |
| Arquivo companheiro | `MainFlutterWindow.swift` — a subclasse `NSWindow` que de fato hospeda a view Flutter |
| Total de linhas | 13 |

---

### 🪟 Runner Windows — `flutter_window.cpp`

| Responsabilidade | Detalhe |
|-----------------|--------|
| Classe | `FlutterWindow`, estende `Win32Window` |
| `OnCreate()` | Constrói `flutter::FlutterViewController`, registra plugins, mostra a janela no primeiro frame |
| `MessageHandler()` | Encaminha mensagens Win32 para o controller Flutter; recarrega fontes do sistema em `WM_FONTCHANGE` |
| Entrypoint | `windows/runner/main.cpp` (`wWinMain`) |
| Total de linhas | 65 |

---

### 🌐 Runner Web — `index.html` + `manifest.json`

| Responsabilidade | Detalhe |
|-----------------|--------|
| Bootstrap | `<script src="flutter_bootstrap.js" async>` — gerado em tempo de build, não versionado |
| Título / descrição | `projeto_3` / *"A new Flutter project."* (padrão do template, não atualizado) |
| Manifesto PWA | Exibição `standalone`, tema `#0175C2`, quatro tamanhos de ícone incluindo variantes maskable |
| Shell do app | Nenhum HTML customizado além do ponto de montagem do Flutter — o resto é gerado pelo framework |

---

### 🧪 Teste de Widget — `widget_test.dart`

| Responsabilidade | Detalhe |
|-----------------|--------|
| Localização | `test/widget_test.dart` |
| Imports | `package:flutter/material.dart`, `package:flutter_test/flutter_test.dart`, **`package:projeto_3/main.dart`** |
| Corpo do teste | `pumpWidget(const MyApp())`, espera `'0'`, toca `Icons.add`, espera `'1'` — o smoke test de contador não editado do `flutter create` |
| Status real | **Não compila.** `package:projeto_3/main.dart` não existe neste repositório, então `flutter test` falha na etapa de análise/compilação antes de qualquer asserção rodar |

---

### ❌ Camada `lib/` Ausente

| O que deveria estar aqui | Por que importa |
|----------------------|-----------------|
| `lib/main.dart` | Entrypoint; sem ele, `flutter run` falha imediatamente com "Target file lib/main.dart not found" |
| Um widget `MyApp` (`StatelessWidget`/`StatefulWidget`) | Referenciado pelo nome em `test/widget_test.dart`; não existe |
| Um ponto de chamada `SharedPreferences.getInstance()` | Cumpriria a dependência declarada em `pubspec.yaml` e a descrição declarada do projeto |
| Um uso de `GoogleFonts.<family>()` | Cumpriria a segunda dependência declarada |
| Qualquer tela, formulário ou contador/configuração persistida | Nenhum existe; o objetivo "demonstrar SharedPreferences" está completamente não atendido no código |

---

</details>

## 💼 Regras de Negócio

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Não há lógica de negócio neste repositório: nenhum arquivo-fonte Dart avalia uma regra, valida entrada ou ramifica com base em estado armazenado, porque não há arquivo-fonte Dart algum fora do teste quebrado. A tabela abaixo documenta o que hoje faz o papel de "regras" (restrições de empacotamento/build) e o que a intenção declarada implica uma vez implementada.

### 📦 Restrições Reais (presentes hoje)

| # | Regra | Aplicação |
|---|------|-------------|
| RN-01 | O nome do pacote é fixo em `projeto_3` | Campo `name:` de `pubspec.yaml`; referenciado pelo import de `test/widget_test.dart` |
| RN-02 | O SDK Dart deve satisfazer `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk`, aplicado por `pub get` / `flutter pub get` |
| RN-03 | `shared_preferences` deve resolver para `2.2.2 <= versão < 3.0.0` | Restrição caret `^2.2.2`; fixado em `2.3.5` no `pubspec.lock` |
| RN-04 | `google_fonts` deve resolver para `4.0.4 <= versão < 5.0.0` | Restrição caret `^4.0.4`; fixado em `4.0.5` no `pubspec.lock` |
| RN-05 | O app não é publicado | `publish_to: 'none'` em `pubspec.yaml` |

### ⬜ Regras Planejadas (implícitas pela descrição do `pubspec.yaml`, não implementadas)

| # | Regra | Aplicação |
|---|------|-------------|
| RN-06 | Uma preferência/contador do usuário deveria persistir entre reinicializações do app | Exigiria `SharedPreferences.setX()` / `getX()` em `lib/main.dart` — ausente |
| RN-07 | A UI deveria renderizar com uma tipografia Google Fonts em vez da fonte padrão do sistema | Exigiria `GoogleFonts.<family>TextTheme()` conectado a um tema `MaterialApp` — ausente |

---

</details>

## ✅ Requisitos Funcionais

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

| ID | Requisito | Prioridade | Status |
|----|-------------|----------|--------|
| **RF-01** | O projeto deve declarar um manifesto Flutter válido | 🔴 Alta | ✅ Implementado |
| **RF-02** | O projeto deve resolver um grafo de dependências consistente via `pubspec.lock` | 🔴 Alta | ✅ Implementado |
| **RF-03** | O projeto deve fornecer uma activity de lançamento Android | 🔴 Alta | ✅ Implementado |
| **RF-04** | O projeto deve fornecer um app delegate iOS | 🔴 Alta | ✅ Implementado |
| **RF-05** | O projeto deve fornecer um app delegate e host de janela macOS | 🟡 Média | ✅ Implementado |
| **RF-06** | O projeto deve fornecer um host de janela nativa Windows | 🟡 Média | ✅ Implementado |
| **RF-07** | O projeto deve fornecer um shell PWA web com manifesto e ícones | 🟡 Média | ✅ Implementado |
| **RF-08** | O projeto deve fornecer um entrypoint `lib/main.dart` | 🔴 Alta | ⬜ Planejado |
| **RF-09** | A aplicação deve definir um widget raiz `MaterialApp`/`MyApp` | 🔴 Alta | ⬜ Planejado |
| **RF-10** | A aplicação deve renderizar ao menos uma tela | 🔴 Alta | ⬜ Planejado |
| **RF-11** | A aplicação deve ler um valor de `SharedPreferences` na inicialização | 🔴 Alta | ⬜ Planejado |
| **RF-12** | A aplicação deve gravar um valor em `SharedPreferences` mediante ação do usuário | 🔴 Alta | ⬜ Planejado |
| **RF-13** | A aplicação deve persistir o valor entre reinicializações do app | 🔴 Alta | ⬜ Planejado |
| **RF-14** | A aplicação deve aplicar uma tipografia Google Fonts ao seu tema | 🟡 Média | ⬜ Planejado |
| **RF-15** | O teste de widget incluído deve compilar e passar | 🔴 Alta | ⚠️ Parcial — arquivo existe, não compila |
| **RF-16** | O projeto deve passar no lint sob `flutter_lints` | 🟡 Média | ⬜ Planejado — não verificável, sem código-fonte para lint |
| **RF-17** | O projeto deve construir um APK debug via `flutter build apk --debug` | 🔴 Alta | ⬜ Planejado — falha sem `lib/main.dart` |
| **RF-18** | O projeto deve construir um bundle web de release via `flutter build web` | 🟡 Média | ⬜ Planejado — falha sem `lib/main.dart` |
| **RF-19** | O projeto deve expor um ícone de app em cada plataforma alvo | 🟢 Baixa | ✅ Implementado (assets de ícone padrão do Flutter presentes) |
| **RF-20** | O projeto não deve exigir permissões de rede para demonstrar persistência local | 🟢 Baixa | ✅ Implementado (nenhuma permissão `INTERNET` declarada) |

---

</details>

## ⚡ Requisitos Não Funcionais

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

| ID | Categoria | Requisito | Alvo |
|----|----------|-------------|--------|
| **RNF-01** | 🔧 Buildabilidade | `flutter pub get` deve ter sucesso | 0 erros de resolução (verificado: `pubspec.lock` presente e consistente) |
| **RNF-02** | 🔧 Buildabilidade | `flutter run` deve iniciar o app | ⬜ Falha atualmente: "Target file lib/main.dart not found" |
| **RNF-03** | 🧪 Testabilidade | `flutter test` deve compilar a suíte de testes | ⬜ Falha atualmente na etapa de análise |
| **RNF-04** | 📦 Footprint | Dependências diretas declaradas permanecem mínimas | 2 (shared_preferences, google_fonts) — atendido |
| **RNF-05** | 📱 Compatibilidade | Suportar 5 plataformas alvo via runners gerados | Android, iOS, macOS, Windows, Web — todos presentes |
| **RNF-06** | 🔐 Privacidade | Nenhuma permissão de rede declarada no Android | `INTERNET` ausente de `AndroidManifest.xml` — atendido |
| **RNF-07** | 🧱 Manutenibilidade | A base de código deve permanecer pequena e de propósito único, conforme sua descrição | Atualmente 0 linhas de código de aplicação Dart |
| **RNF-08** | 🧹 Qualidade de Código | A análise estática deve passar sob `flutter_lints` | ⬜ Não verificável — sem `lib/` para analisar |
| **RNF-09** | 🌍 Internacionalização | Strings da UI devem ser externalizáveis | ⬜ N/A — nenhuma UI existe |
| **RNF-10** | ♿ Acessibilidade | Widgets devem carregar rótulos semânticos | ⬜ N/A — nenhum widget existe |
| **RNF-11** | 🔁 Reprodutibilidade | Versões de dependência devem ser fixadas via lockfile | `pubspec.lock` presente, 40 pacotes resolvidos — atendido |
| **RNF-12** | 🖥️ Paridade Desktop | Runners Windows/macOS devem compilar contra o mesmo entrypoint `lib/` que o mobile | ⬜ Não verificável — entrypoint ausente |
| **RNF-13** | 🌐 Paridade Web | O build web deve inicializar o mesmo app que os alvos nativos | ⬜ Não verificável — entrypoint ausente |

---

</details>

## 🗄️ Modelo de Dados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Não há banco de dados, API ou modelo em memória neste repositório, porque não há código de aplicação. Os únicos artefatos com formato de dados são o **grafo de dependências resolvido** (`pubspec.lock`) e o armazenamento chave-valor **pretendido, mas não implementado** de SharedPreferences implícito em `pubspec.yaml`. Ambos são modelados abaixo, o segundo explicitamente marcado como planejado.

### Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    PUBSPEC ||--o{ RESOLVED_PACKAGE : "trava"
    RESOLVED_PACKAGE ||--o| PLATFORM_IMPL : "federa para"
    PUBSPEC ||--|| INTENDED_PREFS_STORE : "implica (não implementado)"

    PUBSPEC {
        string name "projeto_3"
        string description "A new Flutter project to demonstrate SharedPreferences."
        string version "1.0.0+1"
        string sdkConstraint ">=3.6.1 <4.0.0"
    }

    RESOLVED_PACKAGE {
        string name "shared_preferences | google_fonts | 38 transitivos"
        string versionConstraint "faixa caret declarada em pubspec.yaml"
        string resolvedVersion "valor travado em pubspec.lock"
        string source "hosted (pub.dev) | sdk"
    }

    PLATFORM_IMPL {
        string package "shared_preferences_android | _foundation | _windows | _linux | _web"
        string version "2.4.1 | 2.5.4 | 2.4.1 | 2.4.1 | 2.4.2"
    }

    INTENDED_PREFS_STORE {
        string key "não definida em nenhum arquivo-fonte"
        string valueType "não definido em nenhum arquivo-fonte"
        string status "PLANEJADO — nenhum lib/main.dart existe"
    }
```

### Snapshot de Dependências Resolvidas (de `pubspec.lock`)

| Pacote | Restrição | Resolvido | Fonte |
|---------|-----------|----------|--------|
| `shared_preferences` | `^2.2.2` | `2.3.5` | hosted, direct main |
| `google_fonts` | `^4.0.4` | `4.0.5` | hosted, direct main |
| `shared_preferences_android` | transitiva | `2.4.1` | hosted |
| `shared_preferences_foundation` | transitiva | `2.5.4` | hosted |
| `shared_preferences_web` | transitiva | `2.4.2` | hosted |
| `shared_preferences_windows` | transitiva | `2.4.1` | hosted |
| `shared_preferences_linux` | transitiva | `2.4.1` | hosted |
| `flutter` / `flutter_test` | SDK | `0.0.0` (empacotado com o SDK) | sdk |
| Piso do SDK Dart / Flutter | `>=3.6.1 <4.0.0` / `>=3.24.0` | — | bloco `sdks:` |

### Formato Chave-Valor Pretendido para SharedPreferences (planejado, não implementado)

| Campo | Tipo planejado | Status |
|-------|-------------|--------|
| qualquer chave de preferência | `String` | ⬜ Nenhum nome de chave existe em lugar algum do repositório |
| qualquer valor de preferência | `bool` \| `int` \| `double` \| `String` \| `List<String>` | ⬜ Nenhuma chamada `SharedPreferences.setX()` existe |
| backend de persistência | Singleton `SharedPreferences` | ⬜ Nenhuma chamada `SharedPreferences.getInstance()` existe |

---

</details>

## 🔄 Fluxos do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Nenhum fluxo em nível de aplicação (navegação, mudança de estado, ciclo de persistência) pode ser diagramado a partir de comportamento real, porque nenhum existe. Os fluxos abaixo diagramam as duas coisas que de fato acontecem ao interagir com este repositório: a tentativa de build/lançamento (e por que falha), e a resolução de dependências, que de fato tem sucesso.

### Fluxo de Tentativa de Lançamento do App (`flutter run`)

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 Desenvolvedor
    participant CLI as 🛠️ CLI flutter
    participant PUB as 📦 pub (resolver)
    participant ENG as ⚙️ Flutter Engine
    participant LIB as ❌ lib/main.dart

    U->>CLI: flutter run
    CLI->>PUB: resolver dependências (pubspec.lock)
    PUB-->>CLI: OK — 40 pacotes resolvidos
    CLI->>ENG: localizar arquivo alvo lib/main.dart
    ENG->>LIB: tentar ler entrypoint
    LIB-->>ENG: Arquivo não encontrado
    ENG-->>CLI: Erro — "Target file \"lib/main.dart\" not found"
    CLI-->>U: Build abortado, nenhum app lançado
```

### Fluxo de Resolução de Dependências (`flutter pub get`) — sucesso

```mermaid
flowchart TD
    START([flutter pub get]) --> READ[Ler pubspec.yaml]
    READ --> CHECKSDK{SDK Dart\nna faixa 3.6.1-4.0.0?}
    CHECKSDK -- Não --> FAIL1([Abortar: SDK incompatível])
    CHECKSDK -- Sim --> RESOLVE[Resolver shared_preferences ^2.2.2\n+ google_fonts ^4.0.4\n+ grafo transitivo]
    RESOLVE --> LOCK[Escrever / verificar pubspec.lock]
    LOCK --> DONE([Sucesso — 40 pacotes disponíveis])

    style START fill:#1565C0,color:#fff
    style DONE fill:#2E7D32,color:#fff
    style FAIL1 fill:#B71C1C,color:#fff
```

### Ciclo Planejado de SharedPreferences (não implementado — estado alvo)

```mermaid
stateDiagram-v2
    [*] --> AppStart
    AppStart --> LoadingPrefs: SharedPreferences.getInstance()
    LoadingPrefs --> Idle: valor lido (ou padrão)
    Idle --> Saving: ação do usuário dispara setX()
    Saving --> Idle: gravação confirmada
    Idle --> AppRestart: processo encerrado
    AppRestart --> LoadingPrefs: valor persiste em disco
    note right of LoadingPrefs
        Totalmente planejado.
        Nenhum lib/main.dart existe
        para implementar esta máquina de estados.
    end note
```

---

</details>

## 🔐 Segurança

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Controles Implementados

| Controle | Implementação | Efeito |
|---------|---------------|--------|
| 🌐 **Nenhuma permissão de rede declarada** | `INTERNET` ausente de `android/app/src/main/AndroidManifest.xml` | O runner Android não pode fazer chamadas de rede mesmo depois que código for adicionado, a menos que a permissão seja incluída |
| 🔒 **Nenhum SDK de terceiros de analytics/anúncios** | Apenas `shared_preferences` e `google_fonts` declarados em `pubspec.yaml` | Superfície de ataque / de vazamento de dados mínima por padrão |
| 📦 **Grafo de dependências travado** | `pubspec.lock` fixa cada versão resolvida, incluindo transitivas | Builds reprodutíveis; sem desvio silencioso de versão |
| 🚫 **`publish_to: 'none'`** | `pubspec.yaml` | Evita a publicação acidental deste scaffold no pub.dev |
| 🧾 **`.gitignore` padrão do Flutter** | `.gitignore` raiz | Mantém `build/`, `.dart_tool/` e caminhos locais do SDK fora do controle de versão |

### Limitações de Segurança Conhecidas

> [!WARNING]
> Como a camada de aplicação não existe, a maioria das preocupações de segurança convencionais (validação de entrada, autenticação, dados em trânsito) ainda não é aplicável — mas a própria ausência, somada aos arquivos locais presentes, carrega ressalvas reais.

| Limitação | Risco | Caminho de mitigação |
|------------|------|-----------------|
| 🧑‍💻 **`android/local.properties` presente na árvore de trabalho** | Contém um caminho local do SDK específico da máquina; se comitado, vaza a estrutura de arquivos local | Confirmar que permanece listado em `.gitignore` (está, pelo template padrão do Flutter) e nunca é adicionado à força |
| 🗄️ **Armazenamento SharedPreferences planejado é não criptografado por design** | `shared_preferences` persiste valores em texto puro no dispositivo (ou `localStorage` na web); inadequado para segredos | Usar `flutter_secure_storage` em vez disso, caso algum valor futuro seja sensível |
| 📛 **`applicationId` / `namespace` usam ambos o placeholder `com.example.projeto_3`** | Publicar sob `com.example.*` é rejeitado tanto pela Play Store quanto pela App Store | Alterar o applicationId/bundle identifier antes de qualquer lançamento real |
| 🔓 **Android `exported="true"` em `MainActivity`** | Necessário para o intent filter de lançamento, mas combinado a futuros intent filters de deep-link poderia ampliar a superfície de ataque | Revisar componentes exportados novamente assim que `lib/` e qualquer tratamento de intent forem adicionados |
| 🧪 **CI executa análise, testes e build, mas ainda não pode passar** | O workflow chama `flutter analyze`, `flutter test` e o build web; a ausência de `lib/main.dart` interrompe essas etapas | Implementar o entry point antes de considerar a CI pronta para release |
| 🧬 **Dependência do analisador usa uma faixa de versões** | `flutter_lints: ^5.0.0` está declarado em `dev_dependencies`; o lockfile registra a versão resolvida | Revisar o lockfile ao atualizar SDK/toolchain |

---

</details>

## 🚀 Instalação & Execução

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Pré-requisitos

```bash
# Flutter SDK >= 3.24.0 (conforme pubspec.lock sdks.flutter)
flutter --version

# Dart SDK >=3.6.1 <4.0.0 vem empacotado com o Flutter SDK correspondente
dart --version

# Verificar a saúde da toolchain para cada plataforma alvo pretendida
flutter doctor -v
```

### Build

> [!WARNING]
> Todo comando abaixo falhará atualmente na etapa de "localizar entrypoint", porque `lib/main.dart` não existe. Eles são documentados como os comandos reais e corretos para este formato de projeto — a correção é adicionar `lib/main.dart`, não alterar estes comandos.

```bash
# Buscar e travar dependências — esta etapa tem sucesso hoje
flutter pub get

# Análise estática — atualmente não reporta lib/ para analisar
flutter analyze

# APK Android debug — atualmente falha: "Target file lib/main.dart not found"
flutter build apk --debug

# Bundle web de release — mesmo modo de falha
flutter build web

# Build desktop Windows — mesmo modo de falha
flutter build windows

# Build desktop macOS (em host Mac) — mesmo modo de falha
flutter build macos
```

### Execução

```bash
# Listar dispositivos/emuladores disponíveis
flutter devices

# Executar em um dispositivo ou emulador conectado — atualmente falha na busca do entrypoint
flutter run

# Executar no Chrome para depuração web — mesmo modo de falha
flutter run -d chrome

# Executar contra um arquivo alvo específico explicitamente (ainda falha, arquivo ausente)
flutter run -t lib/main.dart
```

**Para tornar este projeto realmente executável**, crie `lib/main.dart` com um `MaterialApp` mínimo (compatível com o nome `MyApp` já referenciado por `test/widget_test.dart`), então execute novamente os comandos acima.

### Alvos de Plataforma / Scripts

| Alvo | Propósito |
|--------|---------|
| `flutter pub get` | Resolve e trava dependências (funciona hoje) |
| `flutter analyze` | Executa análise estática contra `lib/` e `test/` (sem `lib/` para analisar hoje) |
| `flutter test` | Executa a suíte de testes de widget (falha na compilação hoje) |
| `flutter build apk` / `appbundle` | Artefatos de release Android (bloqueado pela ausência do entrypoint) |
| `flutter build ios` | Build de release iOS, requer macOS + Xcode (bloqueado pela ausência do entrypoint) |
| `flutter build web` | Bundle web estático em `build/web` (bloqueado pela ausência do entrypoint) |
| `flutter build windows` | `.exe` Windows via CMake/MSBuild (bloqueado pela ausência do entrypoint) |
| `flutter build macos` | `.app` macOS via Xcode (bloqueado pela ausência do entrypoint) |

### Configuração de Build

| Configuração | Valor | Declarado em |
|---------|-------|-------------|
| `name` | `projeto_3` | `pubspec.yaml` |
| `version` | `1.0.0+1` | `pubspec.yaml` |
| Faixa do SDK Dart | `>=3.6.1 <4.0.0` | `pubspec.yaml` `environment.sdk` |
| Piso do SDK Flutter | `>=3.24.0` | `pubspec.lock` `sdks.flutter` |
| `applicationId` / `namespace` Android | `com.example.projeto_3` | `android/app/build.gradle` |
| `compileSdk` / `minSdk` / `targetSdk` Android | Padrões fornecidos pelo Flutter (`flutter.compileSdkVersion` etc.) | `android/app/build.gradle` |
| `sourceCompatibility` / `targetCompatibility` Android | Java 8 | `android/app/build.gradle` `compileOptions` |
| Assinatura Android (release) | Usa a configuração de assinatura debug | `android/app/build.gradle` `buildTypes.release` |

---

</details>

## 🧪 Testes Automatizados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Arquitetura de Testes

```mermaid
flowchart TB
    subgraph SUITE["🧪 test/ — o único conjunto de testes-fonte presente"]
        WT["widget_test.dart\n─────────────\ntestWidgets 'Counter increments smoke test'\nimporta package:projeto_3/main.dart"]
    end
    subgraph MISSING["❌ Alvo ausente"]
        MAIN["lib/main.dart\n─────────────\nNão existe"]
    end
    subgraph RESULT["🚫 Resultado"]
        FAIL["flutter test\n─────────────\nFalha em tempo de compilação\n0 testes de fato executados"]
    end

    WT -->|importa| MAIN
    MAIN -.->|ausente| FAIL

    style SUITE fill:#1e3a5f,color:#fff
    style MISSING fill:#3a1a1a,color:#fff
    style RESULT fill:#B71C1C,color:#fff
```

| Conjunto-fonte | Localização | Runtime | Status |
|------------|----------|---------|--------|
| Teste de widget | `test/widget_test.dart` | `flutter_test` na Dart VM | ⚠️ Presente mas não compila — importa o `package:projeto_3/main.dart` ausente |
| Testes unitários | — | — | ⬜ Nenhum presente |
| Testes de integração | — | — | ⬜ Nenhum presente, sem diretório `integration_test/` |
| Testes nativos de plataforma | `macos/RunnerTests/RunnerTests.swift` | XCTest (apenas macOS) | Placeholder gerado, não relacionado à lógica de aplicação Dart |

### Executando os Testes

```bash
# Tentar executar a suíte de testes de widget
flutter test
# Resultado esperado hoje: erro de análise/compilação —
# "Error: Error when reading 'lib/main.dart': No such file or directory"

# Uma vez que lib/main.dart e MyApp existam, este se torna o comando correto para verificá-los:
flutter test test/widget_test.dart -r expanded
```

### Checklist de Aceitação Manual

Como o app não pode ser construído ou lançado hoje, este checklist funciona também como a **definição de pronto** para um primeiro `lib/main.dart` funcional.

| # | Cenário | Resultado esperado |
|---|----------|-----------------|
| 1 | Executar `flutter pub get` | Completa com 0 erros (já verdadeiro hoje) |
| 2 | Executar `flutter analyze` após adicionar `lib/main.dart` | 0 problemas, ou apenas avisos de lint |
| 3 | Executar `flutter run -d chrome` | O app é lançado em uma aba do navegador sem o erro "target file not found" |
| 4 | Executar `flutter test` | `widget_test.dart` compila e suas duas asserções passam |
| 5 | Reiniciar o app duas vezes seguidas | Um valor gravado em `SharedPreferences` na execução 1 é legível na execução 2 |
| 6 | Inspecionar o texto renderizado | Ao menos um widget `Text` usa um estilo `GoogleFonts.*`, não o padrão da plataforma |
| 7 | Construir `flutter build apk --debug` | Produz `app-debug.apk` sem erros |
| 8 | Construir `flutter build web` | Produz um bundle `build/web` que serve sem erros de console |

---

</details>

## 📊 Métricas & Monitoramento

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Métricas do Código-Base

| Métrica | Valor |
|--------|-------|
| Arquivos de aplicação Dart (`lib/`) | **0** |
| Arquivos de teste Dart | 1 (`test/widget_test.dart`, não compila) |
| Linhas de código de aplicação Dart | 0 |
| Linhas de código de teste Dart | 31 |
| Dependências diretas declaradas | 2 (`shared_preferences`, `google_fonts`) |
| Total de pacotes resolvidos (`pubspec.lock`) | 40 |
| Arquivos-fonte de runner de plataforma | 5 (`MainActivity.kt`, `AppDelegate.swift` iOS, `AppDelegate.swift` macOS, `flutter_window.cpp`, `index.html`) |
| Plataformas alvo com scaffold | 5 (Android, iOS, macOS, Windows, Web) |
| Assets de ícone de app declarados | 5 densidades mipmap Android + conjuntos de ícones iOS/macOS/web |

### Sinais de Runtime

| Sinal | Fonte | Onde observar |
|--------|--------|------------------|
| Resultado da resolução de dependências | `flutter pub get` | Código de saída + output do terminal |
| Erro de entrypoint ausente | `flutter run`, `flutter build *` | "Target file \"lib/main.dart\" not found" no output do terminal |
| Falha de compilação de teste | `flutter test` | Erro do analyzer Dart referenciando `package:projeto_3/main.dart` |
| Saúde da toolchain | `flutter doctor -v` | Marcas de certo/errado por plataforma |

### Comandos de Diagnóstico Úteis

```bash
# Confirmar que lib/ de fato não existe (PowerShell)
Test-Path .\lib

# Confirmar que lib/ de fato não existe (bash)
[ -d lib ] && echo "lib/ existe" || echo "lib/ está ausente"

# Contar arquivos Dart em qualquer lugar do repositório
Get-ChildItem -Recurse -Filter *.dart | Measure-Object | Select-Object -ExpandProperty Count

# Inspecionar a árvore completa de dependências resolvidas
flutter pub deps

# Verificar dependências desatualizadas / atualizações disponíveis para as duas dependências diretas
flutter pub outdated
```

### Códigos de Resultado Padronizados (tentativas de build/teste)

| Código / Sinal | Significado |
|------|---------|
| `0` (de `flutter pub get`) | Resolução de dependências bem-sucedida |
| Diferente de zero (de `flutter run` / `flutter build *`) | Abortado — entrypoint alvo `lib/main.dart` não encontrado |
| Diferente de zero (de `flutter test`) | Abortado — analyzer não consegue resolver `package:projeto_3/main.dart` |
| `flutter doctor` `[✓]` | Componente da toolchain saudável |
| `flutter doctor` `[✗]` | Componente da toolchain ausente ou mal configurado |

---

</details>

## ⚠️ Limitações Conhecidas

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

> [!IMPORTANT]
> Este repositório é um **scaffold Flutter, não uma aplicação funcional**. Seu diretório `lib/`, que deveria conter toda linha de código de aplicação Dart, não existe. Este é o fato mais importante sobre o projeto e está declarado aqui de forma direta: `flutter run`, `flutter build *` e `flutter test` falham todos hoje por causa disso.

| Categoria | Problema | Status |
|----------|-------|--------|
| 🚫 **Entrypoint ausente** | Sem `lib/main.dart`, o app não pode ser lançado em nenhuma plataforma | ⚠️ Aberto — prioridade máxima |
| 🧪 **Suíte de testes quebrada** | `test/widget_test.dart` importa `package:projeto_3/main.dart`, que não existe; `flutter test` falha em tempo de compilação | ⚠️ Aberto |
| 🗄️ **Dependência declarada não usada** | `shared_preferences` é resolvido (`2.3.5`) mas nunca importado em lugar algum do repositório | ⚠️ Aberto |
| 🔤 **Dependência declarada não usada** | `google_fonts` é resolvido (`4.0.5`) mas nunca importado em lugar algum do repositório | ⚠️ Aberto |
| 📛 **ID de aplicação placeholder** | `com.example.projeto_3` é usado tanto para o `applicationId` Android quanto para o scaffold do bundle iOS; submissão às lojas exigiria alterá-lo | ⚠️ Aberto |
| 🧹 **`flutter_lints` não fixado** | `analysis_options.yaml` inclui `package:flutter_lints/flutter.yaml`, mas o pacote está ausente de `pubspec.yaml` `dev_dependencies` | ⚠️ Aberto |
| 🌐 **Metadados web genéricos** | `web/index.html` e `web/manifest.json` ainda carregam a descrição padrão `"A new Flutter project."`, não a descrição de demo de SharedPreferences de `pubspec.yaml` | ⚠️ Aberto |
| 🔐 **Assinatura debug usada em builds Android de release** | `android/app/build.gradle` define `signingConfig = signingConfigs.debug` para o tipo de build `release` | ⚠️ Aberto — deve ser substituído antes de qualquer lançamento real |
| 🧾 **Nenhuma configuração de CI presente** | Nenhum `.github/workflows/`, nenhuma outra definição de CI encontrada no repositório | ⚠️ Aberto |
| 📄 **Documentação anteriormente exagerava a funcionalidade** | Revisões anteriores deste README descreviam telas e regras de negócio baseadas em SharedPreferences que não existem no código-fonte; esta revisão substitui essas alegações pelo estado verificado acima | ✅ Corrigido (nesta revisão) |
| 🖥️ **Artefatos de build desktop/web intencionalmente excluídos** | `build/`, `.dart_tool/` e diretórios `ephemeral/` de plataforma estão no `.gitignore` | ➕ Intencional — prática padrão do Flutter |

> [!TIP]
> O próximo passo de maior valor é escrever `lib/main.dart`: um `MaterialApp` mínimo envolto em um widget `MyApp` (para satisfazer o import de teste já existente), lendo e gravando um valor via `SharedPreferences.getInstance()`, e estilizando ao menos um widget `Text` com `GoogleFonts`. Esse único arquivo transformaria cada requisito ⬜ Planejado acima em um ✅ ou ⚠️ verificável, e faria `flutter run`, `flutter test` e todo comando `flutter build *` de fato terem sucesso.

</details>

---

<div align="center">

---

### 📦 Projeto-Fluter-3

*Um scaffold à espera de sua primeira linha de Dart*

[![Flutter](https://img.shields.io/badge/Constru%C3%ADdo%20com-flutter%20create-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Linguagem-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](https://dart.dev/)
[![Status](https://img.shields.io/badge/lib%2F-Ausente-E53935?style=flat-square)]()
[![Intenção](https://img.shields.io/badge/Inten%C3%A7%C3%A3o-Demo%20SharedPreferences-13B9FD?style=flat-square)]()

<br/>

```
"Um manifesto é uma promessa, não uma prova.
 Este ainda espera pelo código que a cumpra."
```

</div>
