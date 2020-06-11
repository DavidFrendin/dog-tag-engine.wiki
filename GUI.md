# Menubar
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


# Dialog
A dialog is an obtrusive graphical logic control which require input from the user to proceed.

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