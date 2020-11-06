		<div><br><b>Example of merging templates</b><br><br>In this case we instance the list component class into container component and render it in defined html element.<br>Since we know that list component is going to be added to another component container, we will register the hosting component scope<br>by adding scope argument to the constructor and register the scope in super constructor, so we can use the container component scope into list component if we need it.<br>Now we are going to render the list component into container component using render method.<br><br>tpl/cowboys.html</div>
		<pre><code class="html">
	<button events="click: addCowboyList">Cowboys</button>
	<div id="cowboys" events="add: componentAdded"></div>
		</code></pre><br>
		<div><br>src/cowboys.js</div>
		<pre><code class="javascript">
	// Required import for component class extension.
	import {elements} from 'ajvijs/abstract.js'
	// Optional template import. Note there are no brackets when importing markup templates.
	import cowboys from './../tpl/cowboys.html'
	// Import component to render
	import {cowboylist} from './cowboylist.js'

	export class cowboys extends elements {

		constructor() {
			// Call super constructor and register template for the component.
			super({
				template: cowboylist
			})	
		}

		/**
		* @desc Add cowboy list
		* @param (object) element - Event hosted element
 		* @param (object) event - Triggered event
 		*/
 		addCowboyList(element, event) {
 			// Note we pass this as scope argument to list component.
 			// In case we need to manipulate container component from list component.
 			this.cowboylist = new cowboylist(this)

 			this.cowboylist.render(this.getId('cowboys')).then(() => {
 				// We now call the cowboylist method to remove button event click.
 				// It is possible from here with "this" scope, 
 				// but we want understand how to use this component instance registered into cowboylist
 				this.cowboylist.removeButtonClick(element, event)
 			})
 		}

 		/**
		* @desc List component added to container
		* @param (object) element - Event hosted element
 		* @param (object) event - Triggered event
 		*/
 		componentAdded(element, event) {
 			alert(`Cowboys list is added to container ${element.id}.`)
 		}

	}
		</code></pre>
		<div><br>tpl/cowboylist.html</div>
		<pre><code class="html">
	<ul class="list-group" id="cownboys" events="click: getCowboy">
		<li class="list-group-item"&gt;Clint Eastwood&lt;/li>
		<li class="list-group-item"&gt;John Wayne&lt;/li>
		<li class="list-group-item"&gt;Gary Cooper&lt;/li>
	</ul>
		</code></pre>
		<div><br>src/cowboylist.js</div>
		<pre><code class="javascript">
	// Required import for component class extension.
	import {elements} from 'ajvijs/abstract.js'
	// Optional template import. Note there are no brackets when importing markup templates.
	import {cowboylist} from './../tpl/cowboylist.html'

	export class cowboylist extends elements {

		/**
		* @desc Cowboy list constructor
		* @param (object) scope - Component class scope
 		*/
		constructor(scope) {
			// Call super constructor and register template for the component and the scope of container component.
			super({
				template: cowboylist,
				scope: scope
			})	
		}

		/**
		* @desc Get clicked cowboy
		* @param (object) element - Event hosted element
 		* @param (object) event - Triggered event
 		*/
 		getCowboy(element, event) {
 			alert(`The best cownboy is ${event.target.innerHTML}`)
 		}

 		/**
		* @desc Get clicked cowboy
		* @param (object) element - Event hosted element
 		* @param (object) event - Triggered event
 		*/
 		removeButtonClick(element, event) {
 			// Now we will remove the button click event to prevent adding more cowboy lists
 			// We reffer to container component as the event remove is not possible from this component 
 			// untill the container component scope is not registered
 			this.cowboys.unsetEvent(element, event)
 		}

	}
		</code></pre><br><br>