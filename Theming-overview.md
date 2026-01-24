# Cappuccino Theming Guide

Cappuccino features a powerful, programmatic theming engine that allows developers to completely customize the look and feel of user interface components. Unlike CSS, which separates style from logic, Cappuccino theming is integrated directly into the Objective-J runtime via the **BlendKit** framework.

This integration allows for complex, state-aware visual definitions that are compiled ("baked") into binary assets for maximum performance and pixel-perfect metric calculations.

## 1. What Can Be Themed?

Virtually every visual element in the Cappuccino AppKit framework supports theming. You can customize:

*   **Controls:** `CPButton`, `CPCheckBox`, `CPRadio`, `CPSlider`, `CPStepper`, `CPColorWell`, `CPSegmentedControl`.
*   **Inputs:** `CPTextField`, `CPSearchField`, `CPTokenField`, `CPComboBox`, `CPPopUpButton`.
*   **Containers:** `CPWindow` (Standard, Modal, HUD), `CPAlert`, `CPBox`, `CPTabView`, `CPSplitView`, `CPScrollView`.
*   **Data Views:** `CPTableView` (Headers, Rows, Grids, Drag & Drop), `CPOutlineView`, `CPBrowser`.
*   **Indicators:** `CPProgressIndicator` (Bar, Spinner), `CPLevelIndicator`.
*   **Menus:** `CPMenu`, `CPMenuItem` (Checkmarks, Backgrounds).

---

## 2. Core Concepts

### Theme States
Components in Cappuccino are state-aware. A generic "style" is rarely applied; instead, you define how a control looks in specific situations. States can be combined to create highly specific rules (e.g., "A button that is Selected, Disabled, and inside a HUD window").

*   **Core States:** `CPThemeStateNormal`, `CPThemeStateHighlighted` (Pressed), `CPThemeStateDisabled`, `CPThemeStateSelected` (Toggled on).
*   **Contextual States:**
    *   `CPThemeStateKeyWindow`: The window containing the control is currently focused.
    *   `CPThemeStateFirstResponder`: The specific control has keyboard focus.
*   **Style Variants:**
    *   `CPThemeStateHUD`: A special state automatically applied to controls residing in a window with the `CPHUDBackgroundWindowMask` style. This is typically used for "Dark Mode" or transparent panel styles.
    *   `CPThemeStateControlSizeSmall` / `CPThemeStateControlSizeMini`: For sizing variations.

### Theme Attributes
Attributes are key-value pairs assigned to states.
*   `@"bezel-color"`: The background/border of the control.
*   `@"text-color"`: The color of the label.
*   `@"font"`: The typeface used.
*   `@"content-inset"`: Padding inside the control.
*   `@"image"`: Icons for buttons or menu items.

---

## 3. Developing Custom Controls

When writing a custom `CPControl` subclass, you should integrate it with the theming engine. This allows your control to adapt to different environments (like HUD windows) without hard-coding colors.

### Step 1: Define Theme Identity
You must tell the theme engine what "class" name your control maps to in the theme files, and what attributes it supports.

```objective-j
@implementation CPLevelIndicator : CPControl

// 1. Define the string key used in the Theme Descriptor
+ (CPString)defaultThemeClass
{
    return "level-indicator";
}

// 2. Define the attributes this control allows, and their default values.
// Using [CPNull null] forces the developer to define them in the theme,
// otherwise the control might not render.
+ (CPDictionary)themeAttributes
{
    return @{
        @"bezel-color":    [CPNull null],
        @"color-empty":    [CPNull null], // Background of empty segments
        @"color-normal":   [CPNull null], // Standard fill color
        @"color-warning":  [CPNull null],
        @"color-critical": [CPNull null],
        @"spacing":        1.0
    };
}
@end
```

### Step 2: Retrieving Attributes in Layout
Efficient controls should query theme attributes during `layoutSubviews`. This ensures that if the state changes (e.g., the window becomes Key, or the user clicks), the colors update immediately.

**Crucial Pattern: Propagating HUD State**
If your control is placed inside a HUD window, it should likely inherit that look. You often need to manually check the window mask and append the `CPThemeStateHUD` state.

