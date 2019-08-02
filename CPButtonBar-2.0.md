CPButtonBar is a special AppKit widget as it doesn't exist in Cocoa...

With the introduction of CSS theming and Aristo3 theme, CPButtonBar has been deeply reworked to provide more ease to use and more capabilities.

Even if button bars are aimed to be used into CPSplitView, they can also be used to provide control & status bar to any window.

CPButtonBar can now be used with one of the three provided styles :
* CPButtonBarLegacyStyle : bordered button bar and buttons, gray background

  ![Legacy BB](http://www.segi.be/capptests/CPButtonBar/bbLegacy.png)
* CPButtonBarModernStyle : bordered button bar (not buttons), gray background

  ![Modern BB](http://www.segi.be/capptests/CPButtonBar/bbModern.png)
* CPButtonBarSmoothStyle : unbordered button bar and buttons, translucide background

  ![Smooth BB](http://www.segi.be/capptests/CPButtonBar/bbSmooth.png)
  ![Smooth BB](http://www.segi.be/capptests/CPButtonBar/bbSmooth2.png)

The style to be used can be specified using `- (void)setStyle:(CPButtonBarStyle)style` (or specifying a "user defined runtime attribute" `style` in IB with numeric value 1, 2 or 3 (corresponding to legacy, modern and smooth style).

# How to use it

The simplest way is to add a custom view to a split view view or to a window, to specify `CPButtonBar` as the custom view class and to bind its `delegate` outlet to your code.

The delegate has to implement `- (void)populateButtonBar:(CPButtonBar)aButtonBar` in order to populate the button bar with "buttons".

You can use "user defined runtime attributes" in IB to control some behaviors (see below).

You can also create a button bar by code with `initWithFrame` method.

# Available buttons

You can only use specific buttons provided by a CPButtonBar.

Compatibility with previous implementation is done by supporting the following class methods (that should be avoided) : `+(id)plusButton`, `+(id)minusButton` and `+(id)actionPopupButton`.

*** Work in progress ***