# Getting Started with WPF HexEditor

This guide will help you integrate WPF HexEditor into your application in minutes.

## 📦 Installation

### Option 1: NuGet Package (Recommended)

```bash
dotnet add package WPFHexaEditor
```

Or via Package Manager Console:
```powershell
Install-Package WPFHexaEditor
```

### Option 2: From Source

1. Clone the repository:
```bash
git clone https://github.com/abbaye/WpfHexEditorControl.git
```

2. Build the project:
```bash
cd WpfHexEditorControl/Sources
dotnet build WPFHexaEditor/WpfHexEditorCore.csproj
```

3. Reference `WPFHexaEditor.dll` in your project

## 🎯 Basic Usage

### Step 1: Add Namespace to XAML

```xaml
<Window x:Class="YourApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:hex="clr-namespace:WpfHexaEditor;assembly=WPFHexaEditor"
        Title="Hex Editor" Height="450" Width="800">

    <!-- Your content here -->

</Window>
```

### Step 2: Add HexEditor Control

```xaml
<hex:HexEditor x:Name="HexEdit"
               Width="Auto"
               Height="Auto"
               Margin="10"/>
```

### Step 3: Load a File (Code-Behind)

```csharp
public MainWindow()
{
    InitializeComponent();

    // Load a file
    HexEdit.FileName = @"C:\data\myfile.bin";
}
```

## 📝 Simple Example

### Complete XAML

```xaml
<Window x:Class="HexEditorApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:hex="clr-namespace:WpfHexaEditor;assembly=WPFHexaEditor"
        Title="My Hex Editor" Height="600" Width="900">

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Toolbar -->
        <ToolBar Grid.Row="0">
            <Button Content="Open" Click="OpenButton_Click"/>
            <Button Content="Save" Click="SaveButton_Click"/>
            <Separator/>
            <Button Content="Undo" Click="UndoButton_Click"/>
            <Button Content="Redo" Click="RedoButton_Click"/>
        </ToolBar>

        <!-- Hex Editor -->
        <hex:HexEditor x:Name="HexEdit"
                       Grid.Row="1"
                       ByteModified="HexEdit_ByteModified"/>

        <!-- Status Bar -->
        <StatusBar Grid.Row="2">
            <TextBlock x:Name="StatusText" Text="Ready"/>
        </StatusBar>
    </Grid>
</Window>
```

### Complete Code-Behind

```csharp
using System.Windows;
using Microsoft.Win32;

namespace HexEditorApp
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void OpenButton_Click(object sender, RoutedEventArgs e)
        {
            var dialog = new OpenFileDialog();
            if (dialog.ShowDialog() == true)
            {
                HexEdit.FileName = dialog.FileName;
                StatusText.Text = $"Opened: {dialog.FileName}";
            }
        }

        private void SaveButton_Click(object sender, RoutedEventArgs e)
        {
            HexEdit.SubmitChanges();
            StatusText.Text = "Changes saved";
        }

        private void UndoButton_Click(object sender, RoutedEventArgs e)
        {
            HexEdit.Undo();
        }

        private void RedoButton_Click(object sender, RoutedEventArgs e)
        {
            HexEdit.Redo();
        }

        private void HexEdit_ByteModified(object sender, EventArgs e)
        {
            StatusText.Text = "Modified";
        }
    }
}
```

## 🔧 Common Operations

### Working with Files

```csharp
// Open file
HexEdit.FileName = @"C:\data\file.bin";

// Save changes
HexEdit.SubmitChanges();

// Close file
HexEdit.CloseProvider();
```

### Working with Streams

```csharp
// Open stream
using var stream = File.OpenRead("data.bin");
HexEdit.Stream = stream;

// Get stream
var currentStream = HexEdit.Stream;
```

### Selection Operations

```csharp
// Select bytes
HexEdit.SelectionStart = 100;
HexEdit.SelectionStop = 200;

// Get selected bytes
byte[] selectedData = HexEdit.GetSelectionByteArray();

// Fill selection with byte
HexEdit.FillWithByte(0xFF);
```

### Search Operations

```csharp
// Find pattern
byte[] pattern = new byte[] { 0x48, 0x65, 0x6C, 0x6C, 0x6F }; // "Hello"

// Find first occurrence
long position = HexEdit.FindFirst(pattern);

// Find all occurrences
var positions = HexEdit.FindAll(pattern, true); // true = highlight
```

### Undo/Redo

```csharp
// Undo last change
HexEdit.Undo();

// Redo
HexEdit.Redo();

// Clear history
HexEdit.ClearUndoChange();

// Check if can undo
bool canUndo = HexEdit.UndoCount > 0;
```

## 🎨 Basic Customization

```csharp
// Set byte per line
HexEdit.BytePerLine = 16;

// Set read-only mode
HexEdit.ReadOnlyMode = true;

// Enable insert mode
HexEdit.AllowByteInsertion = true;

// Set colors
HexEdit.Foreground = Brushes.White;
HexEdit.Background = Brushes.Black;
HexEdit.SelectionBrush = Brushes.Blue;
```

## 📚 Next Steps

- **[API Reference](API-Reference)** - Complete property and method reference
- **[Samples](Samples)** - Working examples for advanced features
- **[Architecture](Architecture)** - Understanding the service layer
- **[Services](Services)** - Using services directly in your code

## ⚠️ Common Issues

### Issue: File is locked
**Solution:** Ensure file isn't open in another application

### Issue: OutOfMemoryException
**Solution:** Enable read-only mode for very large files:
```csharp
HexEdit.ReadOnlyMode = true;
```

### Issue: Changes not saved
**Solution:** Call `SubmitChanges()` to persist modifications:
```csharp
HexEdit.SubmitChanges();
```

## 💡 Tips

- Use `ByteModified` event to track changes
- Enable `AllowByteInsertion` for dynamic file size
- Set `BytePerLine` to 8, 16, or 32 for optimal display
- Use `ReadOnlyMode` for viewing large files
- Call `SubmitChanges()` to save, or changes remain in memory

---

**Ready for more?** Check out the [Samples](Samples) page for advanced usage examples!
