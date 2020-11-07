There are two ways how to implement AjviJS TreeView.
The first way is programmatically like:

<pre><code style="color: red">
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
    imgstatic: ['foldreopen.png', 'folderclose.png']
})
			
this.mytree.view.At('mytree')</code></pre>

and the second way is by defining view in template like:

<pre><code>
<div data-type="tree" store="mytree" imgpath="assets/tree/" imgstatic="fo.png,fc.png" arrows lines autoload editable draggable expanded checkboxes></div>
</code></pre>

In both cases the store name method has to be present into the class.

<pre><code>
mytree(store) {
    store.fill = {
        url: 'mocks/cowboystree.json',
	response: 'json'
    }
}
</code></pre>

When the TreeView is constructed programmatically then the <b>passthrough</b> property must be defined like:

<pre><code>
mytree(store) {
    store.fill = {
        url: 'mocks/cowboystree.json',
	response: 'json',
        passthrough: true
    }
}
</code></pre>