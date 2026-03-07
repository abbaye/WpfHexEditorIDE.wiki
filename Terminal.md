# Terminal Panel

The integrated terminal provides a command-line interface inside the IDE — 31+ built-in commands, `.hxscript` file execution, colored output, and a plugin API.

---

## Opening

| Method | Action |
|--------|--------|
| `Ctrl+`` ` | Toggle terminal |
| **Tools → Terminal** | Open / focus |
| `open-panel terminal` | From another terminal command |

---

## Architecture

```mermaid
flowchart TD
    subgraph Core["WpfHexEditor.Core.Terminal"]
        Reg["TerminalCommandRegistry\n31+ commands + tab completion"]
        Hist["CommandHistory\npersistent cross-session"]
        Script["HxScriptEngine\n.hxscript file execution"]
        ICtx["ITerminalContext\nCWD · output · dispatch"]
        IOut["ITerminalOutput\nWriteLine · WriteTable · Clear"]
    end

    subgraph WPF["WpfHexEditor.Terminal"]
        Panel["TerminalPanel.xaml\nRichTextBox output · input row · toolbar"]
        VM["TerminalPanelViewModel\nimplements ITerminalContext + ITerminalOutput"]
        Export["TerminalExportService\n6 export formats"]
        Mode["TerminalMode\nInteractive · Script · ReadOnly"]
    end

    subgraph SDKLayer["WpfHexEditor.SDK"]
        ITS["ITerminalService\nplugin-facing contract"]
    end

    VM --> Reg
    VM --> Hist
    VM --> Script
    VM --> Export
    Panel --> VM
    ITS --> VM
```

---

## Terminal Modes

| Mode | Prompt | Description |
|------|--------|-------------|
| **Interactive** | `HX>` | Normal — user types and runs commands |
| **Script** | `SCR>` | Running a `.hxscript` — input disabled |
| **ReadOnly** | `RO>` | Output-only — no input accepted |

Switch via toolbar or: `set-mode interactive`

---

## Built-In Commands

### Core
| Command | Description |
|---------|-------------|
| `clear` | Clear output |
| `echo <text>` | Print text |
| `exit` | Close terminal |
| `help [cmd]` | List commands or show help |
| `history` | Show command history |
| `version` | Show IDE version |

### File System
| Command | Description |
|---------|-------------|
| `copy-file <src> <dst>` | Copy a file |
| `delete-file <path>` | Delete a file |
| `list-files [--filter <pat>]` | List files |
| `open-file <path>` | Open in IDE |
| `open-folder <path>` | Open in Explorer |

### Editor
| Command | Description |
|---------|-------------|
| `close-file` | Close active tab |
| `read-hex <offset> [count]` | Read bytes from active HexEditor |
| `save-file` | Save active file |
| `save-as <path>` | Save to new path |
| `search <hex>` | Search in active HexEditor |
| `write-hex <offset> <bytes>` | Write bytes |

### Project / Solution
`close-project` · `close-solution` · `open-project` · `open-solution` · `reload-solution`

### Panels
`append-panel` · `clear-panel` · `close-panel` · `focus-panel` · `open-panel` · `toggle-panel`

### Plugins
`plugin-list` · `run-plugin <id>`

### Diagnostics
`export-log` · `send-error` · `send-output` · `set-mode` · `show-errors` · `show-logs` · `status` · `terminal-info`

---

## Keyboard

| Key | Action |
|-----|--------|
| `Enter` | Execute |
| `↑` / `↓` | History navigation |
| `Tab` | Auto-complete |
| `Ctrl+C` | Copy selected |
| `Ctrl+L` | Clear (same as `clear`) |
| `Escape` | Clear input line |

---

## HxScript Files

```bash
# Execute a script
open-file C:\Scripts\analysis.hxscript
```

Example `.hxscript`:
```
open-file C:\Data\firmware.bin
search DE AD BE EF
read-hex 0x1000 256
export-log C:\Logs\firmware.txt
```

---

## Plugin API

```csharp
ITerminalService terminal = context.TerminalService;

// Execute a command
terminal.Execute("list-files --filter *.bin");

// Write with severity
terminal.WriteLine("File not found.", TerminalSeverity.Warning);

// Write a table
terminal.WriteTable(
    headers: new[] { "Offset", "Value", "Type" },
    rows:    fields.Select(f => new[] { f.Offset.ToString("X"), f.Value, f.Type }));

// Export session
terminal.ExportSession(@"C:\Logs\session.txt");

// Read history
var lines = terminal.HistoryLines;
```

Declare terminal capability in manifest:
```json
{ "capabilities": ["Terminal"], "permissions": ["WriteOutput"] }
```

---

## Export Formats

| Format | Extension | Colors |
|--------|-----------|--------|
| Plain Text | `.txt` | No |
| HTML | `.html` | CSS span |
| RTF / Word | `.rtf` | Color table |
| ANSI | `.ansi` | Escape codes |
| Markdown | `.md` | Table |
| SpreadsheetML | `.xml` | Excel/LibreOffice |

---

## See Also

- **[Plugin System](Plugin-System)** — `ITerminalService` registration
- **[Plugin Monitoring](Plugin-Monitoring)** — resource diagnostics
- **[Getting Started](Getting-Started)** — terminal quick start
