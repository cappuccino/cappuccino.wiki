## Structure of a Framework

A framework is a type of CPBundle that provides shared code and resources for Objective-J applications. It is similar to an Application bundle except it doesn't include a main entry point (main.j). The implementation of Frameworks in Cappuccino is similar to Cocoa Frameworks but differs in some ways.

A framework bundle is made of up several types of elements:
* Objective-J code
* Resources such as images, javascript code, stylesheets, etc.
* Info.plist which describes the bundle

### Objective-J Code

This is the probably the main reason for creating a framework - to share code between applications or create a library that others can use easily with their applications. The source code in a framework is written like any other Objective-J code with a few caveats:

* When using `@import` for a source file within the framework, it is recommended to use the "local" flavor with double-quotes. This indicates to the reader that the import comes from within the framework.

***

    @import "MyClass.j"              // best practice
    @import "MyFramework/MyClass.j"  // requires OBJJ_SEARCH_PATHS contains parent directory
    @import <MyFramework/MyClass.j>  // requires OBJJ_SEARCH_PATHS contains parent directory
    @import <MyClass.j>              // doesn't indicate the file is part of the current framework

* All of the sources of the framework must reside in the same directory. The Objj compiler currently cannot compile a framework with sources located in subdirectories, when those sources are imported by other sources in the framework. This will result in a  "Duplicate Class" error at compile-time.

## Resources

The "Resources" directory contains bundle resources. When `CPBundle` is used to load and locate resources, it looks in this directory. Since all Objj objects are loaded from bundles (either Application or Framework bundles), the Objj runtime knows what bundle each class comes from, and therefore can look to the "owning bundle" to locate resources. This is the default behavior and can be modified by calling CPBundle's methods directly.

## Info.plist

## Main Class

## Creating a Framework

The easiest way to create a framework is to use capp tool
***    
    capp gen --template Framework MyFramework

Will create a new skeleton in the folder "MyFramework". Now add any sources and resources you want to include in the framework.

## Using Frameworks

### OBJJ_SEARCH_PATHS

### Loading a Resource

### 

## Best Practices for Frameworks 