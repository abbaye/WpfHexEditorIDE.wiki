# Architecture Overview

WPF HexEditor uses a modern **service-based architecture** that separates business logic from UI concerns.

> **📖 See Also:** [ARCHITECTURE_V2.md](../ARCHITECTURE_V2.md) - Detailed V2 architecture documentation with ByteProvider internals, LIFO insertion semantics, position mapping, and save operations

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     HexEditor Control (UI)                  │
│                    (6000+ lines refactored)                 │
└───────────────────┬─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
┌───────▼────────┐    ┌────────▼─────────┐
│  ByteProvider  │    │   10 Services    │
│  (Data Layer)  │    │ (Business Logic) │
└────────────────┘    └──────────────────┘
```

## 🎯 Service Layer (10 Services)

The HexEditor delegates all business logic to specialized services:

### Core Services (6)

| Service | Responsibility | State |
|---------|---------------|-------|
| **ClipboardService** | Copy/paste/cut operations | Stateless |
| **FindReplaceService** | Search with caching | Stateless |
| **UndoRedoService** | History management | Stateless |
| **SelectionService** | Selection validation | Stateless |
| **HighlightService** | Visual byte marking | **Stateful** |
| **ByteModificationService** | Insert/delete/modify | Stateless |

### Additional Services (4)

| Service | Responsibility | State |
|---------|---------------|-------|
| **BookmarkService** | Bookmark management | **Stateful** |
| **TblService** | Character table handling | **Stateful** |
| **PositionService** | Position calculations | Stateless |
| **CustomBackgroundService** | Background colors | **Stateful** |

## 📊 Architecture Diagram

```
HexEditor.xaml.cs (Main Control)
│
├─── ByteProvider (Data Access)
│    ├── File/Stream I/O
│    ├── Modification tracking
│    └── Change history
│
└─── Services (Business Logic)
     │
     ├── ClipboardService
     │   └── Methods: CopyToClipboard, CopyToStream, FillWithByte
     │
     ├── FindReplaceService
     │   ├── Methods: FindFirst, FindNext, FindAll, ReplaceAll
     │   └── Feature: Intelligent caching
     │
     ├── UndoRedoService
     │   └── Methods: Undo, Redo, ClearAll, GetStacks
     │
     ├── SelectionService
     │   └── Methods: ValidateSelection, GetBytes, SelectAll
     │
     ├── HighlightService (Stateful)
     │   ├── Methods: AddHighLight, RemoveHighLight, IsHighlighted
     │   └── State: Dictionary of highlighted positions
     │
     ├── ByteModificationService
     │   └── Methods: ModifyByte, InsertByte, DeleteBytes
     │
     ├── BookmarkService (Stateful)
     │   ├── Methods: Add, Remove, Navigate, Clear
     │   └── State: List of bookmarks
     │
     ├── TblService (Stateful)
     │   ├── Methods: LoadTbl, ConvertToString, FindMatch
     │   └── State: Loaded character table
     │
     ├── PositionService
     │   └── Methods: CalculateLine, ValidatePosition, Clamp
     │
     └── CustomBackgroundService (Stateful)
         ├── Methods: AddBlock, RemoveBlock, GetBlocks
         └── State: List of color blocks
```

## 🔄 Data Flow

### 1. User Interaction Flow

```
User Action (UI)
    ↓
HexEditor Event Handler
    ↓
Service Method Call
    ↓
ByteProvider Operation
    ↓
Data Modified
    ↓
UI Update
```

### 2. Search Operation Flow

```
User: FindAll(pattern)
    ↓
HexEditor calls FindReplaceService
    ↓
Service checks cache
    ├─ Hit: Return cached results
    └─ Miss: Search ByteProvider
        ↓
    Store in cache
        ↓
    Return results
        ↓
HighlightService marks positions
        ↓
UI refreshes with highlights
```

### 3. Modification Flow

```
User: Modify byte at position 100
    ↓
ByteModificationService.ModifyByte()
    ↓
UndoRedoService.AddToStack()
    ↓
ByteProvider.AddByteModified()
    ↓
FindReplaceService.ClearCache()
    ↓
