# Architecture — WPF HexEditor IDE

**WpfHexEditor** is a full binary analysis IDE for Windows built entirely with WPF and .NET 8.0. This page documents the complete architecture — IDE application layer, plugin system, terminal, and HexEditor control internals.

---

## Table of Contents

<table>
<tr>
<td width="50%" valign="top">

**🏗️ Foundation**
- [Solution Structure](#solution-structure)

**🖥️ IDE Application**
- [IDE Application Layer](#ide-application-layer)
  - [Docking Engine](Docking-Engine) ↗
  - [Project System](Project-System) ↗
  - [Editor Registry](Editor-Registry) ↗
  - [ContentId Routing](ContentId-Routing) ↗

**🔌 Extensibility**
- [Plugin System](#plugin-system)
  - [SDK Contracts](#sdk-contracts)
  - [Plugin Lifecycle](#plugin-lifecycle)
  - [Hot-Unload](#hot-unload)
- [Terminal](#terminal)

</td>
<td width="50%" valign="top">

**⚙️ HexEditor Engine**
- [HexEditor Control](#hexeditor-control)
  - [ByteProvider System](ByteProvider) ↗
  - [21 Services](#21-services)
  - [Rendering Engine](Rendering-Engine) ↗
  - [Search Architecture](Search-Architecture) ↗

**🎨 UI & Quality**
- [Themes](#themes)

**📐 Engineering**
- [Design Patterns](#design-patterns)
- [Performance](#performance)

</td>
</tr>
</table>

---

## High-Level Overview

```mermaid
flowchart TD
    App["🖥️ WpfHexEditor.App\nIDE Application"]

    subgraph IDEInfra["IDE Infrastructure"]
        Docking["WpfHexEditor.Docking.Wpf\nVS-style docking engine"]
        ProjectSys["WpfHexEditor.ProjectSystem\n.whsln / .whproj"]
        Options["WpfHexEditor.Options\nSettings pages"]
    end

    subgraph PluginLayer["Plugin System"]
        SDK["WpfHexEditor.SDK\nIWpfHexEditorPluginV2\nIIDEHostContext"]
        Host["WpfHexEditor.PluginHost\nWpfPluginHost · PluginManagerControl\nPluginMonitoring · PluginWatchdog"]
        Sandbox["WpfHexEditor.PluginSandbox\nOut-of-process IPC"]
        Terminal["WpfHexEditor.Terminal\nTerminalPanel\nTerminalExportService"]
        CoreTerm["WpfHexEditor.Core.Terminal\n31+ commands · HxScriptEngine"]
    end

    subgraph FirstPartyPlugins["First-Party Plugins (.whxplugin)"]
        P1["DataInspector"]
        P2["StructureOverlay"]
        P3["FileStatistics"]
        P4["PatternAnalysis"]
        P5["FileComparison"]
        P6["ArchiveStructure"]
        P7["CustomParserTemplate"]
    end

    subgraph Editors["Editors (IDocumentEditor)"]
        HexEd["WpfHexEditor.HexEditor"]
        TblEd["WpfHexEditor.Editor.TblEditor"]
        JsonEd["WpfHexEditor.Editor.JsonEditor"]
        TxtEd["WpfHexEditor.Editor.TextEditor"]
    end

    subgraph CoreLayer["Core Layer"]
        Core["WpfHexEditor.Core\nByteProvider + 21 services"]
        BinAnalysis["WpfHexEditor.BinaryAnalysis\n400+ format detection"]
        Definitions["WpfHexEditor.Definitions\n.whfmt format catalog"]
    end

    App --> IDEInfra
    App --> SDK
    SDK --> Host
    Host --> Sandbox
    Terminal --> CoreTerm
    App --> Editors
    App --> FirstPartyPlugins
    FirstPartyPlugins -->|IWpfHexEditorPluginV2| Host
    HexEd --> Core
    Core --> BinAnalysis
    BinAnalysis --> Definitions
```

---

## Solution Structure

```
WpfHexEditorControl.sln
│
├── WpfHexEditor.App               — Full IDE application (startup project)
│
├── — IDE Infrastructure —
├── WpfHexEditor.Docking.Wpf       — Custom VS-style docking engine (100% in-house)
├── WpfHexEditor.SDK               — Public plugin API
├── WpfHexEditor.PluginHost        — Plugin runtime host
├── WpfHexEditor.PluginSandbox     — Out-of-process plugin sandbox
├── WpfHexEditor.Core.Terminal     — Command engine (31+ commands)
├── WpfHexEditor.Terminal          — Terminal panel WPF UI
├── WpfHexEditor.ProjectSystem     — Solution/project model
├── WpfHexEditor.Options           — Options dialog pages
├── WpfHexEditor.Panels.IDE        — Solution Explorer, Properties, Plugin Monitoring
│
├── — Editors —
├── WpfHexEditor.Editor.Core       — IDocumentEditor contract + EditorRegistry
├── WpfHexEditor.Editor.TblEditor  — TBL character table editor
├── WpfHexEditor.Editor.JsonEditor — JSON editor with live validation
├── WpfHexEditor.Editor.TextEditor — Text editor with syntax highlighting
│   (CodeEditor is embedded inside WpfHexEditor.App)
│
├── — Core Control —
├── WpfHexEditor.HexEditor         — WPF HexEditor UserControl
├── WpfHexEditor.Core              — ByteProvider + 16 services
├── WpfHexEditor.BinaryAnalysis    — 400+ format detection engine
├── WpfHexEditor.Definitions       — Format definitions (.whfmt), language registry
│
├── — Plugins (first-party) —
└── Sources/Plugins/
    ├── WpfHexEditor.Plugins.DataInspector
    ├── WpfHexEditor.Plugins.StructureOverlay
    ├── WpfHexEditor.Plugins.FileStatistics
    ├── WpfHexEditor.Plugins.PatternAnalysis
    ├── WpfHexEditor.Plugins.FileComparison
    ├── WpfHexEditor.Plugins.ArchiveStructure
    └── WpfHexEditor.Plugins.CustomParserTemplate
```

---

## IDE Application Layer

`WpfHexEditor.App` hosts everything. `MainWindow` is split into partial classes by responsibility:

| Partial class | Responsibility |
|---------------|----------------|
| `MainWindow.xaml.cs` | Docking layout, menu bindings, status bar |
| `MainWindow.PluginSystem.cs` | Plugin init/shutdown, focus context |
| `MainWindow.ProjectSystem.cs` | Solution open/close, project tree sync |
| `MainWindow.Editors.cs` | Editor factory, ContentId routing, tab management |

### Docking Engine

`WpfHexEditor.Docking.Wpf` is a **100% in-house** VS-style docking engine — zero third-party dependency.

Features: float · dock · auto-hide · tab strip · colored tabs · live themes · layout persistence · hover preview

→ **[Full Docking Engine documentation with usage examples](Docking-Engine)**

### Project System

`.whsln` (solution) and `.whproj` (project) formats with virtual folders, format versioning (`MigrationPipeline`), and per-file state persistence via `IEditorPersistable` (bookmarks, scroll, caret, encoding, unsaved edits).

→ **[Full Project System documentation with API examples](Project-System)**

### Editor Registry

`EditorRegistry.FindFactory(filePath, preferredEditorId?)` — preferred-first, fallback first-match. Every editor implements `IDocumentEditor`; optional `IEditorPersistable` and `IDiagnosticSource`.

→ **[Full Editor Registry documentation with IDocumentEditor contract](Editor-Registry)**

### ContentId Routing

`BuildContentForItem()` maps `ContentId` strings to WPF factories on layout restore:

| ContentId | Panel / Editor |
|-----------|---------------|
| `doc-welcome` | WelcomePanel |
| `doc-proj-{itemId}` | Auto editor selection |
| `doc-proj-{factoryId}-{itemId}` | Specific editor |
| `panel-terminal` | TerminalPanel |
| `panel-plugin-monitoring` | PluginMonitoringPanel |
| `panel-plugin-manager` | PluginManagerControl |
| `panel-solution-explorer` | SolutionExplorerPanel |
| `panel-errors` | ErrorPanel |

→ **[Full ContentId Routing documentation with sequence diagrams](ContentId-Routing)**

---

## Plugin System

### SDK Contracts

`WpfHexEditor.SDK` exposes the public plugin API — plugins only reference this project:

```
IWpfHexEditorPluginV2
├── string Id / Name / Version / Description
├── void Init(IIDEHostContext context)
├── void Activate()
├── void Deactivate()
└── void Dispose()

IPluginWithOptions          — auto-registers an Options page
IIDEHostContext             — gateway to all IDE services
IUIRegistry                 — Show/Hide/Toggle/Focus dockable panels
IDockingAdapter             — underlying docking operations
IPluginEventBus             — subscribe/publish IDE-wide events

Services available to plugins:
IHexEditorService           — read bytes, search, go to offset
ICodeEditorService          — access active code editor
IOutputService              — write to Output panel
IErrorPanelService          — post diagnostics (Info/Warning/Error)
ISolutionExplorerService    — open files, query project tree
IParsedFieldService         — read parsed fields from HexEditor
ITerminalService            — execute commands, write output, export
IFocusContextService        — query active editor focus
IPermissionService          — check/request permissions
IThemeService               — current theme, subscribe to changes
IMarketplaceService         — (stub) browse/install plugins online
```

### Plugin Lifecycle

```mermaid
sequenceDiagram
    participant Host as WpfPluginHost
    participant ALC as PluginLoadContext (collectible ALC)
    participant Plugin as IWpfHexEditorPluginV2
    participant IDE as IIDEHostContext

    Host->>ALC: Load assembly
    ALC->>Plugin: new PluginImpl()
    Host->>Plugin: Init(context)
    Plugin->>IDE: RegisterPanel / Subscribe events / RegisterOptions
    Host->>Plugin: Activate()
    Note over Plugin: Plugin running
    Host->>Plugin: Deactivate()
    Host->>Plugin: Dispose()
    Host->>ALC: Unload() — clears collectible ALC reference
    Note over ALC: GC collects all plugin assemblies
```

- **Discover**: scans `%AppData%\WpfHexEditor\Plugins\` + `bin\Plugins\`
- **Load**: `PluginLoadContext` — collectible `AssemblyLoadContext`
- **Init**: register panels, commands, event subscriptions
- **Activate/Deactivate**: called on enable/disable without restart
- **Unload**: clears ALC reference → GC collects all plugin assemblies

`PluginWatchdog.WrapAsync()` measures elapsed time per plugin call (returns `Task<TimeSpan>`).
`PluginCrashHandler` catches exceptions → marks plugin `Faulted`.

### Hot-Unload

Each plugin loads into a **collectible `AssemblyLoadContext`**. Disable or reload in Plugin Manager triggers:
1. `Deactivate()` + `Dispose()` on plugin instance
2. `PluginEntry.Unload()` clears the ALC reference
3. GC releases all plugin assemblies — **no IDE restart needed**

---

## Terminal

```
WpfHexEditor.Core.Terminal
├── TerminalCommandRegistry   — 31+ built-in commands, tab completion
├── CommandHistory            — persistent cross-session history
├── HxScriptEngine            — .hxscript file execution
├── ITerminalContext          — CWD, output writer, command dispatch
└── ITerminalOutput           — WriteLine, WriteTable, Clear

WpfHexEditor.Terminal
├── TerminalPanel.xaml(.cs)   — RichTextBox output, input row, toolbar
├── TerminalPanelViewModel    — implements ITerminalContext + ITerminalOutput
├── TerminalExportService     — 6 export formats (txt/html/rtf/ansi/md/xml)
└── TerminalMode              — Interactive / Script / ReadOnly

WpfHexEditor.SDK
├── ITerminalService          — plugin-facing contract
└── PluginCapabilities.Terminal
```

Built-in command categories: Core · File System · Editor · Project/Solution · Panels · Plugins · Diagnostics

`TerminalPanelViewModel` implements **both** `ITerminalContext` and `ITerminalOutput`, keeping the command engine decoupled from WPF.

---

## HexEditor Control

### ByteProvider System

Virtual view over the physical file. Modifications, insertions, and deletions are tracked in memory via `PositionMapper` (O(log n) segment tree). `Save()` uses a fast in-place path (modifications only) or atomic `File.Replace()` (insertions/deletions). Full Command-pattern undo/redo.

→ **[Full ByteProvider documentation with API examples](ByteProvider)**

### 21 Services

| Service | Responsibility |
|---------|----------------|
| `ClipboardService` | Copy/paste with 8+ formats |
| `FindReplaceService` | Boyer-Moore + SIMD + parallel search |
| `AdvancedSearchService` | Extended search (wildcards, regex, structured patterns) |
| `UndoRedoService` | Command-pattern undo/redo stacks |
| `SelectionService` | Selection validation, get selected bytes |
| `ByteModificationService` | Insert / delete / modify bytes |
| `PositionService` | Line/column calculations |
| `HighlightService` | Visual byte marking (search results, custom) |
| `BookmarkService` | Bookmark management |
| `BookmarkSearchService` | Search within bookmarks |
| `BookmarkExportService` | Export bookmarks to various formats |
| `TblService` | ROM hack character table mapping |
| `CustomBackgroundService` | User-defined color block overlays |
| `StructureOverlayService` | Parsed-field structure overlays |
| `ComparisonService` | Byte-level file comparison (+ SIMD variant) |
| `FileDiffService` | Diff view between two files |
| `PatternRecognitionService` | Heuristic pattern analysis |
| `VirtualizationService` | Virtual rendering / lazy row loading |
| `LongRunningOperationService` | Cancellable async operations with progress |
| `StateService` | Editor state snapshots |
| `FormatDetectionService` | 400+ format identification |

### Rendering Engine

`DrawingContext`-based — direct pixel rendering on a single `DrawingVisual`. 50 000 bytes rendered in ~30 ms vs ~3 000 ms with the legacy `ItemsControl` approach (**99% faster**). Only the visible region is drawn; on scroll, only the delta is redrawn.

→ **[Full Rendering Engine documentation](Rendering-Engine)**

### Search Architecture

LRU cache + Boyer-Moore-Horspool + SIMD AVX2/SSE2 (single-byte) + `Parallel.ForEach` (files ≥ 10 MB). Repeat searches return instantly from cache (10–100× faster).

→ **[Full Search Architecture documentation with pipeline diagram](Search-Architecture)**

---

## Themes

8 built-in themes, each a `ResourceDictionary` with complete brush key sets:

| Theme | File |
|-------|------|
| Dark | `Themes/Dark/` |
| Light | `Themes/Light/` |
| VS2022Dark | `Themes/VS2022Dark/` |
| DarkGlass | `Themes/DarkGlass/` |
| Minimal | `Themes/Minimal/` |
| Office | `Themes/Office/` |
| Cyberpunk | `Themes/Cyberpunk/` |
| VisualStudio | `Themes/VisualStudio/` |

Brush key naming convention:
- `Dock*` — docking engine chrome
- `Panel*` / `PanelIcon*` — VS-style panel toolbars
- `PM_*` — Plugin Monitoring panel
- `ERR_*` — Error Panel
- `PFP_*` — ParsedFields Panel

---

## Design Patterns

| Pattern | Where Used |
|---------|-----------|
| **MVVM** | HexEditor, all panels, all editors, Plugin Monitoring |
| **Plugin / Strategy** | `IDocumentEditor`, `IWpfHexEditorPluginV2`, `IEditorFactory` |
| **Command** | Undo/Redo (ModifyCommand, InsertCommand, DeleteCommand, BatchCommand) |
| **Repository** | `ByteProvider` — data access abstraction over file/stream/memory |
| **Observer** | `IPluginEventBus`, `DependencyPropertyDescriptor.ValueChanged`, `INotifyPropertyChanged` |
| **Factory** | `EditorRegistry.FindFactory()`, `PluginLoadContext` per plugin |
| **Adapter** | `DockingAdapter` → `IDockingAdapter`, `UIRegistry` → `IUIRegistry` |
| **Mediator** | `IIDEHostContext` — central service locator for plugins |
| **Decorator** | `PluginWatchdog.WrapAsync()` — wraps plugin calls with timing |
| **State** | `TerminalMode` (Interactive/Script/ReadOnly), `PluginState` (Loaded/Faulted/Disabled) |
| **Pipeline** | `ImageTransformPipeline` — composable image transforms |
| **Facade** | `WpfPluginHost` — orchestrates discovery, load, watchdog, crash handler |

---

## Performance

| Metric | Result |
|--------|--------|
| Rendering | **99% faster** vs V1 (DrawingContext vs ItemsControl) |
| Search (repeated) | **10-100x faster** (LRU cache) |
| Search (large file) | **2-4x faster** (parallel multi-core) |
| Single-byte search | **4-8x faster** (SIMD AVX2/SSE2) |
| Memory allocation | **80-90% reduction** (Span\<T\> + ArrayPool) |
| Save (modifications only) | **10-100x faster** (in-place fast path) |
| Startup | **30-50% faster** (ReadyToRun AOT) |
| Runtime (net8.0) | **10-30% boost** (Profile-Guided Optimization) |

---

**See also:** [Plugin System](Plugin-System) · [Terminal](Terminal) · [Getting Started](Getting-Started) · [API Reference](API-Reference)
