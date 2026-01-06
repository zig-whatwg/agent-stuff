---
name: swift
description: Modern Swift and SwiftUI development with current best practices. Use when working with any Swift code including creating, editing, refactoring, or reviewing Swift/SwiftUI files. Covers Swift 6 concurrency, modern SwiftUI APIs, swift-testing, and avoiding deprecated patterns.
---

# Modern Swift & SwiftUI Development

Write modern, idiomatic Swift and SwiftUI code following current best practices.

## Swift Concurrency

### Structured Concurrency

Use async/await, not completion handlers:

```swift
// Modern
func fetchUser(id: String) async throws -> User {
    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(User.self, from: data)
}

// Avoid: completion handlers
func fetchUser(id: String, completion: @escaping (Result<User, Error>) -> Void)
```

### Sleep API

Use `Task.sleep(for:)`, not nanoseconds:

```swift
// Modern
try await Task.sleep(for: .seconds(1))

// Avoid
try await Task.sleep(nanoseconds: 1_000_000_000)
```

### Main Actor Isolation

- New app projects have main actor isolation by default - don't add `@MainActor` redundantly
- For non-isolated contexts updating UI, use `@MainActor` annotations or `await MainActor.run {}`
- Avoid `DispatchQueue.main.async` - use proper async/await patterns instead

### Actor Patterns

Use actors for shared mutable state:

```swift
actor DataCache {
    private var cache: [String: Data] = [:]
    
    func get(_ key: String) -> Data? {
        cache[key]
    }
    
    func set(_ key: String, _ data: Data) {
        cache[key] = data
    }
}
```

## SwiftUI Best Practices

### Deprecated API Replacements

Replace deprecated APIs immediately:

- `foregroundColor()` → `foregroundStyle()` (supports gradients)
- `cornerRadius()` → `clipShape(.rect(cornerRadius:))`
- `onChange(of:)` with 1 parameter → 2 parameters `onChange(of:initial:) { oldValue, newValue in }` or none
- `tabItem()` → new `Tab` API with type-safe selection
- `NavigationView` → `NavigationStack`
- `NavigationLink` with inline destinations in lists → `navigationDestination(for:)`
- `UIGraphicsImageRenderer` → `ImageRenderer` for SwiftUI views

### State Management

Use `@Observable` macro, not `ObservableObject`:

```swift
// Modern
@Observable
class ViewModel {
    var count = 0
    var name = ""
}

struct ContentView: View {
    let viewModel = ViewModel()
    
    var body: some View {
        Text("\(viewModel.count)")
    }
}

// Avoid: ObservableObject (unless you need Combine publishers)
class ViewModel: ObservableObject {
    @Published var count = 0
}
```

**Critical**: With `@Observable`, split views into separate structs, not computed properties:

```swift
// Modern - separate views benefit from intelligent invalidation
struct UserRow: View {
    let user: User
    var body: some View {
        HStack {
            Text(user.name)
            Text(user.email)
        }
    }
}

// Avoid - computed properties don't benefit from @Observable invalidation
var userRow: some View {
    HStack {
        Text(user.name)
        Text(user.email)
    }
}
```

### Layout & Sizing

Avoid `GeometryReader` and fixed frames unless necessary. Prefer:

- `visualEffect()` for reading geometry
- `containerRelativeFrame()` for relative sizing
- SwiftUI's natural layout system

```swift
// Prefer natural sizing
VStack {
    Text("Hello")
        .containerRelativeFrame(.horizontal, alignment: .topLeading) { length, _ in
            length * 0.8
        }
}

// Avoid unless truly needed
GeometryReader { geometry in
    Text("Hello")
        .frame(width: geometry.size.width * 0.8)
}

// Use visual effect if possible
ContentView()
    .visualEffect { content, geometryProxy in
        content.offset(x: geometryProxy.frame(in: .global).origin.y)
    }
```

### Buttons & Interactions

Use `Button` instead of `onTapGesture()` for accessibility:

