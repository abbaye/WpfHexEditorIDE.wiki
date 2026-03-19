# Contributing to WPF HexEditor

Thank you for your interest in contributing! 🎉

## 🤝 Ways to Contribute

- 🐛 **Report Bugs** - Help us identify and fix issues
- ✨ **Suggest Features** - Share your ideas for improvements
- 📝 **Improve Documentation** - Enhance wikis, READMEs, or code comments
- 🌍 **Add Translations** - Support more languages
- 🧪 **Write Tests** - Increase test coverage
- 💻 **Submit Code** - Fix bugs or implement features

## 🐛 Reporting Bugs

### Before Reporting

1. **Search existing issues** - Check if already reported
2. **Update to latest version** - Bug may be fixed
3. **Reproduce reliably** - Ensure it's consistent

### Bug Report Template

```markdown
**Environment:**
- OS: Windows 10/11
- .NET Version: 4.8 / 8.0
- WPFHexaEditor Version: 2.2.0

**Description:**
Clear description of the bug

**Steps to Reproduce:**
1. Open file...
2. Click...
3. See error...

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Screenshots:**
If applicable

**Code Sample:**
Minimal code to reproduce issue
```

[Create Bug Report](https://github.com/abbaye/WpfHexEditorIDE/issues/new?template=bug_report.md)

## ✨ Feature Requests

### Before Requesting

1. **Search existing requests** - May already exist
2. **Check project scope** - Should fit HexEditor's purpose
3. **Consider alternatives** - Can it be achieved differently?

### Feature Request Template

```markdown
**Feature Description:**
Clear description of proposed feature

**Use Case:**
Why is this needed? What problem does it solve?

**Proposed Implementation:**
How might this work?

**Alternatives Considered:**
Other approaches you've thought about
```

[Request Feature](https://github.com/abbaye/WpfHexEditorIDE/issues/new?template=feature_request.md)

## 💻 Contributing Code

### Getting Started

1. **Fork the repository**
   ```bash
   # On GitHub: Click "Fork" button
   git clone https://github.com/YOUR-USERNAME/WpfHexEditorIDE.git
   cd WpfHexEditorIDE
   ```

2. **Create a branch**
   ```bash
   git checkout -b feature/my-awesome-feature
   # or
   git checkout -b fix/issue-123
   ```

3. **Set up development environment**
   - Visual Studio 2022 (or later)
   - .NET 8.0 SDK
   - .NET Framework 4.8 Developer Pack

### Development Guidelines

#### Code Style

- **Follow existing patterns** - Consistency is key
- **Use meaningful names** - Variables, methods, classes
- **Comment complex logic** - Explain "why", not "what"
- **Keep methods focused** - Single responsibility principle

#### Architecture

- **Service Layer** - New business logic goes in services
- **Stateless Preferred** - Make services stateless when possible
- **No Breaking Changes** - Preserve public API compatibility
- **Test Coverage** - Add unit tests for new services

#### Example Service

```csharp
/// <summary>
/// Service for managing operation X
/// </summary>
public class XService
{
    /// <summary>
    /// Performs operation Y
    /// </summary>
    /// <param name="provider">Byte provider</param>
    /// <param name="parameter">Operation parameter</param>
    /// <returns>Result tuple (value, success)</returns>
    public (int value, bool success) DoOperation(ByteProvider provider, int parameter)
    {
        // Validate inputs
        if (provider == null) return (0, false);
        if (parameter < 0) return (0, false);

        // Perform operation
        // ...

        return (result, true);
    }
}
```

### Testing

1. **Write Unit Tests** for new services
   ```csharp
   [Fact]
   public void XService_DoOperation_ReturnsSuccess()
   {
       // Arrange
       var service = new XService();
       var provider = CreateTestProvider();

       // Act
       var (value, success) = service.DoOperation(provider, 42);

       // Assert
       Assert.True(success);
       Assert.Equal(expected, value);
   }
   ```

2. **Run All Tests**
   ```bash
   cd Sources/WPFHexaEditor.Tests
   dotnet test
   ```

3. **Test Manually** - Try your changes in a sample app

### Commit Guidelines

Use clear, descriptive commit messages:

```bash
# Good commits
git commit -m "Add support for 64-bit byte editing"
git commit -m "Fix search cache invalidation bug"
git commit -m "Improve FindReplaceService performance"

# Bad commits
git commit -m "Update code"
git commit -m "Fix bug"
git commit -m "Changes"
```

**Commit Message Format:**
```
<type>: <subject>

<optional body>

Co-Authored-By: Your Name <your.email@example.com>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `test`: Add/update tests
- `refactor`: Code refactoring
- `perf`: Performance improvement
- `style`: Code style/formatting

### Pull Request Process

1. **Update documentation** - READMEs, Wiki, XML comments
2. **Add tests** - For new features or bug fixes
3. **Ensure tests pass** - All existing tests still work
4. **Update CHANGELOG** - If applicable
5. **Create Pull Request**

#### PR Template

```markdown
**Description:**
What does this PR do?

**Related Issue:**
Fixes #123

**Type of Change:**
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

**Testing:**
How has this been tested?

**Checklist:**
- [ ] Code follows project style
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] All tests pass
- [ ] No breaking changes (or documented)
```

## 📝 Documentation Contributions

### Wiki Pages

Improve or add wiki pages:
1. Clone wiki repo: `git clone https://github.com/abbaye/WpfHexEditorIDE.wiki.git`
2. Edit markdown files
3. Commit and push

### README Files

Update project READMEs:
- Main [README.md](https://github.com/abbaye/WpfHexEditorIDE/blob/master/README.md)
- Component READMEs in each folder
- Sample application READMEs

### Code Comments

- Add XML documentation comments
- Explain complex algorithms
- Document public APIs

## 🌍 Translation Contributions

Add support for new languages:

1. **Resource Files** location: `Sources/WPFHexaEditor/Properties/`

2. **Copy existing resource**:
   ```
   Resources.resx → Resources.{LOCALE}.resx
   ```

3. **Translate strings** in new .resx file

4. **Test** - Change system locale and verify

**Supported locales:**
- `fr-CA` - French Canadian
- `pl-PL` - Polish
- `pt-BR` - Brazilian Portuguese
- `ru-RU` - Russian
- `zh-CN` - Simplified Chinese

**Add new:** `es-ES`, `de-DE`, `ja-JP`, `ko-KR`, etc.

## 🧪 Test Contributions

### Adding Unit Tests

Location: `Sources/WPFHexaEditor.Tests/Services/`

```csharp
public class MyServiceTests : IDisposable
{
    private readonly ByteProvider _provider;
    private readonly string _testFile;

    public MyServiceTests()
    {
        // Setup
        _testFile = Path.GetTempFileName();
        File.WriteAllBytes(_testFile, new byte[1000]);
        _provider = new ByteProvider(_testFile);
    }

    [Fact]
    public void MyService_Operation_ExpectedBehavior()
    {
        // Arrange
        var service = new MyService();

        // Act
        var result = service.Operation(_provider, parameter);

        // Assert
        Assert.True(result.success);
    }

    public void Dispose()
    {
        _provider?.Dispose();
        if (File.Exists(_testFile))
            File.Delete(_testFile);
    }
}
```

### Test Coverage Goals

- All public service methods
- Edge cases and boundary conditions
- Error handling
- Performance critical paths

## 🎯 Good First Issues

Look for issues labeled:
- `good first issue` - Beginner-friendly
- `help wanted` - Community contributions welcome
- `documentation` - Docs improvements

## 📞 Communication

- **GitHub Issues** - Bug reports, feature requests
- **GitHub Discussions** - Questions, ideas, help
- **Pull Requests** - Code contributions

## 📜 License

By contributing, you agree that your contributions will be licensed under the GNU Affero General Public License v3.0 License.

## 🙏 Recognition

Contributors are recognized in:
- GitHub contributors list
- File headers (for significant contributions)
- README.md contributors section

---

**Thank you for making WPF HexEditor better!** 🎉

Questions? Ask in [Discussions](https://github.com/abbaye/WpfHexEditorIDE/discussions)
