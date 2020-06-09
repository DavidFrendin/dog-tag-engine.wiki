# Menubar
A menubar is a graphical control element which contains drop-down menus.

### Example
`var menu = [];
menu.push({name: 'I am first'});
menu.push({name: 'I am second'});
menu.push({name: 'I have children', children: []});
menu[menu.length-1].children.push({name: 'I am the first child'});
menu[menu.length-1].children.push({name: 'I am the last child', click: function() {alert('i am being clicked, help!');}});
engine.gui.createMenubar(menu);`