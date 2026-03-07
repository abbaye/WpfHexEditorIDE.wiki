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
  - [Docking Engine](#docking-engine)
  - [Project System](#project-system)
  - [Editor Registry](#editor-registry)
  - [ContentId Routing](#contentid-routing)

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
  - [ByteProvider System](#byteprovider-system)
  - [16 Services](#16-services)
  - [Rendering Engine](#rendering-engine)
  - [Search Architecture](#search-architecture)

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
        Host["WpfHexEditor.PluginHost\nWpfPluginHost\nPluginManagerControl\nPluginMonitoring"]
        Sandbox["WpfHexEditor.PluginSandbox\nOut-of-process IPC"]
        Terminal["WpfHexEditor.Terminal\nTerminalPanel\nTerminalExportService"]
        CoreTerm["WpfHexEditor.Core.Terminal\n31+ commands\nHxScriptEngine"]
    end

    subgraph Editors["Editors (IDocumentEditor)"]
        HexEd["WpfHexEditor.HexEditor"]
        TblEd["WpfHexEditor.Editor.TblEditor"]
        JsonEd["WpfHexEditor.Editor.JsonEditor"]
        TxtEd["WpfHexEditor.Editor.TextEditor"]
    end

    subgraph CoreLayer["Core Layer"]
        Core["WpfHexEditor.Core\nByteProvider + 16 services"]
        BinAnalysis["WpfHexEditor.BinaryAnalysis\n400+ format detection"]
        Definitions["WpfHexEditor.Definitions\n.whfmt format catalog"]
    end

    App --> IDEInfra
    App --> PluginLayer
    App --> Editors
    SDK --> Host
    Host --> Sandbox
    Terminal --> CoreTerm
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

Features:
- Float, dock, auto-hide, tab strip (left/right/bottom)
- Colored tabs via `TabSettingsDialog`
- 8 built-in themes with live switching
- Layout persistence (serialize/deserialize `DockItemDto`)
- `AutoHideBar` with snapshot preview on hover
- `DockTabControl` — vertical drag triggers float instead of reorder

### Project System

`.whsln` (solution) and `.whproj` (project) formats:
- Virtual & physical folders
- Format versioning with `IFormatMigrator` + `MigrationPipeline` (current: v2)
- V1→V2 migration creates `.v{N}.bak` backup before writing
- `ISolution.IsReadOnlyFormat` blocks save on unupgraded files
- Per-file state persistence via `IEditorPersistable` (bookmarks, scroll, caret, encoding)

### Editor Registry

Every editor is a plugin implementing `IDocumentEditor`:

```
IDocumentEditor
├── CanUndo / CanRedo / Undo() / Redo()
├── Copy() / Cut() / Paste()
├── Save() / SaveAs() / IsDirty / IsReadOnly
└── (optional) IEditorPersistable — bookmarks, scroll, encoding restore
               IDiagnosticSource  — push errors to Error Panel
```

`EditorRegistry.FindFactory(filePath, preferredEditorId?)` — preferred-first, fallback first-match:
1. Check `EmbeddedFormatCatalog.preferredEditor` key from `.whfmt`
2. Check `detection.isTextFormat` → text editor
3. Fall back to HexEditor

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
| `panel-parsed-fields` | ParsedFieldsPanel |
| `panel-properties` | PropertiesPanel |
| `panel-output` | OutputPanel |
| `panel-errors` | ErrorPanel |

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

```mermaid
flowchart TD
    User["User sees virtual view"]
    VM["HexEditorViewModel"]
    BP["ByteProvider"]
    PM["PositionMapper\nO(log n) segment tree"]
    File["Physical File\nunchanged until Save()"]

    subgraph Edits["Edit Tracking"]
        Mods["Modifications\nDictionary&lt;long, byte&gt;"]
        Ins["Insertions\nordered segments (LIFO)"]
        Del["Deletions\nDictionary&lt;long, int&gt;"]
    end

    User --> VM
    VM --> BP
    BP --> PM
    PM --> File
    BP --> Edits
```

- **Virtual view**: user sees all edits immediately; file unchanged until `Save()`
- **PositionMapper**: `PhysicalToVirtual()` / `VirtualToPhysical()` via O(log n) binary search
- **Smart save**: modifications-only → fast in-place write; insertions/deletions → full rebuild with atomic `File.Replace()`

- **Virtual view**: user sees edits immediately; file unchanged until `Save()`
- **Position mapping**: `PhysicalToVirtual()` / `VirtualToPhysical()` via segment-based O(log n) algorithm
- **Smart save**: modifications-only → fast in-place write (100x faster); insertions/deletions → full rebuild with temp file + `File.Replace()`
- **Undo/Redo**: Command pattern — `ModifyCommand`, `InsertCommand`, `DeleteCommand`, `BatchCommand`

### 16 Services

| Service | Type | Responsibility |
|---------|------|----------------|
| `ClipboardService` | Stateless | Copy/paste with 8+ formats |
| `FindReplaceService` | Stateless | Boyer-Moore + LRU cache + SIMD + parallel |
| `UndoRedoService` | Stateless | Command pattern stacks |
| `SelectionService` | Stateless | Selection validation, get bytes |
| `ByteModificationService` | Stateless | Insert/delete/modify |
| `PositionService` | Stateless | Line/column calculations |
| `HighlightService` | Stateful | Visual byte marking |
| `BookmarkService` | Stateful | Bookmark management |
| `TblService` | Stateful | ROM hack character tables |
| `CustomBackgroundService` | Stateful | Color block overlays |
| `StatusBarService` | Stateful | Status bar contributor |
| `SearchCacheService` | Stateful | LRU search cache |
| `ByteGroupingService` | Stateless | Multi-byte display (Bit16/32) |
| `ByteOrderService` | Stateless | HiLo/LoHi byte order |
| `EncodingService` | Stateless | Character encoding conversions |
| `FormatDetectionService` | Stateless | 400+ format identification |

### Rendering Engine

**DrawingContext-based** — direct pixel rendering, zero intermediate UI elements:

```
Legacy (removed v2.6.0):  50,000 bytes → 50,000 TextBlocks → 3000 ms
Modern:                   50,000 bytes → 1 DrawingVisual  →   30 ms  (99% faster)
```

`HexViewport` renders visible region only. `VisibleLines` = viewport height / line height. On scroll, only the delta is redrawn.

### Search Architecture

```mermaid
flowchart TD
    Req["Search request\nbyte[] pattern"]
    Cache["SearchCacheService\nLRU cache O(1)"]
    Hit["Return cached positions\ninstant"]
    Miss["FindReplaceService"]
    Small["File < 10 MB\nSingle-thread\nBoyer-Moore-Horspool"]
    Large["File ≥ 10 MB\nParallel.For\nacross ProcessorCount chunks"]
    SIMD["Single-byte pattern?\n+ SIMD AVX2/SSE2\n4-8x faster"]
    Store["Store in cache"]
    Result["Return positions\n+ HighlightService marks matches"]

    Req --> Cache
    Cache -->|Hit| Hit
    Cache -->|Miss| Miss
    Miss --> Small
    Miss --> Large
    Large --> SIMD
    Small --> Store
    Large --> Store
    Store --> Result
```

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
