# Foreword
The visual approach to the GUI is heavily influenced by material design, paper elements and fluent ui. With that said, the DTE GUI is neither of those and has no ambition to conform to their respective design guides - though concepts and elements may share similarities.

The goal is to provide sufficient graphical elements to meet most needs while providing a cohesive aesthetic end-user interface.

The aesthetics of the DTE GUI is based on "flat design 2.0" or "almost flat design", with a balanced minimalistic approach - providing visual feedback while avoiding visual noise.


# Basic inputs
## Buttons
Buttons are among the most basic input elements. It provides the end-user with an action, which is expressed by the end-user by clicking on it.

Buttons are flat on the same plane as its container and normally have no background, the context in which the button appears should be sufficient in UX terms to explain for the end-user its interactive purpose.

Buttons can be distinct, which should make it forcefully clear that it's separate in meaning or severity from other nearby similar elements, by inverting its background and foreground colors.

An example of distinct buttons: You have a white container with some bread-text and two buttons. One button dismisses the container, and one button will permanently delete resources. The dismiss-button as a normal button will appear unobtrusive and blend with the other elements and background. The distinct action button will contrast next to the dismiss-button as a filled square shape, drawing the end-users attention.

### Example
```html
<button class="dte-button" anim="ripple">I'm a basic button</button>
<button class="dte-button dte-distinct" anim="ripple">And I'm a distinct button</button>
```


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


## Alert
Alert is a shortcut for Dialog, that creates a simple dialog with only content.

### Example
```javascript
engine.gui.alert('Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live.');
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