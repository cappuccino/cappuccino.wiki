Here is a structured Markdown draft for the "Theming Overview" Wiki page, based on the source code provided and standard Cappuccino conventions.

***

# Theming Overview

Cappuccino features a powerful, programmatic theming engine that allows developers to completely customize the look and feel of user interface components. Unlike CSS, which separates style from logic, Cappuccino theming is integrated directly into the Objective-J runtime, allowing for complex, state-aware visual definitions.

## Core Concepts

To create a theme in Cappuccino, you generally do not interact with `CPTheme` directly. Instead, you utilize the **BlendKit** framework and subclass `BKThemeDescriptor`.

### 1. The Theme Descriptor (`BKThemeDescriptor`)
A Theme Descriptor is a class that defines how specific UI components (like `CPButton`, `CPWindow`, or `CPSlider`) should look. It acts as a factory that registers visual attributes (colors, fonts, images, insets) to specific view states.

### 2. Theme States
Components in Cappuccino are state-aware. A button is not just "a button"; it can be:
*   `CPThemeStateNormal` (The default state)
*   `CPThemeStateHighlighted` (Pressed)
*   `CPThemeStateDisabled` (Inactive)
*   `CPThemeStateSelected` (Toggled on)

You can also combine states. For example, a button might be both **Selected** and **Disabled** simultaneously.

### 3. Theme Attributes
Attributes are key-value pairs assigned to states. Common attributes include:
*   `@"bezel-color"`: The background image or color of the control.
*   `@"text-color"`: The color of the label.
*   `@"font"`: The typeface used.
*   `@"content-inset"`: Padding inside the control.

## Creating a Theme

To create a new theme, create a new class that inherits from `BKThemeDescriptor`.

### Basic Structure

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

### Theming a Component (e.g., CPButton)

To theme a component, you define a class method that returns a standard instance of that component (e.g., `+ (CPButton)button`). Inside this method, you use `registerThemeValues:forView:` to apply your styles.

The `registerThemeValues` method takes an array of arrays. Each inner array follows this format:
`[Attribute Name, Value, State(s)]`

If the "State" argument is omitted, it applies to `CPThemeStateNormal`.

#### Example: Theming a Button

```objective-j
+ (CPButton)button
{
    // 1. Create a template instance
    var button = [[CPButton alloc] initWithFrame:CGRectMake(0.0, 0.0, 100.0, 24.0)];

    // 2. Define colors or images
    // PatternColor helps create 3-part or 9-part scalable images
    var bezelColor = PatternColor(
            "button-bezel{state}.png", // Expects button-bezel.png, button-bezel-highlighted.png, etc.
            {
                states: ["", "highlighted", "disabled"],
                width: 10.0, 
                height: 24.0,
                orientation: CPColorPatternIsHorizontal // 3-part horizontal slice
            });

    // 3. Define the Theme Values
    var themeValues = [
        // Set Font for the Bordered state
        [@"font", [CPFont boldSystemFontOfSize:12.0], CPThemeStateBordered],
        
        // Text Colors
        [@"text-color", [CPColor blackColor]], // Normal state
        [@"text-color", [CPColor grayColor], CPThemeStateDisabled],
        [@"text-shadow-offset", CGSizeMake(0.0, 1.0), CPThemeStateBordered],

        // Bezel Images (Backgrounds)
        [@"bezel-color", bezelColor["@"]["@"], CPThemeStateBordered],
        [@"bezel-color", bezelColor["@"]["highlighted"], [CPThemeStateBordered, CPThemeStateHighlighted]],
        
        // Layout Adjustments
        [@"content-inset", CGInsetMake(0.0, 10.0, 0.0, 10.0), CPThemeStateBordered]
    ];

    // 4. Register the values
    [self registerThemeValues:themeValues forView:button];

    return button;
}
```

### Inheritance

You can inherit theme attributes from existing themes or objects to avoid rewriting standard behaviors.

```objective-j
+ (CPTextField)textField
{
    var textField = [[CPTextField alloc] initWithFrame:CGRectMakeZero()];
    
    // Inherit from the standard Aristo text field, then override specific values
    [self registerThemeValues:myCustomValues 
                      forView:textField 
                      inherit:[AristoThemeDescriptor themedTextFieldValues]];
                      
    return textField;
}
```

## CSS-Based Theming (Advanced)

Cappuccino also supports a hybrid CSS-based approach. If a theme is flagged as `css-based`, the runtime allows for dynamic attribute sets.

To enable this, set the `css-based` attribute on the root view:
```objective-j
+ (CPView)themedView
{
    var view = [[CPView alloc] initWithFrame:CGRectMake(0, 0, 100, 100)];
    [self registerThemeValues:[[@"css-based", YES]] forView:view];
    return view;
}
```
This allows the use of `[CPTheme updateDefaultThemeDynamicAttributesSetWithSet:...]` to swap colors or assets at runtime without reloading the descriptor.

## Applying the Theme

Once your Theme Descriptor is written, you apply it in your application delegate (usually inside `applicationDidFinishLaunching:`):

```objective-j
@import "MyCustomTheme.j"

- (void)applicationDidFinishLaunching:(CPNotification)aNotification
{
    // Load the theme
    var myTheme = [CPTheme themeNamed:@"MyCustomTheme"];
    
    // Set it as the default for the application
    [CPTheme setDefaultTheme:myTheme];
}
```