```swift
// Modern - better for VoiceOver, eye tracking
Button("Add Item", systemImage: "plus") {
    addItem()
}

// Or with Label syntax
Button {
    addItem()
} label: {
    Label("Add Item", systemImage: "plus")
}

// Only use onTapGesture when you need tap location or count
.onTapGesture(count: 2) { location in
    handleDoubleTap(at: location)
}
```

Modern inline Button API (iOS 26+):

```swift
Button("Tap me", systemImage: "plus") {
    action()
}

// Avoid older Label-based approach
Button {
    action()
} label: {
    Label("Tap me", systemImage: "plus")
}
```

### Typography

Use Dynamic Type fonts, not fixed sizes:

```swift
// Modern
Text("Hello")
    .font(.title)
    .font(.body)

// iOS 26+: scaled fonts
Text("Large")
    .font(.body.scaled(by: 1.5))

// Avoid fixed sizes
.font(.system(size: 24))
```

Prefer semantic font modifiers:

```swift
// Modern
.bold()
.italic()

// Be sparing with fontWeight() - it doesn't always match bold()
```

### Text Formatting

Use modern type-safe formatters:

```swift
// Modern
Text(abs(myNumber), format: .number.precision(.fractionLength(2)))
Text(date, format: .dateTime.hour().minute())

// Avoid C-style formatting
Text(String(format: "%.2f", abs(myNumber)))
```

### Collections

Remove unnecessary Array conversions:

```swift
// Modern
ForEach(items.enumerated(), id: \.element.id) { index, item in
    Text(item.name)
}

// Avoid
ForEach(Array(items.enumerated()), id: \.element.id) { index, item in
    Text(item.name)
}
```

### File System

Use modern URL properties:

```swift
// Modern
let docsURL = URL.documentsDirectory

// Avoid manual path construction
FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
```

### SwiftData

Avoid `@Attribute(.unique)` with CloudKit - it's incompatible.

## Code Organization

### File Structure

Split types into separate files to reduce build times. Avoid placing multiple types in a single file.

```swift
// Prefer: UserView.swift, ProfileView.swift, SettingsView.swift
// Avoid: Views.swift containing UserView, ProfileView, SettingsView
```

## Testing with swift-testing

Use the modern swift-testing framework, not XCTest:

```swift
import Testing

@Test("User validation works correctly")
func testUserValidation() {
    let user = User(name: "Alice", age: 30)
    #expect(user.isValid)
    #expect(user.name == "Alice")
}

@Test("User age validation", arguments: [
    (15, false),
    (18, true),
    (65, true),
])
func testAgeValidation(age: Int, expected: Bool) {
    let user = User(name: "Test", age: age)
    #expect(user.isAdult == expected)
}

// Avoid: XCTest unless maintaining legacy code
import XCTest
class UserTests: XCTestCase {
    func testUserValidation() {
        XCTAssertTrue(user.isValid)
    }
}
```

Key swift-testing features:
- Use `#expect()` instead of `XCTAssert*()`
- Use `#require()` for operations that must succeed or stop the test
- Use `@Test` attribute, not test class inheritance
- Parameterized tests with `arguments:`
- Async tests work naturally with async/await

## Quick Reference: Common Replacements

| Deprecated | Modern Alternative |
|------------|-------------------|
| `.foregroundColor(.red)` | `.foregroundStyle(.red)` |
| `.cornerRadius(8)` | `.clipShape(.rect(cornerRadius: 8))` |
| `.onChange(of: value) { }` | `.onChange(of: value) { old, new in }` |
| `ObservableObject` + `@Published` | `@Observable` macro |
| `NavigationView` | `NavigationStack` |
| `Task.sleep(nanoseconds:)` | `Task.sleep(for: .seconds(1))` |
| `XCTest` + `XCTAssert*` | `swift-testing` + `#expect` |
| `.onTapGesture { }` | `Button { }` (for most cases) |
| `GeometryReader` (overused) | `containerRelativeFrame()`, `visualEffect()` |
| Fixed font sizes | Dynamic Type fonts |
| `DispatchQueue.main.async` | `await MainActor.run { }` or `@MainActor` |
