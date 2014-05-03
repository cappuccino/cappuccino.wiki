## Summary

## Structure of a Framework

A framework is a type of CPBundle that provides shared code and resources for Objective-J applications. The implementation of Frameworks in Cappuccino is similar to Cocoa Frameworks but differs in some ways.

A framework bundle is made of up several types of elements:
* Objective-J code
* Resources such as images, javascript code, stylesheets, etc.
* Info.plist which describes the bundle

### Objective-J Code

This is the probably the main reason for creating the bundle. You want to share code between your applications or create a library that others can use easily with their applications. The source code in a framework is written like any other Objective-J code with a few caveats:

* When using `@import` within a framework it is recommended to use the "local" flavor with double-quotes for example:

***

    @import "MyClass.j"
    @import <MyFramework/MyClass.j> 
    @import <MyClass.j> 


## Creating a Framework

## Using the Framework

## Best Practices for Frameworks 