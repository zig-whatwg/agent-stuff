# AGENTS.md

## VML Document Structure

A valid VML document follows this basic structure:

```html
<!doctype vml+swiftui>
<vml>
  <head></head>
  <body>
    <!-- Your views go here -->
  </body>
</vml>
```

### Required Elements
- **`<!doctype vml+swiftui>`** - Document type declaration (must be first line)
- **`<vml>`** - Root element that wraps the entire document
- **`<head>`** - Metadata section (can be empty)
- **`<body>`** - Contains the view hierarchy

### Example
```html
<!doctype vml+swiftui>
<vml>
  <head></head>
  <body>
    <vstack spacing="16" modifiers="padding()">
      <text modifiers="font(.largeTitle)">Welcome</text>
      <text>This is a VML document.</text>
    </vstack>
  </body>
</vml>
```

## VML SwiftUI Markup

### View Names
- Use **lowercase** view names in templates: `<vstack>`, `<text>`, `<button>`, etc.

### Attributes vs Modifiers

There are two ways to configure views: **attributes** and **modifiers**. They serve different purposes:

#### Attributes
- Set directly on the element as HTML-style attributes
- Used for **view initializer parameters** (values passed when creating the view)
- Examples: `spacing`, `alignment`, `url`, `systemName`, `value`, `selection`

```html
<!-- Attributes configure the view's initializer -->
<vstack spacing="0" alignment=".leading">
    <slider value={50} lowerBound="0" upperBound="100" />
    <image systemName="star.fill" />
    <asyncimage url="https://example.com/image.jpg" />
</vstack>
```

#### Modifiers
- Applied via the `modifiers` attribute with chained SwiftUI modifier syntax
- Used for **view modifiers** that transform or style the view after creation
- Examples: `frame()`, `padding()`, `foregroundStyle()`, `font()`, `opacity()`

```html
<!-- Modifiers transform/style the view -->
<text modifiers='font(.largeTitle).bold().foregroundStyle(.secondary).padding()'>
    Hello World
</text>

<rectangle modifiers="frame(width: 100, height: 100).foregroundStyle(.blue).cornerRadius(8)" />
```

#### Key Distinction
- **Attributes** = SwiftUI view initializer parameters (how the view is created)
- **Modifiers** = SwiftUI view modifiers (how the view is styled/transformed)

```html
<!-- spacing is an ATTRIBUTE (VStack initializer parameter) -->
<!-- padding() is a MODIFIER (applied after view creation) -->
<vstack spacing="8" modifiers="padding().background(.gray)">
    <text>Item 1</text>
    <text>Item 2</text>
</vstack>
```

#### Incorrect Usage
```html
<!-- WRONG: Don't use modifiers as attributes -->
<text font="largeTitle" fontWeight="bold" foregroundStyle="secondary">
    Hello World
</text>

<!-- WRONG: Don't put initializer params in modifiers -->
<vstack modifiers="spacing(8)">
    ...
</vstack>
```

### Templates
- Use `template` attribute to specify named content slots: `<text template="label">Label</text>`
- **View builder modifiers** (like `mask`, `background`, `overlay`, etc.) that accept a closure/block require child elements with a matching `template` attribute
- The modifier takes a template name as its argument, and the child element uses that same name in its `template` attribute

```html
<!-- CORRECT: Use template children for view builder modifiers -->
<color name="#FF6B6B" modifiers="frame(width: 80, height: 80).mask(myMask)">
    <circle template="myMask" />
</color>

<text modifiers="background(content: myBg)">
    Hello
    <color name=".blue" template="myBg" modifiers="opacity(0.3)" />
</text>

<!-- WRONG: Don't use SwiftUI closure syntax in modifiers string -->
<color name="#FF6B6B" modifiers="frame(width: 80, height: 80).mask { Circle() }" />

<!-- WRONG: Don't use empty parentheses or mismatched template names -->
<color name="#FF6B6B" modifiers="mask()">
    <circle template="modifier.mask" />
</color>
```

### Bindings
- Use `$identifier` syntax in modifiers for values that can change (two-way binding)
- The binding reads from an attribute with the same name (without the `$`)
- When the value changes, a `{attributeName}Changed` event is dispatched

```html
<!-- $showAlert creates a binding to the showAlert attribute -->
<button modifiers="alert(isPresented: $showAlert)">
    Show Alert
</button>
```

#### Event Handling
```javascript
// Listen for changes to the bound value
element.addEventListener("showAlertChanged", (event) => {
    console.log("New value:", event.detail.value);
});
```

#### Common Use Cases
- `alert(isPresented: $showAlert)` - Alert presentation state
- `sheet(isPresented: $showSheet)` - Sheet presentation state
- `fullScreenCover(isPresented: $showCover)` - Full screen cover state
- `popover(isPresented: $showPopover)` - Popover presentation state

#### Alert Example with Templates
Alerts use templates for both `actions` and `message` parameters:

```html
<!-- CORRECT: Use template children for alert actions and message -->
<button showAlert="false" modifiers="alert('Delete?', isPresented: $showAlert, actions: alertActions, message: alertMessage)">
    <text>Show Alert</text>
    <group template="alertActions">
        <button role=".destructive">
            <text>Delete</text>
        </button>
        <button role=".cancel">
            <text>Cancel</text>
        </button>
    </group>
    <text template="alertMessage">This action cannot be undone.</text>
</button>

<!-- WRONG: Don't use SwiftUI closure syntax inline -->
<button modifiers="alert('Delete?', isPresented: $showAlert, actions: { Button('Delete') { } })">
    ...
</button>
```

### LazyVGrid

Use `<lazyvgrid>` to create grid layouts. The `columns` attribute defines the grid structure and must be a **JSON-stringified array** of grid item objects.

#### Grid Item Types
- **`fixed`** - Fixed width column: `{ size: { fixed: 100 } }`
- **`flexible`** - Fills available space: `{ size: { flexible: {} } }` or `{ size: { flexible: { minimum: 50, maximum: 200 } } }`
- **`adaptive`** - Creates as many columns as fit: `{ size: { adaptive: { minimum: 100 } } }`

#### Example: Two-column flexible grid
```jsx
<lazyvgrid 
  columns={JSON.stringify([
    { size: { flexible: {} } }, 
    { size: { flexible: {} } }
  ])} 
  spacing="16"
>
  <text>Item 1</text>
  <text>Item 2</text>
  <text>Item 3</text>
  <text>Item 4</text>
</lazyvgrid>
```

#### Example: Mixed column types
```jsx
<lazyvgrid 
  columns={JSON.stringify([
    { size: { fixed: 100 } },
    { size: { flexible: {} } },
    { size: { adaptive: { minimum: 50 } } }
  ])}
>
  ...
</lazyvgrid>
```

#### Attributes
- **`columns`** - JSON-stringified array of grid items (required)
- **`spacing`** - Spacing between rows
- **`alignment`** - Horizontal alignment: `"leading"`, `"center"`, `"trailing"`

### AsyncImage
- Use child elements with `template="phase.success"` or `template="phase.failure"` to customize rendering
- For the success phase, use `<asyncimage image template="phase.success">` (note: `asyncimage` element with `image` boolean attribute)
- For the error phase, use `<asyncimage error template="phase.failure">` (note: `asyncimage` element with `error` boolean attribute)
- Apply image modifiers (like `resizable()`, `aspectRatio()`) to the success phase element

```html
<asyncimage url="https://example.com/image.jpg">
    <asyncimage image template="phase.success" modifiers="resizable().aspectRatio(contentMode: .fit).frame(width: 100, height: 100)" />
    <asyncimage error template="phase.failure" />
</asyncimage>
```