```objective-j
- (void)layoutSubviews
{
    // 1. Capture the base state (Normal, Highlighted, Disabled, etc.)
    var themeState = [self themeState];

    // 2. Check if we are inside a HUD window. 
    // If so, force the HUD bit on. This allows the theme to return 
    // white text/dark backgrounds instead of standard system colors.
    if ([[self window] styleMask] & CPHUDBackgroundWindowMask)
        themeState = themeState.and(CPThemeStateHUD);

    // 3. Retrieve a specific attribute for the calculated state
    var bezelColor = [self valueForThemeAttribute:@"bezel-color" inState:themeState];

    // 4. Apply logic using theme values
    // Example: Logic to switch between Green/Yellow/Red based on value
    var filledColor = [self valueForThemeAttribute:@"color-normal" inState:themeState],
        value = [self doubleValue];

    if (value >= [self criticalValue])
        filledColor = [self valueForThemeAttribute:@"color-critical" inState:themeState];
    else if (value >= [self warningValue])
        filledColor = [self valueForThemeAttribute:@"color-warning" inState:themeState];

    // 5. Draw/Update Views
    // It is best practice to apply these colors to subviews (like ephemeral subviews)
    // rather than drawing directly in drawRect for performance.
    [[self layoutEphemeralSubviewNamed:@"track" ... ] setBackgroundColor:bezelColor];
    [[self layoutEphemeralSubviewNamed:@"fill" ... ] setBackgroundColor:filledColor];
}
```

---

## 4. The Build Process: "Baking" the Theme

A common misconception is that Cappuccino loads raw `.j` theme files at runtime. **It does not.**

Because Cappuccino is an Objective-J translation of Cocoa, it relies on **Archiving** (serialization). Just as macOS apps use compiled assets, Cappuccino needs to compile your imperative `BKThemeDescriptor` code into a declarative, binary-compatible `.keyedtheme` file.

### Why Bake?
1.  **Performance:** Loading a pre-calculated binary archive is significantly faster than parsing and executing JavaScript/Objective-J at app startup.
2.  **Metrics & Versioning:** The build tool instantiates actual UI objects during the build to calculate frame sizes, hit-test areas, and insets. This ensures your theme matches the exact internal metrics of the AppKit version you are linking against.

### The `BlendTask`
The "baking" is handled by `BlendTask` in your build system.
1.  **Import:** It loads your descriptor class.
2.  **Instantiation:** It runs your code to create UI objects in memory.
3.  **Extraction:** It records the properties for every state.
4.  **Archiving:** It saves the result as `MyTheme.keyedtheme`.

---

## 5. Configuration

To make your theme usable, you must configure the build system and the application entry point.

### 1. Configure the `Jakefile`
You must tell the build tool where your theme source files are located so `BlendTask` can bake them.

```javascript
var blend = require("BlendKit/Build/blendtask").blend;

blend("MyApplication", function(task) {
    task.setSources(["AppController.j", "main.j"]);
    task.setResources(["Resources"]);
    
    // 👇 Register your theme source file here for baking
    task.setThemeDescriptors(["Resources/Themes/MyCustomTheme.j"]);
});
```

Running `jake build` will now generate `MyCustomTheme.keyedtheme` in the build output.

### 2. Configure `Info.plist`
The `Info.plist` file in your project root defines the default theme loaded at startup. This value must match the string returned by `+ (CPString)themeName` in your theme class.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- 👇 This triggers the loading of MyCustomTheme.keyedtheme -->
    <key>CPDefaultTheme</key>
    <string>MyCustomTheme</string>
    
    <key>CPApplicationDelegateClass</key>
    <string>AppController</string>
    <key>CPPrincipalClass</key>
    <string>CPApplication</string>
</dict>
</plist>
```

---

## 6. Creating a Theme (Advanced)

To create a theme, you do not write static configuration files. Instead, you write executable code by subclassing `BKThemeDescriptor`.

### Basic Structure
Create a new file (e.g., `Resources/Themes/MyCustomTheme.j`):

```objective-j
@import <AppKit/CPControl.j>
@import <BlendKit/BKThemeDescriptor.j>
// Import your custom control if you are theming it
@import "CPLevelIndicator.j" 

@implementation MyCustomTheme : BKThemeDescriptor

+ (CPString)themeName
{
    return @"MyCustomTheme";
}

// Define specific components below...

