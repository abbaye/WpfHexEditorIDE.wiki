# Frequently Asked Questions

---

## IDE Application

### Q: How do I run the full IDE?

**A:** Clone the repository, open the solution, and run:

```bash
git clone https://github.com/abbaye/WpfHexEditorIDE.git
```

Open `WpfHexEditorControl.sln` in Visual Studio 2022, set **WpfHexEditor.App** as the startup project, and press F5.

---

### Q: What .NET version is required?

**A:** .NET 8.0-windows exclusively.

- ✅ **.NET 8.0-windows** — full performance: Span\<T\>, SIMD, PGO
- ❌ .NET Framework 4.8 — dropped in V2 (Feb 2026)

> The legacy V1 NuGet package (`WPFHexaEditor`) still supports .NET Framework 4.8 but is no longer maintained.

---

### Q: Where are plugins installed?

**A:** `WpfPluginHost` discovers plugins from two locations (in order):
1. `%AppData%\WpfHexEditor\Plugins\<PluginId>\`
2. `<IDE_EXE>\bin\Plugins\<PluginId>\`

Each plugin folder must contain a `manifest.json` and the plugin `.dll`.

---

### Q: How do I write a plugin?

**A:** Reference `WpfHexEditor.SDK` and implement `IWpfHexEditorPluginV2`:

```csharp
public class MyPlugin : IWpfHexEditorPluginV2
{
    public string Id      => "com.example.myplugin";
    public string Name    => "My Plugin";
    public string Version => "1.0.0";
    public string? Description => null;

    public void Init(IIDEHostContext context)
    {
        context.UIRegistry.RegisterPanel("my-panel", "My Panel", () => new MyPanelView());
        context.EventBus.Subscribe<FileOpenedEvent>(e =>
            context.OutputService.WriteLine($"Opened: {e.FilePath}"));
    }

    public void Activate()   => /* show panels */ ;
    public void Deactivate() => /* hide panels */ ;
    public void Dispose()    => /* cleanup */ ;
}
```

Package with `whxpack` CLI → produces a `.whxplugin` archive.

👉 See [Plugin System](Plugin-System) for the full guide.

---

### Q: How do I open the terminal?

**A:** `Ctrl+`` ` or **Tools → Terminal**. Type `help` for all available commands.

👉 See [Terminal](Terminal) for command reference and scripting guide.

---

### Q: How do I change the IDE theme?

**A:** **Tools → Options → Theme** — 8 built-in themes available, switches instantly with no restart.

Themes: Dark · Light · VS2022Dark · DarkGlass · Minimal · Office · Cyberpunk · VisualStudio

---

### Q: How do I monitor plugin CPU and memory usage?

**A:** **Tools → Plugin Monitoring** — shows real-time per-plugin CPU% and memory charts.

👉 See [Plugin Monitoring](Plugin-Monitoring).

---

### Q: How do I open a project or solution?

**A:** **File → Open Project / Solution** or drag a `.whsln` / `.whproj` file onto the IDE. The Solution Explorer will populate with the project tree.

---

### Q: Can I use the HexEditor control without the IDE?

**A:** Yes — `WpfHexEditor.HexEditor` is a standalone WPF UserControl:

```xml
<ProjectReference Include="..\WpfHexEditor.Core\WpfHexEditor.Core.csproj" />
<ProjectReference Include="..\WpfHexEditor.HexEditor\WpfHexEditor.HexEditor.csproj" />
```
```xml
<hex:HexEditor FileName="data.bin" />
```

---

## HexEditor Control

### Q: How do I load a file?

**A:**
```csharp
hexEditor.FileName = @"C:\data\myfile.bin";
```

Or async (large files):
```csharp
var progress = new Progress<double>(p => progressBar.Value = p);
await hexEditor.OpenAsync("large.bin", progress);
```

---

### Q: How do I save changes?

**A:**
```csharp
hexEditor.Save();       // In-place (modifications only: 100x faster)
hexEditor.SaveAs(path); // New file
```

---

### Q: How do I search for a byte pattern?

**A:**
```csharp
var pattern = new byte[] { 0xDE, 0xAD, 0xBE, 0xEF };
long position = hexEditor.FindFirst(pattern);     // Returns -1 if not found
var all = hexEditor.FindAll(pattern, highlight: true);
```

---

### Q: How do I make the control read-only?

**A:**
```csharp
hexEditor.ReadOnlyMode = true;
```

---

### Q: How do I enable insert mode?

**A:**
```csharp
hexEditor.AllowInsertMode = true;
// Press Insert key to toggle between Insert and Overwrite
```

> Insert Mode bug (#145) was fixed in V2 — `FFFFFFFF` now produces `FF FF FF FF` correctly.

---

### Q: Can I highlight specific byte ranges?

**A:**
```csharp
hexEditor.AddHighlight(0, 256, Colors.LightBlue, "File Header");
hexEditor.AddHighlight(0x1000, 2048, Colors.LightGreen, "Data Section");
```

---

### Q: How do I use custom character tables (TBL)?

**A:**
```csharp
hexEditor.LoadTBL(@"C:\tables\pokemon.tbl");
// Or via IDE: project item link (.bin ↔ .tbl)
```

---

### Q: Can I open files > 1 GB?

**A:** Yes — WpfHexEditor uses lazy loading and only renders the visible viewport. For very large files, use `OpenAsync()` with a progress callback.

---

### Q: Can I use this in WinForms?

**A:** Yes via `ElementHost`:
```csharp
var host = new ElementHost { Dock = DockStyle.Fill };
host.Child = new WpfHexEditor.HexEditor.HexEditor();
this.Controls.Add(host);
```

---

## Search & Performance

### Q: Why is search so fast?

**A:** Three layers of optimization:

```mermaid
flowchart LR
    Req["Search request"] --> LRU["LRU Cache\n10-100x for repeated searches"]
    LRU -->|miss| BM["Boyer-Moore-Horspool\nalgorithm"]
    BM -->|large file| Par["Parallel.For\nacross CPU cores\n2-4x faster"]
    BM -->|single byte| SIMD["SIMD AVX2/SSE2\n4-8x faster"]
