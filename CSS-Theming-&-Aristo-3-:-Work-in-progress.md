You can find on this page the current state of CSS Theming & Aristo 3 CSS theme as it is pushed in PR's.

I'll adapt this page as often as possible, so you'll be able to test what's ready (or testable even if not finished).

As list of known problems can be found at the end of this page.

Globally, only standard size controls are done. Other sizes will come later (small & mini).

For now, in order to test Aristo3, you have to include those PR's (or use the capp_env archive below) : 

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
- CPSplitView : #2840
- CPTabView : #2841
- Windows : #2842
- Tables : #2843

Add the following declarations in your Info.plist : 

- CPDefaultTheme : Aristo3


## Known problems 
- CPBox setFillColor with a CPColor does not work (@jasperdeb)
- CPBox setBorderType:CPLineBorder does not work (@jasperdeb)
- CPTokenField the letters g and j fall of the tokenfield. (@jasperdeb)
- CPCheckBox as an element in a CPTableView the animation is also there when the data in the CPTableView is (re)loaded. (@jasperdeb)
- autosave seems to break tables, … during initialization (@didierkorthoudt)

A simple Python script is available to [download necessary Pull Requests as patches](https://gist.github.com/enquora/397b9eb6cab013cdd2e4d524c7ab0e42#file-get_aristo3_patches-py) for application to a test repository

## capp_env Aristo3 "Work in Progress"

Here is a built Aristo3 capp_env archive. It's a clone of my own dev environment (so with plenty of debug messages, ...).

### 2019-05-14

What's new : 
- CPSplitView should be now retro-compatible with Aristo2
- CPSplitView should be optimized in terms of performances
- CPSplitView code cleaned
- CPSearchField : if you set " " (a single space) as placeholder, it will left align the magnifier even when not editing (this is a disruption from Cocoa but it permits you to choose your search field look)

This version can be downloaded here : http://www.segi.be/capptests/work-20190514.zip


### 2019-05-09

What's new : 
- CPSplitView now provides a correct pane divider, with the same look&feel as Cocoa.
- CPButton now correctly displays its label

This version can be downloaded here : http://www.segi.be/capptests/work-20190509.zip


### 2019-05-08

What's new : 
- CPSplitView should be ready for tests. Some optimization needs to be done (and code clean up), and Aristo2 compatibility is not yet fixed.
- Please note that CPSplitView follows now the modern Cocoa way but without CPSplitViewController (so also without NSSplitViewItem). Please refer to the documentation (https://developer.apple.com/documentation/appkit/nssplitview?language=objc) for new methods (arrangedSubviews, arrangesAllSubviews, -addArrangedSubview:, insertArrangedSubview:atIndex:, -removeArrangedSubview:). Holding priorities are not implemented as we don't have (yet) auto layout in Cappuccino.
- Of course, CPSplitView is 100% CSS based.

This version can be downloaded here : http://www.segi.be/capptests/work-20190508.zip


### 2019-05-05

What's new : 
- CPSearchField is now available in the 3 control sizes (regular, small, mini) and should be fully operational.
- CPFont is now themed. That means that you don't have to add anything to your Info.plist (beside specifying Aristo3 as default theme), nor to your index(-debug).html (if you had done this with previous release, please step back as this could interfere). CSS font definition is now done automatically at runtime, based on the theme. Remark : if you specify the system font in your Info.plist, this will have priority over theme values (so you keep your font).
- I've started to clean up font definitions in the theme descriptors to that controls effectively use system font (in the correct size)

This version can be downloaded here : http://www.segi.be/capptests/work-20190505.zip


### 2019-04-30

What's new : 
- CPSearchField fixes : 
  - Consistent behavior with modern Cocoa when losing then getting back key first responder (when changing key window)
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