@end
```

### Theming a Component

To theme a component, define a class method that returns a template instance. You then register attributes for specific state combinations using `registerThemeValues:forView:`.

#### Example: Theming the `CPLevelIndicator` defined above

```objective-j
+ (CPLevelIndicator)levelIndicator
{
    // 1. Create a template instance
    var levelIndicator = [[CPLevelIndicator alloc] initWithFrame:CGRectMake(0.0, 0.0, 100.0, 18.0)];

    // 2. Define Colors
    var green   = [CPColor colorWithCSSString:@"#2ecc71"];
    var yellow  = [CPColor colorWithCSSString:@"#f1c40f"];
    var red     = [CPColor colorWithCSSString:@"#e74c3c"];
    var gray    = [CPColor colorWithCSSString:@"#ecf0f1"];
    
    // HUD Colors (Monochrome style)
    var hudFill = [CPColor whiteColor];
    var hudEmpty= [CPColor colorWithWhite:1.0 alpha:0.2];

    // 3. Define the Map
    var themeValues = [
        // Attribute            Value           State(s)
        
        // STANDARD STATE
        [@"bezel-color",        [CPColor clearColor]],
        [@"color-empty",        gray], 
        [@"color-normal",       green],
        [@"color-warning",      yellow],
        [@"color-critical",     red],
        [@"spacing",            1.0],

        // HUD STATE (Dark Mode / Transparent Window)
        // Since our control adds CPThemeStateHUD in layoutSubviews, these will apply
        // automatically when the control is in a HUD window.
        [@"color-empty",        hudEmpty,       CPThemeStateHUD],
        [@"color-normal",       hudFill,        CPThemeStateHUD],
        [@"color-warning",      hudFill,        CPThemeStateHUD],
        [@"color-critical",     hudFill,        CPThemeStateHUD]
    ];

    // 4. Register
    [self registerThemeValues:themeValues forView:levelIndicator];

    return levelIndicator;
}
```

### Advanced Technique: SVG Icon Masking
Modern themes (like Aristo3) avoid creating separate image files for every color state. Instead, use SVG CSS masking. This allows you to tint the icon dynamically using the `background-color` property.

```objective-j
// Define the shape
var svgGearIcon = "url('data:image/svg+xml;base64,PHN2Zy...')";

// Create the dynamic image
var gearImage = [CPImage imageWithCSSDictionary:@{
    "-webkit-mask-image": svgGearIcon,
    "mask-image": svgGearIcon,
    "background-color": [CPColor blackColor], // Default Color
    "-webkit-mask-size": "contain"
} size:CGSizeMake(16,16)];

var gearImageHUD = [CPImage imageWithCSSDictionary:@{
    "-webkit-mask-image": svgGearIcon,
    "mask-image": svgGearIcon,
    "background-color": [CPColor whiteColor], // Tint White for HUD
    "-webkit-mask-size": "contain"
} size:CGSizeMake(16,16)];

// Register
var values = [
    [@"image", gearImage],
    // Automatically swap to white icon when in HUD mode
    [@"image", gearImageHUD, CPThemeStateHUD]
];
```

---

## 7. Runtime Usage

### Switching Themes
Once themes are baked and available in the app bundle, you can switch them dynamically in code.

> **Note on "Dark Mode":** You usually do not need to create a separate Theme Descriptor for Dark Mode. Instead, use the `CPThemeStateHUD` attributes within your main theme as shown in the `CPLevelIndicator` example above. When you set a window's style mask to `CPHUDBackgroundWindowMask`, all controls inside automatically adopt the HUD appearance (white text, dark backgrounds) defined in your theme.

If you need to switch entirely different visual styles (e.g., "Business" vs "Playful"):

```objective-j
- (void)switchToPlayfulTheme:(id)sender
{
    // Load the theme (requires PlayfulTheme.keyedtheme to be in Info.plist or resources)
    var newTheme = [CPTheme themeNamed:@"PlayfulTheme"];
    
    // Apply globally
    [CPTheme setDefaultTheme:newTheme];
    
    // Force redraw of the main window to apply changes immediately
    [[[CPApplication sharedApplication] mainWindow] setNeedsDisplay:YES];
}
```

### CSS-Based "Dynamic" Attributes
If you need to change simple colors without recompiling the `.keyedtheme` (e.g., a user color picker), you can flag a view as `css-based` in the descriptor.

```objective-j
+ (CPView)themedView
{
    var view = [[CPView alloc] initWithFrame:CGRectMakeZero()];
    // Allows runtime injection of CSS attributes via [CPTheme updateDefaultThemeDynamicAttributesSetWithSet:...]
    [self registerThemeValues:[[@"css-based", YES]] forView:view];
    return view;
}
```