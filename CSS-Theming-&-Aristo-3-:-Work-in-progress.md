You can find on this page the current state of CSS Theming & Aristo 3 CSS theme as it is pushed in PR's.

I'll adapt this page as often as possible, so you'll be able to test what's ready (or testable even if not finished).

As list of known problems can be found at the end of this page.

Globally, only standard size controls are done. Other sizes will come later (small & mini).

For now, in order to test Aristo3, you have to include those PR's : 

#2688, #2689, #2701, #2719, #2760, #2761, #2777, #2827, #2828, #2831, #2835

- Aristo3 theme : #2830 (a highly "in progress" work, please be kind on this one)
- CPButton : #2829 (only standard size push buttons are finished)
- CPCheckBox : should be OK without modification (but needs new CPButton)
- CPRadio : should be OK without modification (but needs new CPButton)
- CPTextField : #2832
- CPSearchField : #2833 (this one needs #2777 !)
- CPBox : #2834
- Menus : #2836
- CPScrollView : #2837
- CPSegmentedControl : #2838
- CPSlider : #2839
- CPSplitView : #2840 (be cautious, not yet ready for prime time...)
- CPTabView : #2841
- Windows : #2842
- Tables : #2843

Add the following declarations in your Info.plist : 

- CPDefaultTheme : Aristo3
- CPSystemFontFace : SFNSText, Helvetica Neue
- CPSystemFontSize : 13

For optimal rendering, update your index(-debug).html file, replacing the <style>...</style> statement with : 

>         <style type="text/css">
>             html, body, h1, p {
>                 margin: 0;
>                 padding: 0;
> 
>                 // Use optimizeLegibility for text precision ; auto for standard rendering
>                 text-rendering: optimizeLegibility;
>             }
> 
>             /* We need a body wrapper because Cappuccino is unhappy if we change the body element */
>             #cappuccino-body {
>                 /* Position it absolutely so it will fill the height without content */
>                 position: absolute;
>                 top: 0;
>                 bottom: 0;
>                 width: 100%;
> 
>                 /* Put it at the bottom of the stack so it doesn't interfere with UI */
>                 z-index: 0;
>             }
> 
>             #cappuccino-body .container {
>                 display: table;
>                 margin: 0 auto;
>                 height: 100%;
>             }
> 
>             #cappuccino-body .content {
>                 display: table-cell;
>                 height: 100%;
>                 vertical-align: top;
>             }
> 
>             #loading {
>                 position: relative;
>                 top: 35%;
>             }
> 
>             #loading-text {
>                 height: 1.5em;
>                 color: #555;
>                 font: normal bold 36px/36px Arial, sans-serif;
>             }
> 
>             #progress-indicator {
>                 padding: 0px;
>                 height: 16px;
>                 border: 5px solid #555;
>                 border-radius: 18px;
>                 background-color: white;
>             }
> 
>             #progress-bar {
>                 position: relative;
>                 top: -1px;
>                 left: -1px;
>                 display: block;
>                 height: 18px;
> 
>                 /* Compensate for moving the bar left 1px to overlap the indicator border */
>                 border-right: 1px solid #555;
>                 background-color: #555;
>             }
> 
>             #noscript {
>                 position: relative;
>                 top: 35%;
>                 padding: 1em 1.5em;
>                 border: 5px solid #555;
>                 border-radius: 16px;
>                 background-color: white;
>                 color: #555;
>                 text-align: center;
>                 font: bold 24px Arial, sans-serif;
>             }
> 
>             #noscript a {
>                 color: #98c0ff;
>                 text-decoration: none;
>             }
>         
>         @font-face {
>             font-family: 'SFNSText';
>             src: local(".SFNSText-Light"), url("Resources/fonts/SFNSText-Light.woff") format("woff");
>             font-weight: 300
>         }
>         @font-face {
>             font-family: 'SFNSText';
>             src: local(".SFNSText-Medium"), url("Resources/fonts/SFNSText-Medium.woff") format("woff");
>             font-weight: 500
>         }
>         @font-face {
>             font-family: 'SFNSDisplay';
>             src: local(".SFNSDisplay-Light"), url("Resources/fonts/SFNSDisplay-Light.woff") format("woff");
>             font-weight: 300
>         }
>         @font-face {
>             font-family: 'SFNSDisplay';
>             src: local(".SFNSDisplay-Medium"), url("Resources/fonts/SFNSDisplay-Medium.woff") format("woff");
>             font-weight: 500
>         }
>         @font-face {
>             font-family: 'SFNSText';
>             src: local(".SFNSText"), url("Resources/fonts/SFNSText-Regular.woff") format("woff");
>             font-weight: 400
>         }
>         @font-face {
>             font-family: 'SFNSText';
>             src: local(".SFNSText-Bold"), url("Resources/fonts/SFNSText-Bold.woff") format("woff");
>             font-weight: 600
>         }
>         @font-face {
>             font-family: 'SFNSDisplay';
>             src: local(".SFNSDisplay"), url("Resources/fonts/SFNSDisplay-Regular.woff") format("woff");
>             font-weight: 400
>         }
>         @font-face {
>             font-family: 'SFNSDisplay';
>             src: local(".SFNSDisplay-Bold"), url("Resources/fonts/SFNSDisplay-Bold.woff") format("woff");
>             font-weight: 600
>         }
>         </style>


## Known problems 
- [Should now be OK] check marks of check boxes placed in a table cell don't follow the box (@jasperdeb)
- CPBox setFillColor with a CPColor does not work (@jasperdeb)
- CPBox setBorderType:CPLineBorder does not work (@jasperdeb)
- When a CPSearchField is used in an automatic layout, the magnifying glass in the center of textfield does not follow the changed width of the field. In Cocoa the position of the magnifying glass is updated when the size changes. (@jasperdeb)
- CPTokenField the letters g and j fall of the tokenfield. (@jasperdeb)
- CPCheckBox as an element in a CPTableView the animation is also there when the data in the CPTableView is (re)loaded. (@jasperdeb)
- CPSearchField without placeholder text is not working (@timhowell01)
- autosave seems to brake split views, tables, … during initialization (@didierkorthoudt)

A simple Python script is available to [download necessary Pull Requests as patches](https://gist.github.com/enquora/397b9eb6cab013cdd2e4d524c7ab0e42#file-get_aristo3_patches-py) for application to a test repository

## capp_env Aristo3 "Work in Progress"

Here is a built Aristo3 capp_env archive. It's a clone of my own dev environment (so with plenty of debug messages, ...).

### 2019-04-30

What's new : 
- CPSearchField fixes : 
  - Consistent behavior with modern Cocoa when loosing then getting back key first responder (when changing key window)
  - When a search action is set, "return" now selects the input characters
  - When clicking on the cancel search cross (or "esc"), the field looses its first key responder status (consistent with Cocoa)
  - Correct animation of the magnifier and placeholder text when entering the field (the input caret now appears AFTER the end of the animation)
  - Correct tracking areas management

- CPMenu fixes (for the search menu but also for all menus) : 
  - When an item is selected, passing the mouse over an inactive item deselects the first one (consistent with Cocoa)
  - When using keyboard arrows to navigate the menu, now stops at first/last active item (consistent with Cocoa)
  - When typing characters, now correctly filters them (blocking them from being also entered in the search field)

This version can be downloaded here : http://www.segi.be/capptests/work-20190430.zip

### 2019-04-28 

- First distribution : http://www.segi.be/capptests/work.zip