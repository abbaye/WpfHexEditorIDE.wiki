# Project System

`WpfHexEditor.ProjectSystem` manages solutions, projects, and per-file state persistence using `.whsln` / `.whproj` format files.

---

## Architecture

```mermaid
flowchart TD
    App["WpfHexEditor.App\nMainWindow.ProjectSystem.cs"]
    SM["SolutionManager\nopen · close · create · save"]
    Sol["ISolution / SolutionDto\n.whsln JSON file"]
    Proj["IProject / ProjectDto\n.whproj JSON file"]
    User["SolutionUserDto\n.whsln.user sidecar\n(machine-local state)"]
    Items["IProjectItem\nfiles + virtual folders"]
    Migrate["MigrationPipeline\nIFormatMigrator chain\n.v{N}.bak backup"]
    Persist["IEditorPersistable\nbookmarks · scroll · encoding\nunsaved edits (.whchg)"]

    App --> SM
    SM --> Sol
    SM --> Proj
    Sol --> User
    Sol --> Items
    Proj --> Items
    SM --> Migrate
    Items --> Persist
```

---

## File Formats

| File | Format | Description |
|------|--------|-------------|
| `*.whsln` | JSON | Solution root — references projects, solution folders |
| `*.whproj` | JSON | Project — references files, virtual folders, item metadata |
| `*.whsln.user` | JSON | Machine-local sidecar — tree expand state, recent tabs, layout hints |
| `*.whchg` | Binary | Companion to a binary file — stores pending in-memory edits |

All formats carry a `Version` integer field used by `MigrationPipeline`.

---

## Solution / Project Model

```
ISolution
├── string Name
├── string FilePath
├── int SourceFormatVersion
├── bool IsReadOnlyFormat          ← true when file cannot be upgraded
├── IReadOnlyList<IProject> Projects
└── IReadOnlyList<ISolutionFolder> Folders

IProject
├── string Name
├── string ProjectFilePath
└── IReadOnlyList<IProjectItem> Items

IProjectItem
├── string Id                      ← stable GUID, used as ContentId key
├── string Name
├── string RelativePath            ← relative to .whproj dir
├── bool IsVirtual                 ← virtual (no physical file)
└── Dictionary<string,string> Metadata  ← editor prefs, ActiveEditorId…
```

---

## SolutionManager API

```csharp
ISolutionManager sm = serviceProvider.GetRequiredService<ISolutionManager>();

// Create a new blank solution
ISolution sol = await sm.CreateAsync("MySolution", @"C:\Projects\MySolution");

// Open an existing solution
ISolution sol = await sm.OpenAsync(@"C:\Projects\MySolution\MySolution.whsln");

// Add a project
IProject proj = await sm.AddProjectAsync(sol, "MyProject", @"C:\Projects\MyProject");

// Add a file to a project
IProjectItem item = await sm.AddItemAsync(proj, @"C:\Data\firmware.bin");

// Save everything
await sm.SaveAsync(sol);

// Close
await sm.CloseAsync(sol);
```

---

## Migration Pipeline

When a solution or project file has an older `Version`, `MigrationPipeline` upgrades it automatically:

```mermaid
flowchart LR
    Open["Open .whsln"] --> Check{"Version ==\nCurrentVersion?"}
    Check -->|Yes| Load["Load directly"]
    Check -->|No| Backup["Create .v{N}.bak"]
    Backup --> Run["Run IFormatMigrator chain\n(v1→v2→v3…)"]
    Run --> Update["Set Version = CurrentVersion"]
    Update --> Save["Save upgraded file"]
    Save --> Load
```

### Implementing a Migrator

```csharp
public sealed class V1ToV2Migrator : IFormatMigrator
{
    public int FromVersion => 1;
    public int ToVersion   => 2;

    public void Migrate(SolutionDto dto)
    {
        // e.g. move layout JSON from .whsln to .whsln.user
        dto.DeprecatedLayoutJson = null;
    }
}
```

Register in `MigrationPipeline`:
```csharp
MigrationPipeline.Register(new V1ToV2Migrator());
```

`ISolution.IsReadOnlyFormat` is `true` when the file cannot be written (e.g. opened from a read-only location). The IDE will warn the user and block save.

---

## Per-File State Persistence (IEditorPersistable)

Editors that implement `IEditorPersistable` can round-trip their state through the project system:

```csharp
public interface IEditorPersistable
{
    EditorConfigDto  GetEditorConfig();
    void             ApplyEditorConfig(EditorConfigDto config);

    byte[]?          GetUnsavedModifications();
    void             ApplyUnsavedModifications(byte[] data);

    ChangesetSnapshot GetChangesetSnapshot();
    void              ApplyChangeset(ChangesetDto changeset);
    void              MarkChangesetSaved();

    IReadOnlyList<BookmarkDto>? GetBookmarks();
    void ApplyBookmarks(IReadOnlyList<BookmarkDto> bookmarks);
}
```

**What is persisted per file:**

| Data | Storage | Notes |
|------|---------|-------|
| Bytes/line, encoding | `IProjectItem.Metadata` | Restored on next open |
| Bookmarks | `IProjectItem.Metadata` | Named offsets |
| Scroll position, caret | `EditorConfigDto` | Session restore |
| Pending byte edits | `.whchg` companion file | Survives IDE restart |

---

## Virtual Folders

Projects support both **physical folders** (mirroring a directory on disk) and **virtual folders** (grouping only inside the IDE):

```csharp
// Add a virtual folder
IProjectFolder folder = await sm.AddVirtualFolderAsync(proj, "Headers");

// Add a file under it
IProjectItem item = await sm.AddItemAsync(folder, @"C:\Data\header.bin");
```

Virtual folders have `RelativePath = null` in the DTO.

---

## See Also

- [Architecture](Architecture) — project system in context
- [Editor Registry](Editor-Registry) — `IEditorPersistable` and format selection
- [ContentId Routing](ContentId-Routing) — `doc-proj-{itemId}` tab lifecycle
