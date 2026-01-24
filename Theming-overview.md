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

## 3. Developing Custom Controls: Using Theme States

If you are writing your own custom UI control (`CPControl` subclass), you can utilize the theme engine to retrieve attributes based on your control's current state.

AppKit provides a fluent syntax (`.and`, `.without`) to combine states easily without performing manual bitwise operations.

### Retrieving Themed Values

```objective-j
// Inside your custom control implementation

- (CPImage)currentAddImage
{
    // Retrieve the "add-image" attribute defined in the theme.
    // We want the image for the CURRENT state of the control, 
    // PLUS the 'Highlighted' state.
    var state = CPThemeStateHighlighted.and([self themeState]);
    
    return [self valueForThemeAttribute:@"add-image" inState:state];
}

- (CPColor)backgroundColorForDrawing
{
    // Retrieve a color for the current state, ensuring we 
    // ignore the 'KeyWindow' state even if the window is key
    // (e.g., if we want a static background that doesn't fade when key).
    var state = [self themeState].without(CPThemeStateKeyWindow);
    
    return [self valueForThemeAttribute:@"bezel-color" inState:state];
}
```

This ensures your custom control respects the global theme definitions while allowing you to enforce specific visual logic programmatically.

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
@import <AppKit/CPButton.j>
@import <BlendKit/BKThemeDescriptor.j>

@implementation MyCustomTheme : BKThemeDescriptor

+ (CPString)themeName
{
    return @"MyCustomTheme";
}

// Define specific components below...

@end
```

### Theming a Component (Example: CPButton)

To theme a component, define a class method that returns a template instance. You then register attributes for specific state combinations using `registerThemeValues:forView:`.

```objective-j
+ (CPButton)button
{
    // 1. Create a template instance with default metrics
    var button = [[CPButton alloc] initWithFrame:CGRectMake(0.0, 0.0, 100.0, 24.0)];

    // 2. Define Colors (Using CSS Dictionaries for modern rendering)
    var normalColor = [CPColor colorWithCSSDictionary:@{
        @"background-color": @"#FFFFFF",
        @"border": @"1px solid #CCCCCC",
        @"border-radius": @"4px"
    }];

    var activeColor = [CPColor colorWithCSSDictionary:@{
        @"background-color": @"#EEEEEE",
        @"border": @"1px solid #999999",
        @"border-radius": @"4px"
    }];

    // 3. Define the Map
    var themeValues = [
        // Attribute            Value           State(s)
        
        // Default State
        [@"font",               [CPFont boldSystemFontOfSize:12.0]],
        [@"text-color",         [CPColor blackColor]], 
        [@"bezel-color",        normalColor],
        
        // Highlighted (Pressed)
        [@"bezel-color",        activeColor,    CPThemeStateHighlighted],

        // Disabled
        [@"text-color",         [CPColor grayColor], CPThemeStateDisabled],
        
        // HUD Style (Dark background, white text)
        // Note: HUD state is auto-applied by CPHUDBackgroundWindowMask
        [@"text-color",         [CPColor whiteColor], CPThemeStateHUD],
        [@"bezel-color",        [CPColor colorWithHexString:@"333333"], CPThemeStateHUD],

        // Layout Insets
        [@"content-inset",      CGInsetMake(0.0, 10.0, 0.0, 10.0)]
    ];

    // 4. Register
    [self registerThemeValues:themeValues forView:button];

    return button;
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

> **Note on "Dark Mode":** You usually do not need to create a separate Theme Descriptor for Dark Mode. Instead, use the `CPThemeStateHUD` attributes within your main theme. When you set a window's style mask to `CPHUDBackgroundWindowMask`, all controls inside automatically adopt the HUD appearance (white text, dark backgrounds) defined in your theme.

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