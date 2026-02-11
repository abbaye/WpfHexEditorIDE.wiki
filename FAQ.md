# Frequently Asked Questions (FAQ)

## 📦 Installation & Setup

### Q: How do I install WPF HexEditor?

**A:** Use NuGet Package Manager:
```bash
dotnet add package WPFHexaEditor
```

Or download from [NuGet.org](https://www.nuget.org/packages/WPFHexaEditor/)

### Q: What .NET versions are supported?

**A:** WPF HexEditor supports:
- ✅ .NET Framework 4.8
- ✅ .NET 8.0-windows
- ❌ .NET 7.0 (discontinued for security)

### Q: Can I use this in a WinForms application?

**A:** Yes! Use `ElementHost` to embed the WPF control. See the [WinForms Sample](https://github.com/abbaye/WpfHexEditorControl/tree/master/Sources/Samples/WpfHexEditor.Sample.Winform)

```csharp
var elementHost = new ElementHost
{
    Dock = DockStyle.Fill,
    Child = new WpfHexaEditor.HexEditor()
};
this.Controls.Add(elementHost);
```

## 🔧 Common Operations

### Q: How do I load a file?

**A:** Set the `FileName` property:
```csharp
HexEdit.FileName = @"C:\data\myfile.bin";
```

### Q: How do I save changes?

**A:** Call `SubmitChanges()`:
```csharp
HexEdit.SubmitChanges();
```

Changes are kept in memory until you submit them.

### Q: How do I work with streams instead of files?

**A:** Use the `Stream` property:
```csharp
using var stream = File.OpenRead("data.bin");
HexEdit.Stream = stream;
```

### Q: How do I select bytes programmatically?

**A:** Set `SelectionStart` and `SelectionStop`:
```csharp
HexEdit.SelectionStart = 100;
HexEdit.SelectionStop = 200;
byte[] selected = HexEdit.GetSelectionByteArray();
```

## 🔍 Search & Replace

### Q: How do I search for a byte pattern?

**A:** Use `FindFirst()`, `FindNext()`, or `FindAll()`:
```csharp
byte[] pattern = new byte[] { 0x48, 0x65, 0x6C, 0x6C, 0x6F }; // "Hello"

// Find first
long position = HexEdit.FindFirst(pattern);

// Find all and highlight
var positions = HexEdit.FindAll(pattern, true);
```

### Q: Can I search for text strings?

**A:** Yes, convert the string to bytes first:
```csharp
string searchText = "Hello";
byte[] pattern = Encoding.ASCII.GetBytes(searchText);
HexEdit.FindFirst(pattern);
```

### Q: How do I replace bytes?

**A:** Use `ReplaceFirst()`, `ReplaceNext()`, or `ReplaceAll()`:
```csharp
byte[] find = new byte[] { 0x00, 0x00 };
byte[] replace = new byte[] { 0xFF, 0xFF };

HexEdit.ReplaceAll(find, replace);
```

## 🎨 Customization

### Q: How do I change the number of bytes per line?

**A:** Set the `BytePerLine` property:
```csharp
HexEdit.BytePerLine = 16; // Common values: 8, 16, 32
```

### Q: How do I make the control read-only?

**A:** Set `ReadOnlyMode`:
```csharp
HexEdit.ReadOnlyMode = true;
```

### Q: Can I customize colors?

**A:** Yes, many color properties are available:
```csharp
HexEdit.Foreground = Brushes.White;
HexEdit.Background = Brushes.Black;
HexEdit.SelectionBrush = Brushes.Blue;
HexEdit.ForegroundContrast = Brushes.Gray;
```

### Q: How do I hide the ASCII/text column?

**A:** Set `StringDataVisibility`:
```csharp
HexEdit.StringDataVisibility = Visibility.Collapsed;
```

## 📚 Advanced Features

### Q: What are TBL files and how do I use them?

**A:** TBL files define custom character encodings for game hacking and ROM editing.

```csharp
HexEdit.LoadTblFile(@"C:\tables\pokemon_gen1.tbl");
```

See [TBL Files](TBL-Files) for complete guide.

### Q: How do I use bookmarks?

**A:** Add bookmarks to mark positions:
```csharp
HexEdit.SetBookMark(1000); // Add bookmark at position 1000
HexEdit.SetPosition(1000, 1); // Jump to bookmark
HexEdit.ClearBookMark(1000); // Remove bookmark
```

### Q: Can I highlight specific byte ranges?

**A:** Yes, use `CustomBackgroundBlock`:
```csharp
HexEdit.AddCustomBackgroundBlock(100, 50, Colors.Yellow);
```

See [How to use CustomBackgroundBlock](How-to-use-CustomBackGroundBlock-(CBB)-in-code)

### Q: How do I insert bytes without overwriting?

**A:** Enable insert mode:
```csharp
HexEdit.AllowByteInsertion = true;
HexEdit.InsertByte(0xFF, 1000); // Insert at position 1000
```

## ⚠️ Troubleshooting

### Q: I get "OutOfMemoryException" with large files

**A:** Enable read-only mode for very large files:
```csharp
HexEdit.ReadOnlyMode = true;
```

For multi-GB files, the control uses memory-mapped files automatically.

### Q: Changes are not saved to disk

**A:** You must call `SubmitChanges()`:
```csharp
// Make modifications...
HexEdit.SubmitChanges(); // Actually write to file
```

### Q: File is locked / access denied

**A:** Ensure:
1. File is not open in another application
2. You have write permissions
3. File is not system-protected

### Q: Search results are incorrect after editing

**A:** This was a bug fixed in 2026. Update to latest version:
```bash
dotnet add package WPFHexaEditor --version 2.2.0
```

### Q: Undo doesn't work

**A:** Check that undo stack isn't cleared:
```csharp
// Check undo availability
if (HexEdit.UndoCount > 0)
{
    HexEdit.Undo();
}
```

Don't call `ClearUndoChange()` unless intentional.

## 🏗️ Architecture Questions

### Q: What is the service architecture?

**A:** WPF HexEditor uses 10 specialized services for business logic:
- ClipboardService, FindReplaceService, UndoRedoService, etc.

See [Architecture](Architecture) for details.

### Q: Can I use services without the UI control?

**A:** Yes! Services are decoupled and can be used standalone:
```csharp
var service = new FindReplaceService();
var provider = new ByteProvider("file.bin");
var position = service.FindFirst(provider, pattern, 0);
```

See [Service Usage Sample](https://github.com/abbaye/WpfHexEditorControl/tree/master/Sources/Samples/WpfHexEditor.Sample.ServiceUsage)

### Q: Are services thread-safe?

**A:** Stateless services (6/10) are thread-safe for read operations. Stateful services require synchronization for concurrent access.

## 🧪 Testing

### Q: How do I unit test code using HexEditor?

**A:** Use the service layer directly for testability:
```csharp
[Fact]
public void TestByteModification()
{
    var provider = new ByteProvider();
    var service = new ByteModificationService();

    var result = service.ModifyByte(provider, 0xFF, 100, 100, false);

    Assert.True(result.success);
}
```

See [Testing](Testing) page for complete guide.

## 🌍 Internationalization

### Q: What languages are supported?

**A:** Built-in support for:
- 🇬🇧 English (default)
- 🇨🇦 French Canadian
- 🇵🇱 Polish
- 🇧🇷 Brazilian Portuguese
- 🇷🇺 Russian
- 🇨🇳 Simplified Chinese

### Q: How do I change the language?

**A:** Language is selected automatically based on system locale. To force a language, modify the culture before creating the control.

## 📦 NuGet & Versioning

### Q: What's the latest version?

**A:** Version 2.2.0 (2026)

Check [NuGet](https://www.nuget.org/packages/WPFHexaEditor/) for updates.

### Q: How often are updates released?

**A:** Updates are released as needed for bug fixes and new features. Watch the [GitHub repository](https://github.com/abbaye/WpfHexEditorControl) for notifications.

## 🤝 Contributing

### Q: How can I contribute?

**A:** See [Contributing](Contributing) page for guidelines.

Ways to contribute:
- Report bugs
- Submit pull requests
- Improve documentation
- Add translations
- Create sample applications

### Q: Where do I report bugs?

**A:** Use the [GitHub Issue Tracker](https://github.com/abbaye/WpfHexEditorControl/issues)

## 📚 More Help

### Q: Where can I find more examples?

**A:** Check out:
- [Samples](Samples) - 8 working example applications
- [Getting Started](Getting-Started) - Quick start guide
- [API Reference](API-Reference) - Complete API documentation

### Q: Is there commercial support available?

**A:** WPF HexEditor is a community-driven open-source project. For commercial support, contact the author or hire a consultant familiar with the codebase.

---

**Still have questions?** Ask in [GitHub Discussions](https://github.com/abbaye/WpfHexEditorControl/discussions)!
