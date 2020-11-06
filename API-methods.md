		<div><br><b>DOM methods</b><br><br>Methods available for component scope.</div><br>
		<pre><code class="javascript">  component_scope.View({
			name: 'myview',
			store: 'mystore',
			then: 'mycallback'
		})
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Create component view</td>
				</tr>
				<tr>
					<th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>View properties</td>
				</tr>
				<tr>
					<th >Property name</th><th >Property type</th><th >Description</th>
				</tr>
				<tr>
					<td>name</td><td><i>string</i></td><td>View name</td>
				</tr>
				<tr>
					<td>store</td><td><i>string</i></td><td>View store method name</td>
				</tr>
				<tr>
					<td>then</td><td><i>string</i></td><td>View callback method name</td>
				</tr>
				<tr>
					<th >Returned value</th><td>DOM object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Scope()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get current DOM object view scope</td>
				</tr>
				<tr>
					<th >Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Id()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set or get element id</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element id (optional)</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Html()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set or get element inner html</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element inner html</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Style()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set or get element style</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element style</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Css()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set or get element CSS class</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element class name</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.CssContain()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Check if element CSS class name exists</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element class name</td>
				</tr>
				<tr>
					<th>Returned value</th><td>boolean</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.CssRemove()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Remove element class name</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element class name to remove</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.HasEvent()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get element event</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element event name</td>
				</tr>
				<tr>
					<th>Returned value</th><td>boolean</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.SetEvent()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set element event</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element event name</td>
				</tr>
				<tr>
					<td><i>function</i></td><td>Event handler</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.UnsetEvent()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Unset element event</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element event name</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.OverwriteEvent()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Uverwrite element event</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>Element event name</td>
				</tr>
				<tr>
					<td><i>function</i></td><td>Event handler</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Store()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Set or get element store object</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Element store object</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Selector()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get current DOM object view scope</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>string</i></td><td>DOM selector</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.At()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Append element to parent</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Parent element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.AtFirst()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Append element to parent as first child</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Parent element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.AtLast()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Append element to parent as last child</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Parent element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.AtBeforeStart()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Prepend element to referenced element</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Referenced element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.AtAfterEnd()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Append element after referenced element</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Referenced element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Before()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Append element before referenced element</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Referenced element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Replace()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Replace with referenced element</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Referenced element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Parent()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get parent element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Childrens()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get element childrens</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Prev()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get element previous sibling</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Next()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get element next sibling</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  DOMElement.Wrap()</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Wrap element with DOM object container</td>
				</tr>
				<tr>
					<th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td><i>object</i></td><td>Wraper element</td>
				</tr>
				<tr>
					<th>Returned value</th><td>object</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  component_scope.init()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Render application layout</td>
				</tr>
				<tr>
					<th >Returned value</th><td>void</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript">  component_scope.getId(id)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="3">Get element by ID</td>
				</tr>
				<tr>
					<th >Parameter name</th><th>Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>id</td><td><i>string</i></td><td>DOM element identifier</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">DOM element</td>
				</tr>
		</table><br><br>
		<pre><code class="javascript"> component_scope.getTag(tag, element)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get elements by tag name</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>tag</td><td><i>string</i></td><td>Tag name to sreach</td>
				</tr>
				<tr>
					<td>element</td><td><i>[object]</i></td><td>Optional DOM element as search container</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">HTML collection</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript"> component_scope.setTemplate(template)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set component template</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>template</td><td><i>string</i></td><td>Markup template</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getTemplate()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td>Get component template</td>
				</tr>
				<tr>
					<th >Returned value</th><td>HTML document</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.render(container)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Render DOM element into defined container</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>container</td><td><i>object</i></td><td>Container DOM object</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getStoreByName(name)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store object by store name</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>name</td><td><i>string</i></td><td>Store name</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getStoreByDOM(element)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store object from DOM element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element that hosts store object</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getStoreByVar(variableName)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store object from variable</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>variableName</td><td><i>string</i></td><td>Variable name that hosts store object</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getDataObject(element, type)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store data object from element. It is shortcut of <b>component_scope.getStoreByDOM(element).getResponse()</b></td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element that hosts store object</td>
				</tr>
				<tr>
					<td>type</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getDataRow(element, target, type)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store object from variable</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element that hosts store object</td>
				</tr>
				<tr>
					<td>target</td><td><i>object</i></td><td>Clicked row target obejct. Can be obtained with <b>event.target</b> inside event listener</td>
				</tr>
				<tr>
					<td>type</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.getIndexRow(element, target)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store object from variable</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element that hosts store object</td>
				</tr>
				<tr>
					<td>target</td><td><i>object</i></td><td>Clicked row target obejct. Can be obtained with <b>event.target</b> inside event listener</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">number</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.'storeName'OnTarget(targetElement, targetStore)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Encapsulated method before target store actions</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>targetElement</td><td><i>object</i></td><td>Target element that hosts store object</td>
				</tr>
				<tr>
					<td>targetStore</td><td><i>object</i></td><td>Target element store object</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">[boolean]</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.'storeName'EditableRules(hub)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Load store fields rules if <b>editable attribute</b> is added to view</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>hub</td><td><i>function</i></td><td>Abstract method for registering fields pattern</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.'storeName'DateTimeFilter(element, columnRules)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Sets custom datetime picker for date field filters</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Filter input date time element where to apply custom datetime picker</td>
				</tr>
				<tr>
					<td>columnRules</td><td><i>object</i></td><td>Defined rules for the date field</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<div><br><b>Event methods</b><br><br>Methods available for component scope.</div><br>
		<pre><code class="javascript">  component_scope.setEvent(element, event, fn)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Register event for element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>DOM element to register event</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Event name</td>
				</tr>
				<tr>
					<td>fn</td><td><i>function</i></td><td>Function to trigger</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.overwriteEvent(element, event, fn)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Overwrite event for element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>DOM element to register event</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Event name</td>
				</tr>
				<tr>
					<td>fn</td><td><i>function</i></td><td>Function to trigger</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.unsetEvent(element, event)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Unset event for element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>DOM element with registered event</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Event name</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.hasEvent(element, event)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Check if DOM element has registered event</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>DOM element with registered event</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Event name</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">boolean</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  component_scope.restoreEvents(element)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Restore default events for element, element collection or entire template</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>[object]</i></td><td>Optional DOM element to restore event,<br>if empty then all defined events in component template will be restored</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>		
		<div><br><b>Store methods</b><br><br>Methods available for component store.</div><br>
		<pre><code class="javascript">  store.applyStoreToDOM(element, scope)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Register store to DOM element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element to register store</td>
				</tr>
				<tr>
					<td>scope</td><td><i>object</i></td><td>Component scope</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>		
		<pre><code class="javascript">  store.setStoreActions(element)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set store actions programmatically for selected element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element to register store</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>		
		<pre><code class="javascript">  store.setStoreDelete(element, storeName)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set store delete actions for selected view (table, div) element</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element to register store</td>
				</tr>
				<tr>
					<td>storeName</td><td><i>string</i></td><td>Store name</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.delegateOnTarget(element, event, storeType, data)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Sets the event on element to affect on the fly the 'storeName'OnTarget method and perform defined actions on target store</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>element</td><td><i>object</i></td><td>Element to register event</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Event to trigger</td>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type to affect (fill|save|delete)</td>
				</tr>
				<tr>
					<td>data</td><td><i>object</i></td><td>Data to delegate</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.setUri(storeType, uri)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set store URI</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>uri</td><td><i>string</i></td><td>Store http request url</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.getUri(storeType)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store URI</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">string</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.setResponseType(storeType, responseType)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set response type json|xml|text</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>responseType</td><td><i>string</i></td><td>Store http request response type (json|xml|text)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.getResponseType(storeType)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get response type json|xml|text</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">string</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  let storeType = 'fill'

	let params = {
		id: 123,
		...
	}

	store.setParams(storeType, params)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set store http request parameters. This action removes all prior parameters</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>params</td><td><i>object</i></td><td>Store parameters</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.getParams(storeType)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store http request parameters</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  let storeType = 'save'

	let param = {
		id: 123
	}

	store.addParam(storeType, param)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Add store http request parameter. This action add a parameter to existing store parameters</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>param</td><td><i>object</i></td><td>Store parameter</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.removeParam(storeType, param)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Remove store http request parameter</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>param</td><td><i>string</i></td><td>Store parameter name</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  let storeType = 'delete'

	let events = {
		loadend: e => {},
		...
	}

	store.setEvents(storeType, events)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Add store native http request events.<br>This action removes all existing events, <b>load</b> and <b>error</b> events are reserved and cannot be overwrited</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>events</td><td><i>object</i></td><td>Store events</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.getEvents(storeType)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store native http request events</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  let storeType = 'save'

	let event = {
		loadstart: e => {}
	}

	store.addEvent(storeType, event)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Add store http request event.<br>This action add an event to existing store events, <b>load</b> and <b>error</b> events are reserved and cannot be overwrited</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>event</td><td><i>object</i></td><td>Store event</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  let storeType = 'save'

	let event = 'loadstart'

	store.removeEvent(storeType, event)			
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Remove store http request event, <b>load</b> and <b>error</b> events are reserved and cannot be removed</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>storeType</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<td>event</td><td><i>string</i></td><td>Store event</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.Fill()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">DOM store <b>fill async</b> action</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.fillData(data)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Fill store from data, like imports or array object</td>
				</tr>
				<tr>
					<th >Parameter name</th><th >Parameter type</th><th >Description</th>
				</tr>
				<tr>
					<td>data</td><td><i>object</i></td><td>Store data in JSON format</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.Save()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">DOM store <b>save async</b> action</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.Delete()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">DOM store <b>delete async</b> action</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.getResponse(type)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Get store response data</td>
				</tr>
				<tr>
					<td>type</td><td><i>string</i></td><td>Store type (fill|save|delete)</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">object</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.Add()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Add new row to view (table, div) element</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.paginateFirst()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set first page for data view in table or div element</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.paginatePrev()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set previous page for data view in table or div element</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.paginatePage(event)
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set page typed from input for data view in table or div element</td>
				</tr>
				<tr>
					<td>event</td><td><i>object</i></td><td>Keyup or keydown input event for change data view page. If called programmatically reloads the last page state and no event parameter is needed</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.paginateNext()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set next page for data view in table or div element</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>
		<pre><code class="javascript">  store.paginateLast()
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
				<tr>
					<th >Method description</th><td colspan="2">Set last page for data view in table or div element</td>
				</tr>
				<tr>
					<th >Returned value</th><td colspan="2">void</td>
				</tr>
		</table>
		<br><br>