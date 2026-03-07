# Plugin System

The WpfHexEditor Plugin System lets you extend the IDE with new panels, commands, editor features, and services — packaged as `.whxplugin` files.

---

## Architecture

```mermaid
flowchart TD
    App["WpfHexEditor.App\nMainWindow.PluginSystem.cs"]

    subgraph SDK["WpfHexEditor.SDK (public contracts)"]
        IPlugin["IWpfHexEditorPluginV2"]
        ICtx["IIDEHostContext"]
        Services["11+ service interfaces\nIHexEditorService · IOutputService\nITerminalService · IUIRegistry · ..."]
    end

    subgraph Host["WpfHexEditor.PluginHost (runtime)"]
        WpfHost["WpfPluginHost\ndiscovery + load + watchdog"]
        ALC["PluginLoadContext\ncollectible AssemblyLoadContext"]
        Crash["PluginCrashHandler"]
        Watch["PluginWatchdog\nWrapAsync → Task&lt;TimeSpan&gt;"]
        PM["PluginManagerControl"]
        Monitor["PluginMonitoringViewModel\n1s polling · CPU% · Memory MB"]
    end

    Sandbox["WpfHexEditor.PluginSandbox\nout-of-process via named-pipe IPC"]
    Tools["PackagingTool (whxpack)\nPluginInstaller (WPF dialog)"]

    App --> SDK
    App --> Host
    SDK --> ICtx
    ICtx --> Services
    Host --> ALC
    Host --> Crash
    Host --> Watch
    Host --> Sandbox
```

---

## Plugin Contract

```csharp
public interface IWpfHexEditorPluginV2
{
    string  Id          { get; }   // "com.example.myplugin"
    string  Name        { get; }
    string  Version     { get; }
    string? Description { get; }

    void Init(IIDEHostContext context);
    void Activate();
    void Deactivate();
    void Dispose();
}

// Optional — auto-registers an Options page under "Plugins"
public interface IPluginWithOptions
{
    string          OptionsPageTitle { get; }
    FrameworkElement CreateOptionsPage();
}
```

### Minimal Example

```csharp
public class MyPlugin : IWpfHexEditorPluginV2, IPluginWithOptions
{
    private IIDEHostContext? _ctx;

    public string  Id          => "com.example.myplugin";
    public string  Name        => "My Plugin";
    public string  Version     => "1.0.0";
    public string? Description => "Does something awesome";
    public string  OptionsPageTitle => "My Plugin";

    public void Init(IIDEHostContext context)
    {
        _ctx = context;
        context.UIRegistry.RegisterPanel("my-panel", "My Panel", () => new MyPanelView());
        context.EventBus.Subscribe<FileOpenedEvent>(e =>
            context.OutputService.WriteLine($"Opened: {e.FilePath}"));
    }

    public void Activate()   => _ctx?.UIRegistry.ShowDockablePanel("my-panel");
    public void Deactivate() => _ctx?.UIRegistry.HideDockablePanel("my-panel");
    public void Dispose()    { }

    public FrameworkElement CreateOptionsPage() => new MyOptionsPage();
}
```

---

## IIDEHostContext — Available Services

| Property | Contract | Description |
|----------|----------|-------------|
| `HexEditorService` | `IHexEditorService` | Read bytes, search, go to offset |
| `CodeEditorService` | `ICodeEditorService` | Active code editor content |
| `OutputService` | `IOutputService` | Write to Output panel |
| `ErrorPanelService` | `IErrorPanelService` | Post diagnostics (Info/Warning/Error) |
| `SolutionExplorerService` | `ISolutionExplorerService` | Open files, query project tree |
| `ParsedFieldService` | `IParsedFieldService` | Read parsed fields from HexEditor |
| `TerminalService` | `ITerminalService` | Execute commands, write output, history |
| `UIRegistry` | `IUIRegistry` | Show/Hide/Toggle/Focus panels |
| `EventBus` | `IPluginEventBus` | Subscribe/publish IDE-wide events |
| `FocusContextService` | `IFocusContextService` | Active editor focus |
| `PermissionService` | `IPermissionService` | Check/request permissions |
| `ThemeService` | `IThemeService` | Current theme, change notifications |

---

## Plugin Lifecycle

```mermaid
sequenceDiagram
    participant Host as WpfPluginHost
    participant ALC as PluginLoadContext
    participant Plugin as IWpfHexEditorPluginV2
    participant IDE as IIDEHostContext

    Host->>ALC: Load assembly (collectible)
    ALC->>Plugin: new PluginImpl()
    Host->>Plugin: Init(context)
    Plugin->>IDE: Register panels, commands, options
    Host->>Plugin: Activate()
    Note over Plugin: Plugin running
    Host->>Plugin: Deactivate()
    Host->>Plugin: Dispose()
    Host->>ALC: Unload() — clears ALC reference
    Note over ALC: GC collects all plugin assemblies (no restart)
```

---

## Manifest Format

```json
{
  "id":             "com.example.myplugin",
  "name":           "My Plugin",
  "version":        "1.0.0",
  "description":    "Does something awesome",
  "author":         "Jane Dev",
  "entryPoint":     "MyPlugin.dll",
  "minHostVersion": "0.2.0",
  "capabilities":   ["HexEditor", "Terminal"],
  "permissions":    ["ReadFile", "WriteOutput"]
}
```

Auto-generate from `.csproj` with `PackagingTool`:
```xml
<PropertyGroup>
  <PluginId>com.example.myplugin</PluginId>
  <PluginVersion>1.0.0</PluginVersion>
  <PluginEntryPoint>MyPlugin.dll</PluginEntryPoint>
  <PluginAuthor>Jane Dev</PluginAuthor>
</PropertyGroup>
```

---

## Packaging

```bash
# Build
dotnet build MyPlugin.csproj -c Release

# Package → .whxplugin (ZIP with manifest + DLL)
whxpack --input bin/Release/net8.0-windows --output MyPlugin.whxplugin

# Install (silent for CI)
WpfHexEditor.PluginInstaller.exe --file MyPlugin.whxplugin --silent
```

---

## First-Party Plugins

| Plugin | Wraps | Options Page |
|--------|-------|-------------|
| `DataInspector` | DataInspectorPanel | Display format, endianness, auto-refresh |
| `StructureOverlay` | StructureOverlayPanel | — |
| `FileStatistics` | FileStatisticsPanel | — |
| `PatternAnalysis` | PatternAnalysisPanel | — |
| `FileComparison` | FileComparisonPanel | — |
| `ArchiveStructure` | ArchiveStructurePanel | — |
| `CustomParserTemplate` | CustomParserTemplatePanel | — |

---

## See Also

- **[Terminal](Terminal)** — `ITerminalService` usage from plugins
- **[Plugin Monitoring](Plugin-Monitoring)** — CPU/memory diagnostics
- **[Architecture](Architecture)** — plugin lifecycle diagram
- **[FAQ](FAQ)** — plugin FAQs