```

---

### Q: What is the LRU search cache?

**A:** `SearchCacheService` stores the last N search results. Repeating a search for the same pattern returns immediately from cache — no file scan.

Cache is automatically **invalidated** at all 11 edit points (modify, insert, delete, undo, redo, load, save…).

---

## Troubleshooting

### Q: A panel shows a blank placeholder after restart

**A:** This was a bug where `BuildContentForItem()` in MainWindow didn't handle all ContentId cases. Fixed in the current version — Terminal and Plugin Monitoring panels now restore correctly.

---

### Q: Plugin Manager shows unstyled items

**A:** Ensure your theme file defines all `PM_*` brush keys. All 8 built-in themes include them. If using a custom theme, add the missing keys.

---

### Q: Auto-scroll in Terminal goes too far

**A:** Fixed — `BringIntoView()` is now deferred with `DispatcherPriority.Background` and suppresses re-entry via `_suppressAutoScrollPause`.

---

### Q: Changes aren't saving

**A:** Call `Save()` (V2 API) — not `SubmitChanges()` (V1 legacy, removed in V2.6.0).

---

## Versions

### Q: What version is current?

**A:** **0.2.0** (Unreleased, 2026-03) — IDE + Plugin System milestone.

See [CHANGELOG](https://github.com/abbaye/WpfHexEditorIDE/blob/master/CHANGELOG.md) for the full history.

---

### Q: What was removed in V2.6.0?

**A:** All legacy V1 code — 17,093 lines:
- `HexEditorLegacy.xaml/.cs`
- `ByteProviderLegacy.cs`
- 6 legacy sample projects
- V1 rendering classes (`BaseByte`, `HexByte`, `StringByte`, `FastTextLine`)
- V1 search dialogs

`CompatibilityLayer.cs` (725 LOC) is **kept** — zero API migration required.

---

**Still have questions?** [GitHub Discussions](https://github.com/abbaye/WpfHexEditorIDE/discussions)
