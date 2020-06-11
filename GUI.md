# Foreword
The visual approach to the GUI is heavily influenced by material design, paper elements and fluent ui. With that said, the DTE GUI is neither of those and has no ambition to conform to their respective design guides - though concepts and elements may share similarities.

The goal is to provide sufficient graphical elements to meet most needs while providing a cohesive aesthetic end-user interface.

The aesthetics of the DTE GUI is based on "flat design 2.0" or "almost flat design", with a balanced minimalistic approach - providing visual feedback while avoiding visual noise.


# Basic inputs
## Buttons

# Commands, menus & navs
## Menubar
A menubar is a graphical control element which contains drop-down menus.

### Example
```javascript
var menu = [];
menu.push({name: 'I am first'});
menu.push({name: 'I am second'});
menu.push({name: 'I have children', children: []});
menu[menu.length-1].children.push({name: 'I am the first child'});
menu[menu.length-1].children.push({name: 'I am the last child', click: function() {alert('i am being clicked, help!');}});
engine.gui.createMenubar(menu);
```

# Notification & engagement

## Dialog
A dialog is an obtrusive graphical logic control which require input from the user to proceed. The dialog is a purely graphical element and does not block the executing thread.

### Example
```javascript
engine.gui.createDialog({
    caption: 'Create new file',
    content: 'Are you sure you want to create a new file? Any unsaved changes will be lost.',
    actions: ['Cancel', 'Create new']});
```

### API
*Method*
GUI.createDialog

*params*
* *caption* - optional, sets a header element for the dialog
* *content* - the dialog body content. scrolls if the content takes up more than 20vh.
* *actions* - optional, array of strings representing button choices for the dialog. Defaults to 'Ok'.
* *clickToDismiss* - optional, boolean representing if clicking outside of the modal should close it. Defaults to false.


# Effects
GUI effects are support functions for the various DTE GUI elements. It's mostly internal features but could be used in a broader context.

## Ripple
Borrowed from material design, ink ripple is an interaction effect to denote a surface interaction.

This is used on buttons and button-like elements to provide a visual queue when the element has been interacted with.

Javascript is used to provide the CSS with mouse-click coordinates to the element, and therefore requires a 'click' eventListener.

To enable ripple animation for an element, the element must have the attribute "anim" set to "ripple".

DTE GUI automatically traverse the DOM for all elements with anim=ripple attribute and applies the click event. It also checks when new elements are introduced to the DOM and applies the same logic, so this also works for dynamically generated elements.

### Example
```html
<button class="dte-button" anim="ripple">I'm rippley</button>
```