UI refresh
```

## 🎯 Design Patterns Used

### 1. Service Layer Pattern
- **Purpose:** Separate business logic from UI
- **Implementation:** 10 specialized service classes
- **Benefit:** Testable, reusable, maintainable

### 2. Command Pattern
- **Purpose:** Undo/redo support
- **Implementation:** UndoRedoService with stacks
- **Benefit:** Full history management

### 3. Caching Pattern
- **Purpose:** Optimize repeated searches
- **Implementation:** FindReplaceService cache
- **Benefit:** 10-100x faster repeated queries

### 4. Strategy Pattern
- **Purpose:** Multiple copy/paste modes
- **Implementation:** CopyPasteMode enumeration
- **Benefit:** Flexible data formats

### 5. Observer Pattern
- **Purpose:** Event-driven updates
- **Implementation:** .NET events (ByteModified, etc.)
- **Benefit:** Decoupled components

## 💡 Stateless vs Stateful Services

### Stateless Services (6)
**Characteristics:**
- No internal state
- Pure functions
- Thread-safe for reads
- Easy to test

**Examples:**
```csharp
// Stateless - no state to maintain
var service = new SelectionService();
var bytes = service.GetBytes(provider, start, stop);
```

### Stateful Services (4)
**Characteristics:**
- Maintain internal state
- Instance-specific data
- Must be disposed properly
- Require careful testing

**Examples:**
```csharp
// Stateful - maintains highlight dictionary
var highlightService = new HighlightService();
highlightService.AddHighLight(100, 10);
bool isHighlighted = highlightService.IsHighlighted(105); // true
```

## 🔧 Integration Points

### HexEditor → Services
```csharp
public partial class HexEditor
{
    private readonly UndoRedoService _undoRedoService = new();
    private readonly FindReplaceService _findReplaceService = new();
    // ... other services

    public void Undo() => _undoRedoService.Undo(_provider);

    public long FindFirst(byte[] pattern) =>
        _findReplaceService.FindFirst(_provider, pattern, 0);
}
```

### Services → ByteProvider
```csharp
public class SelectionService
{
    public byte[] GetBytes(ByteProvider provider, long start, long stop)
    {
        var length = stop - start + 1;
        var bytes = new byte[length];

        for (long i = 0; i < length; i++)
        {
            var (byteValue, success) = provider.GetByte(start + i);
            if (success) bytes[i] = byteValue.Value;
        }

        return bytes;
    }
}
```

## 📈 Performance Benefits (v2.2+)

| Operation | Before (v2.0) | After (v2.2+) | Improvement |
|-----------|---------------|---------------|-------------|
| Code Complexity | 6115 lines (god class) | 6000 + services | Maintainable |
| Unit Testing | Difficult (UI coupled) | 80+ tests | Testable |
| Search Cache | No caching | **LRU Cache** (O(1)) | **10-100x faster** |
| Large File Search (> 100MB) | Single-thread | **Parallel (all cores)** | **2-4x faster** |
| Memory Allocation | High GC pressure | Span<byte> + ArrayPool | **90% reduction** |
| UI Responsiveness | Freezes on long ops | Async/Await | **100% responsive** |
| Single-Byte Search | Scalar | **SIMD (AVX2/SSE2)** | **4-8x faster** |
| Runtime Performance | Standard JIT | **PGO (.NET 8.0+)** | **10-30% boost** |
| Startup Time | Standard | **ReadyToRun (AOT)** | **30-50% faster** |
| Code Reuse | Monolithic | Service APIs | Reusable |

### 🚀 Combined Performance Results

When all optimizations are applied:
- **10-100x faster** operations (depending on use case)
- **95% less memory** allocation
- **100% UI responsiveness** during long operations
- **Scalable** to GB-sized files with multi-core utilization

See [PERFORMANCE_GUIDE.md](../PERFORMANCE_GUIDE.md) for comprehensive documentation.

## 🧪 Testability

Services enable comprehensive unit testing:

```csharp
[Fact]
public void SelectionService_ValidatesSelectionOrder()
{
    var service = new SelectionService();

    // Act: Pass inverted selection
    var (start, stop) = service.ValidateSelection(100, 50, 1000);

    // Assert: Order is corrected
    Assert.Equal(50, start);
    Assert.Equal(100, stop);
}
```

**See:** [Testing](Testing) page for complete guide

## 🔗 Related Documentation

- **[Services](Services)** - Detailed API reference for all 10 services
- **[Core Components](Core-Components)** - ByteProvider and infrastructure
- **[Testing](Testing)** - Unit testing guide
- **[API Reference](API-Reference)** - HexEditor public API

## 📊 Statistics

- **10 Services** total
- **~150+ public methods** across services
- **~2500+ lines** of business logic extracted
- **0 breaking changes** in public API
- **80+ unit tests** for services
- **6 stateless, 4 stateful** services

---

**Next:** Learn about individual [Services](Services) in detail
