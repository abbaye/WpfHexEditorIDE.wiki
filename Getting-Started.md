# Getting Started

This guide walks you through running the IDE and embedding the HexEditor control in your own project.

---

## Option A — Run the Full IDE

### 1. Clone

```bash
git clone https://github.com/abbaye/WpfHexEditorIDE.git
```

### 2. Open in Visual Studio 2022+

Open `WpfHexEditorControl.sln`.

### 3. Set Startup Project

Right-click **WpfHexEditor.App** → **Set as Startup Project**.

### 4. Run

Press **F5**. The IDE opens with the Welcome Panel.

```mermaid
flowchart LR
    Clone["git clone"] --> Open["Open .sln\nVisual Studio 2022"]
    Open --> Startup["Set WpfHexEditor.App\nas Startup Project"]
    Startup --> Run["F5 → IDE launches"]
    Run --> Welcome["Welcome Panel\nwith recent files and changelog"]
```

---

## IDE Quick Tour

### Open a File

**File → Open File** (`Ctrl+O`) or drag any binary file onto the editor area.

The IDE auto-detects the format from 400+ `.whfmt` definitions and routes it to the best editor:
- Binary / unknown → **HexEditor**
- JSON / XML / code → **Code Editor**
- Image (PNG, BMP, JPEG…) → **Image Viewer**
- ZIP / archive → **Structure Editor**

### Open a Project

**File → Open Project / Solution** → select a `.whsln` or `.whproj` file.

The Solution Explorer populates with the project tree. You can also drag `.whsln` files directly onto the IDE.

### Create a New File

**File → New File** → choose a template (Binary, TBL, JSON, Text).

---

## IDE Layout

```
┌────────────────────────────────────────────────────────────────┐
│  Menu bar  │  Toolbar  │                               │ Status │
├────────────┴───────────┴───────────────────────────────┴───────┤
│ Solution   │                                                     │
│ Explorer   │           Document / Editor Area                    │
│  (left)    │         (tabs, floating windows)                    │
│            │                                                     │
├────────────┤─────────────────────────────────────────────────────┤
│ Properties │    Terminal / Output / Error / Plugin panels        │
│  (bottom)  │              (bottom dock group)                    │
└────────────┴─────────────────────────────────────────────────────┘
```

All panels can be **dragged, floated, auto-hidden, or tabbed** anywhere in the layout.

---

## Key Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+S` | Save active file |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+F` | Quick search bar (inline) |
| `Ctrl+Shift+F` | Advanced search dialog |
| `Ctrl+`` ` | Toggle terminal |
| `F4` | Toggle Properties panel |
| `Ctrl+Shift+P` | Plugin Manager |

---

## Option B — Embed the HexEditor Control

### 1. Add Project References

```xml
<ItemGroup>
  <ProjectReference Include="..\WpfHexEditor.Core\WpfHexEditor.Core.csproj" />
  <ProjectReference Include="..\WpfHexEditor.HexEditor\WpfHexEditor.HexEditor.csproj" />
</ItemGroup>
```

### 2. Add to XAML

```xml
<Window xmlns:hex="clr-namespace:WpfHexEditor.HexEditor;assembly=WpfHexEditor.HexEditor">
  <hex:HexEditor x:Name="HexEdit" FileName="data.bin" />
</Window>
```

### 3. Code-Behind Basics

```csharp
// Open file
HexEdit.FileName = @"C:\data\myfile.bin";

// Read a byte
byte value = HexEdit.GetByte(0x100);

// Modify a byte
HexEdit.ModifyByte(0xFF, 0x100);

// Save
HexEdit.Save();

// Undo
if (HexEdit.CanUndo) HexEdit.Undo();
```

### 4. Async Open (large files)

```csharp
var progress = new Progress<double>(p => progressBar.Value = p);
await HexEdit.OpenAsync("large.bin", progress);
```

---

## Write Your First Plugin

### 1. Create a class library targeting `net8.0-windows`

```bash
dotnet new classlib -n MyPlugin -f net8.0-windows
```

### 2. Reference the SDK

```xml
<ProjectReference Include="..\WpfHexEditor.SDK\WpfHexEditor.SDK.csproj" />
```

### 3. Implement the plugin

```csharp
using WpfHexEditor.SDK;

public class MyPlugin : IWpfHexEditorPluginV2
{
    public string Id          => "com.example.myplugin";
    public string Name        => "My Plugin";
    public string Version     => "1.0.0";
    public string? Description => "My first plugin";

    private IIDEHostContext? _ctx;

    public void Init(IIDEHostContext context)
    {
        _ctx = context;
        context.UIRegistry.RegisterPanel("my-panel", "My Panel", () => new MyPanelView());
        context.OutputService.WriteLine("My Plugin loaded.");
    }

    public void Activate()   => _ctx?.UIRegistry.ShowDockablePanel("my-panel");
    public void Deactivate() => _ctx?.UIRegistry.HideDockablePanel("my-panel");
    public void Dispose()    { }
}
```

### 4. Create manifest.json

```json
{
  "id":         "com.example.myplugin",
  "name":       "My Plugin",
  "version":    "1.0.0",
  "entryPoint": "MyPlugin.dll"
}
```

### 5. Copy to plugin folder and run

Copy the output folder to `%AppData%\WpfHexEditor\Plugins\com.example.myplugin\` and restart the IDE.

👉 See [Plugin System](Plugin-System) for full packaging with `whxpack` CLI.

---

## Use the Terminal

Open the terminal (`Ctrl+`` `) and try:

```
help                        # list all commands
list-files                  # list files in current directory
open-file C:\data\test.bin  # open a file
search DE AD BE EF          # search in active HexEditor
read-hex 0x0 16             # read 16 bytes at offset 0
plugin-list                 # list loaded plugins
status                      # IDE status summary
```

👉 See [Terminal](Terminal) for the full command reference.

---

## Next Steps

- **[Architecture](Architecture)** — understand how the IDE is built
- **[Plugin System](Plugin-System)** — build and package plugins
- **[Terminal](Terminal)** — commands, scripting, plugin API
- **[Plugin Monitoring](Plugin-Monitoring)** — monitor plugin performance
- **[API Reference](API-Reference)** — complete HexEditor control API
- **[FAQ](FAQ)** — common questions and troubleshooting
