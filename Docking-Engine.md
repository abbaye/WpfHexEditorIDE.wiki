# Docking Engine

`WpfHexEditor.Docking.Wpf` is a **100% in-house** Visual Studio–style docking engine — zero third-party dependency, fully themed.

---

## Architecture

```mermaid
flowchart TD
    Host["IDockHost\n(MainWindow)"]
    DockTabControl["DockTabControl\nTab strip per zone"]
    AutoHideBar["AutoHideBar\nLeft / Right / Bottom"]
    AutoHideFlyout["AutoHideFlyout\nAnimated slide-in panel"]
    Preview["AutoHideBarHoverPreview\nSnapshot on hover"]
    Serializer["DockLayoutSerializer\nSave / Restore layout"]
    Dto["DockItemDto\nSerializable state"]
    Themes["ResourceDictionary\n8 built-in themes"]

    Host --> DockTabControl
    Host --> AutoHideBar
    AutoHideBar --> AutoHideFlyout
    AutoHideBar --> Preview
    Host --> Serializer
    Serializer --> Dto
    Host --> Themes
```

---

## Key Classes

| Class | Responsibility |
|-------|----------------|
| `IDockHost` | Contract implemented by `MainWindow` — entry point for all docking operations |
| `DockTabControl` | Tab strip that hosts dockable panels; vertical drag triggers float |
| `DockTabHeader` | Tab header with title, icon, close button and color indicator |
| `AutoHideBar` | Collapsed panel strip on window edges (left/right/bottom) |
| `AutoHideFlyout` | Animated slide-in panel shown when clicking an AutoHide tab |
| `AutoHideBarHoverPreview` | Snapshot thumbnail shown on AutoHide tab hover |
| `DockItemSourceSynchronizer` | Keeps the `ItemsSource` of a `DockTabControl` in sync with the ViewModel list |
| `DockTabEventWirer` | Connects drag/drop, keyboard, and close events on each tab item |

---

## Features

| Feature | Description |
|---------|-------------|
| **Float** | Drag any tab out of the strip → independent `Window` |
| **Dock** | Drag a floating window over a drop zone → re-docks |
| **Auto-hide** | Pin/unpin collapses panel to edge strip |
| **Tab groups** | Multiple groups per zone, each a `DockTabControl` |
| **Colored tabs** | Per-tab color picker via `TabSettingsDialog` |
| **Live themes** | Switch among 8 themes at runtime — no restart |
| **Layout persistence** | Serialize entire layout to JSON (`DockItemDto`) and restore on next launch |
| **Hover preview** | Hovering an auto-hide tab shows a snapshot of the panel content |

---

## Layout Persistence

Layout is serialized as a tree of `DockItemDto` objects to JSON.

```csharp
// Save layout (called by MainWindow on close)
string json = DockLayoutSerializer.Serialize(dockHost);
File.WriteAllText(layoutPath, json);

// Restore layout (called by MainWindow on load)
DockLayoutSerializer.Deserialize(dockHost, json, BuildContentForItem);
```

The `BuildContentForItem` callback maps a `ContentId` string back to a WPF `FrameworkElement`.
See [ContentId Routing](ContentId-Routing) for the full mapping table.

---

## Adding a New Dockable Panel

### 1. Create the UserControl

```csharp
public partial class MyPanel : UserControl
{
    public MyPanel() => InitializeComponent();
}
```

### 2. Register a ContentId

In `MainWindow.Editors.cs`, add a constant and a factory method:

```csharp
private const string MyPanelContentId = "panel-my-panel";

private FrameworkElement CreateMyPanelContent() => new MyPanel
{
    DataContext = new MyPanelViewModel()
};
```

### 3. Wire into BuildContentForItem

```csharp
case MyPanelContentId:
    return CreateMyPanelContent();
```

### 4. Open programmatically

```csharp
// Via IDockHost directly
dockHost.OpenOrFocus(MyPanelContentId, "My Panel", CreateMyPanelContent);

// Via plugin UIRegistry
context.UIRegistry.ShowDockablePanel("my-panel");
```

---

## Auto-Hide Usage

```csharp
// Collapse a panel to the auto-hide bar (right edge)
dockHost.MoveToAutoHide(MyPanelContentId, Dock.Right);

// Expand an auto-hidden panel
dockHost.ExpandAutoHide(MyPanelContentId);
```

---

## Themes

The docking engine reads `Dock*` brush keys from the active `ResourceDictionary`:

| Key | Description |
|-----|-------------|
| `DockBackgroundBrush` | Main docking area background |
| `DockTabBackgroundBrush` | Tab strip background |
| `DockTabSelectedBrush` | Active tab highlight |
| `DockTabHoverBrush` | Tab hover state |
| `DockTabBorderBrush` | Tab separator lines |
| `DockTabForegroundBrush` | Tab title text |
| `DockFloatBorderBrush` | Floating window border |
| `DockAutoHideBarBrush` | Auto-hide edge strip |
| `DockDropIndicatorBrush` | Drop zone highlight during drag |

All 8 built-in themes define every `Dock*` key.
See [Architecture — Themes](Architecture#themes) for the full theme list.

---

## See Also

- [Architecture](Architecture) — full IDE architecture
- [ContentId Routing](ContentId-Routing) — panel/editor ID mapping
- [Plugin System](Plugin-System) — `IUIRegistry.ShowDockablePanel()`
