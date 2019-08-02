CPButtonBar is a special AppKit widget as it doesn't exist in Cocoa...

With the introduction of CSS theming and Aristo3 theme, CPButtonBar has been deeply reworked to provide more ease of use and more capabilities.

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

In CPButtonBar 2.0, you don't ask the class for buttons anymore but you have to ask your instance. That is : instead of doing `myPlusButton = [CPButtonBar plusButton]`, you have to do `myPlusButton = [myButtonBar plusButton]`.

Here are the various items you can use with the new CPButtonBar : 

## Image button

`- (id)buttonWithImage:(CPImage)image alternateImage:(CPImage)alternateImage`

The provided images should be 16x16. For better rendering, use double resolution images (32x32 declared as 16x16) or, even better, pure CSS images (not always easy). The alternate image is used when the button is pushed.

## Template image button

`- (id)buttonWithTemplateImage:(CPTemplateImage)templateImage`

where template image is : 
* CPAddTemplateImage : a plus (+) sign
* CPRemoveTemplateImage : a minus (-) sign
* CPActionTemplateImage : a gearing
* (more to come in the future)

BTW, `- (id)plusButton` just returns `buttonWithTemplateImage:CPAddTemplateImage`, etc.

## Image pulldown menu

`- (id)pulldownButtonWithImage:(CPImage)image alternateImage:(CPImage)alternateImage`

Provides a pulldown menu button. See `buttonWithImage` for more information.

## Template image pulldown menu

`- (id)pulldownButtonWithTemplateImage:(CPTemplateImage)templateImage`

Provides a pulldown menu button based on standard images. See `buttonWithTemplateImage` for more information.

## Textual pulldown menu

`- (id)pulldownButtonWithTitle:(CPString)aTitle`

Provides a pulldown menu button using `aTitle` as label.

## Textual popup button

`- (id)popUpButton`

## Search field

`- (id)searchFieldWithPlaceholder:(CPString)placeholder minWidth:(int)minWidth maxWidth:(int)maxWidth`

## Fixed width label

`- (id)labelWithTitle:(CPString)aTitle`

or

`- (id)labelWithTitle:(CPString)aTitle width:(int)aWidth`

## Adaptative width label

`- (id)adaptativeLabelWithTitle:(CPString)aTitle`

## Separator

`- (id)separator`

## Flexible space

`- (id)flexibleSpace`
 
 
# Available methods

## Managing buttons

### Set the buttons

`- (void)setButtons:(CPArray)buttons`

### Add a button

`- (void)addButton:(id)button`

### Get the buttons

`- (CPArray)buttons`

## Controlling the appearance

### Choose the button bar style

`- (void)setStyle:(CPButtonBarStyle)style`

### Add or remove borders to buttons

`- (void)setButtonsAreBordered:(BOOL)shouldBeBordered`

### Add or remove top separator

`- (void)setDrawsSeparator:(BOOL)shouldDrawSeparator`

### Set transparency

`- (void)setIsTransparent:(BOOL)shouldBeTransparent`

## Resize controls

## Automatic resize control

`- (void)setAutomaticResizeControl:(BOOL)shouldAutomaticallyAddResizeControl`

## Manual resize control

`- (void)setHasLeftResizeControl:(BOOL)shouldHaveLeftResizeControl`
`- (void)setHasRightResizeControl:(BOOL)shouldHaveRightResizeControl`

### Delegating

`- (void)setDelegate:(id <CPButtonBarDelegate>)aDelegate`


*** Work in progress ***