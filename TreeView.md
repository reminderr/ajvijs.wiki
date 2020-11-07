There are two ways how to implement AjviJS TreeView.
The first way is programmatically like:

```javascript
this.TreeView({
    name: 'mytree',
    cross: true,
    lines: true,
    store: 'mytree',
    checkboxes: true,
    editable: true,
    draggable: true,
    expanded: true,
    imgpath: 'assets/tree/',
    imgstatic: ['folderopen.png', 'folderclose.png']
})
			
this.mytree.view.At('mytree')
```

and the second way is by defining view in template like:

```javascript
<div data-type="tree" 
     store="mytree" 
     imgpath="assets/tree/" 
     imgstatic="folderopen.png,folderclose.png" arrows lines autoload editable draggable expanded checkboxes></div>
```

In both cases the store name method has to be present into the class.

```javascript
mytree(store) {
    store.fill = {
        url: 'mocks/cowboystree.json',
	response: 'json'
    }
}
```

When the TreeView is constructed programmatically then the <b>passthrough</b> property must be defined like:

```javascript
mytree(store) {
    store.fill = {
        url: 'mocks/cowboystree.json',
	response: 'json',
        passthrough: true
    }
}
```