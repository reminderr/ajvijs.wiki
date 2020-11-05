	<h2>Properties</h2>
		<div><br>Note: We use Bootstrap integration for examples.</div><br>
		<div><b>Table attributes</b></div><br>
		<pre><code class="html">  &lt;table class="table table-condensed table-striped" store="myStore" targetstore="nyTargetStore" autoload linenumber&gt;
  	&lt;thead&gt;  
  	  &lt;tr&gt;
  	  	&lt;th&gt;Cowboy&lt;/th&gt;&lt;th&gt;Country&lt;/th&gt;&lt;th&gt;Revolver&lt;/th&gt;
	  &lt;/tr&gt;
	&lt;/thead&gt;
  	&lt;tbody&gt;  
  	  &lt;tr&gt;
  	  	&lt;td&gt;{{cowboy}}&lt;/td&gt;&lt;td&gt;{{country}}&lt;/td&gt;&lt;td&gt;{{revolver}}&lt;/td&gt;
	  &lt;/tr&gt;
	&lt;/tbody&gt;
  &lt;/table&gt;
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr class="info">
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>store</th><td><i>string</i></td><td>Store indentifier and method name</td>
				</tr>
				<tr>
					<th>autoload</th><td><i></i></td><td>Automatically load store data defined in store name method</td>
				</tr>
				<tr>
					<th>targetstore</th><td><i>string</i></td><td>Load target store data after saving</td>
				</tr>				
				<tr>
					<th>linenumber</th><td><i></i></td><td>Insert table line numbers</td>
				</tr>
				<tr>
					<th>editable</th><td><i></i></td><td>Make table editable on double click cell</td>
				</tr>
				<tr>
					<th>paginate</th><td><i>number</i></td><td>Pagination for table data</td>
				</tr>
			</tbody>
		</table><br>
		<div>Bellow is the example of returned data from store.<br>
		<pre><code class="html">  [{
	"id": "1",
	"cowboy": "John Wayne",
	"country": "Texas",
	"revolver": "Colt"
  },{
	"id": "2",
	"cowboy": "Clint Eastwood",
	"country": "California",
	"revolver": "Smith & Wesson"
  },{
	"id": "3",
	"cowboy": "Gary Cooper",
	"country": "Montana",
	"revolver": "LeMat"
  }]
		</code></pre>
		If target store attribute is specified then the <b>onClick</b> event is added to table row in order to load targeted DOM element store.<br>
		The store can be used with or without <b>thead</b>, <b>tbody</b> and <b>tfoot</b> tags, just define <b>storeitem</b> attribute as store row placeholder.
		<br><br>
		<div><br><b>DIV layer attributes</b></div><br>
		<pre><code class="html">  &lt;div class="container" store="myStore" targetstore="nyTargetStore" autoload linenumber&gt;
  	&lt;div class="row"&gt;
  	  &lt;div class="col-dm-2"&gt;Cowboy&lt;/div&gt;&lt;div class="col-dm-2"&gt;Country&lt;/div&gt;&lt;div class="col-dm-2"&gt;Revolver&lt;/div&gt;
	&lt;/div&gt;
  	&lt;div class="row tablebody"&gt;
  	  &lt;div class="col-dm-2"&gt;{{cowboy}}&lt;/div&gt;&lt;div class="col-dm-2"&gt;{{country}}&lt;/div&gt;&lt;div class="col-dm-2"&gt;{{revolver}}&lt;/div&gt;
	&lt;/div&gt;
  &lt;/div&gt;
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr class="info">
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>store</th><td><i>string</i></td><td>Store indentifier and method name</td>
				</tr>
				<tr>
					<th>class</th><td><i>string</i></td><td>Class <b>tablebody</b> is mandatory for div based views</td>
				</tr>
				<tr>
					<th>autoload</th><td><i></i></td><td>Automatically load store data defined in store name method</td>
				</tr>
				<tr>
					<th>targetstore</th><td><i>string</i></td><td>Trget store name. If nested compennts then component1.component2.storeName</td>
				</tr>				
				<tr>
					<th>linenumber</th><td><i></i></td><td>Insert table line numbers</td>
				</tr>
				<tr>
					<th>editable</th><td><i></i></td><td>Make table editable on double click cell</td>
				</tr>
				<tr>
					<th>paginate</th><td><i>number</i></td><td>Pagination for table data</td>
				</tr>
			</tbody>
		</table><br>
		If target store attribute is specified then the <b>onClick</b> event is added to DIV class="row" in order to load targeted DOM element store.<br>
		Div header titles can be used as footer also, just put the titles as last row of container div.
		<br><br>
		<div><br><b>List attributes (available for ordered and unordered lists)</b></div><br>
		<pre><code class="html">  &lt;ul class="list-group" store="myStore" targetstore="nyTargetStore" placeholder="Cowboys" placeholderclasses="list-group-item-primary" autoload&gt;
  	 &lt;li class="list-group-item"&gt;{{cowboy}}&lt;/div&gt;
  &lt;/ul&gt;
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr class="info">
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>store</th><td><i>string</i></td><td>Store indentifier and method name</td>
				</tr>
				<tr>
					<th>autoload</th><td><i></i></td><td>Automatically load store data defined in store name method</td>
				</tr>
				<tr>
					<th>targetstore</th><td><i>string</i></td><td>Trget store name. If nested compennts then component1.component2.storeName</td>
				</tr>	
				<tr>
					<th>placeholder</th><td><i>string</i></td><td>Placeholder title for the list</td>
				</tr>
				<tr>
					<th>placeholderclasses</th><td><i></i></td><td>Placeholder css class or classes separated by comma if more then one</td>
				</tr>
				<tr>
					<th>activeclasses</th><td><i></i></td><td>Active list item css class or classes separated by comma if more then one</td>
				</tr>			
			</tbody>
		</table><br>
		If target store attribute is specified then the <b>onClick</b> event is added to list item in order to load targeted DOM element store.
		<br><br>		
		<div><br><b>Form attributes</b></div><br>
		<pre><code class="html">  &lt;form store="myStore" targetstore="nyTargetStore" autoload&gt;
  	&lt;input type="text" id="cowboy"&gt;
 	&lt;button myStore="save"&gt;Save&lt;/button&gt;
  	&lt;button myStore="delete"&gt;Delete&lt;/button&gt;
  &lt;/form&gt;
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr class="info">
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>store</th><td><i>string</i></td><td>Store indentifier and method name</td>
				</tr>
				<tr>
					<th>autoload</th><td><i></i></td><td>Automatically load store data defined in store name method</td>
				</tr>
				<tr>
					<th>targetstore</th><td><i>string</i></td><td>Trget store name. If nested compennts then component1.component2.storeName</td>
				</tr>		
				<tr>
					<th>placeholder</th><td><i>string</i></td><td>Placeholder title for the list</td>
				</tr>		
			</tbody>
		</table><br>
		If target store attribute is specified then the targeted store loads on form <b>SAVE</b> or <b>DELETE</b> actions.<br>
		NOTE: Buttons that use default store actions like <b>SAVE</b> or <b>DELETE</b> must be defined inside the <b>FORM</b> tag.<br>
		NOTE: If the autoload attribute is set to true or the store is targeted by another element then the <b>input type hidden with ID attribute</b><br>is created automatically for item identifier.
		<br><br>
		<div><br><b>Select attributes</b></div><br>
		<pre><code class="html">  &lt;select class="custom-select" store="myStore" targetstore="nyTargetStore" placeholder="Cowboys" autoload&gt;
  	 &lt;option&gt;{{cowboy}}&lt;/option&gt;
  &lt;/select&gt;
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr class="info">
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>store</th><td><i>string</i></td><td>Store indentifier and method name</td>
				</tr>
				<tr>
					<th>autoload</th><td><i></i></td><td>Automatically load store data defined in store name method</td>
				</tr>
				<tr>
					<th>targetstore</th><td><i>string</i></td><td>Trget store name. If nested compennts then component1.component2.storeName</td>
				</tr>				
			</tbody>
		</table><br>
		If target store attribute is specified then the <b>onChange</b> event is added to list item in order to load targeted DOM element store.
		<br><br>
		<div><br><b>DOM event attribute</b></div>
		<pre><code class="html">  &lt;button events="click: myClickMethod"&gt;&lt;/button&gt;

		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>events</th><td><i>string</i></td><td>Events to perform on defined element in format event:method (, comma separated)</td>
				</tr>
			</tbody>
		</table><br><br>
		<h2>Store properties</h2>
		<div><br><b>Fill properties</b></div><br>
		<pre><code class="javascript">  store.fill = {
	url: 'myresponseuri.php',
	response: 'xml',
	headers: {
		'Content-Type': 'application/xml',
	},
	passthrough: true,
	params: {
		id: 123
	},
	events: {
		loadend: e => {
			let data = store.getResponse()
		}
	}
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>url</th><td><i>string</i></td><td>Request uri path</td>
				</tr>
				<tr>
					<th>response</th><td><i>string</i></td><td>Response format json|xml|text</td>
				</tr>
				<tr>
					<th>headers</th><td><i>object</i></td><td>HTTP request headers</td>
				</tr>
				<tr>
					<th>passthrough</th><td><i>boolean</i></td><td>Avoid element store DOM formatter to manipulate response on loadend event if store is attached to DOM object. If store is attached to variable this property can be avoided</td>
				</tr>
				<tr>
					<th>params</th><td><i>object</i></td><td>Additional parameters passed to http request</td>
				</tr>
				<tr>
					<th>events</th><td><i>object</i></td><td>Http request events to perform on defined store. <b>load</b> and <b>error</b> events cannot be overwrited.<br>All other native Http request events supported</td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Save properties</b></div><br>
		<pre><code class="javascript">  store.save = {
	url: 'mysaveuri.php',
	response: 'json',
	headers: {
		'Content-Language': 'en-US',
		'Content-Type': 'multipart/form-data',
	},
	approved: this.validateForm,
	params: {
		id: 123
	},
	events: {
		loadend: e => {
			utils.msg('Data saved successfully')
		}
	}
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>url</th><td><i>string</i></td><td>Request uri path</td>
				</tr>
				<tr>
					<th>response</th><td><i>string</i></td><td>Response format json|xml|text</td>
				</tr>
				<tr>
					<th>headers</th><td><i>object</i></td><td>HTTP request headers</td>
				</tr>
				<tr>
					<th>approved</th><td><i>function</i></td><td>If defined then the store does not execute untill the function returns true<br>The parameters passed to method are element where store is attached and triggered event <b>(element, event)</b></td>
				</tr>
				<tr>
					<th>params</th><td><i>object</i></td><td>Additional parameters passed to http request</td>
				</tr>
				<tr>
					<th>events</th><td><i>object</i></td><td>Http request events to perform on defined store. <b>load</b> and <b>error</b> events cannot be overwrited.<br>All other native Http request events supported</td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Delete properties</b></div><br>
		<pre><code class="javascript">  store.delete = {
	url: 'mydeleteuri.php',
	response: 'json',
	headers: {
		'Content-Type': 'text/plain',
	},
	params: {
		id: 123
	},
	events: {
		loadend: e => {
			store.Fill()
		}
	}
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>url</th><td><i>string</i></td><td>Request uri path</td>
				</tr>
				<tr>
					<th>response</th><td><i>string</i></td><td>Response format json|xml|text</td>
				</tr>
				<tr>
					<th>headers</th><td><i>object</i></td><td>HTTP request headers</td>
				</tr>
				<tr>
					<th>approved</th><td><i>function</i></td><td>If defined then the store does not execute untill the function returns true<br>The parameters passed to method are element where store is attached and triggered event <b>(element, event)</b></td>
				</tr>
				<tr>
					<th>params</th><td><i>object</i></td><td>Additional parameters passed to http request</td>
				</tr>
				<tr>
					<th>events</th><td><i>object</i></td><td>Http request events to perform on defined store. <b>load</b> and <b>error</b> events cannot be overwrited.<br>All other native Http request events supported</td>
				</tr>
			</tbody>
		</table><br><br>
		<h2>Store field rule properties</h2>
		<div><br>
			For complete esage and live examples see under <b>Stores</b>.
		<br><br><b>Key type TEXT</b></div><br>
		<pre><code class="json">  {
	"type": "text",
	"minlength": "3",
	"maxlength": "9",
	"pattern": "[a-z][A-Z]",
	"classList": ["form-control"],
	"filter": "true",
	"inject": "myInjectMethod",
	"change": "myDataChangedMethod"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>minlength</th><td><i>number</i></td><td>Min input length</td>
				</tr>
				<tr>
					<th>maxlength</th><td><i>number</i></td><td>Max input length</td>
				</tr>
				<tr>
					<th>pattern</th><td><i>regexp</i></td><td>Optional regular expression pattern for validate input field</td>
				</tr>
				<tr>
					<th>classList</th><td><i>array object</i></td><td>CSS class list for editable input type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
				<tr>
					<th>inject</th><td><i>string</i></td><td>Method to trigger while initialize input field<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
				<tr>
					<th>change</th><td><i>string</i></td><td>Method to trigger when field value changes<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Key type NUMBER</b></div><br>
		<pre><code class="json">  {
	"type": "number",
	"min": "3",
	"max": "9",
	"classList": ["form-control"],
	"filter": "true",
	"inject": "myInjectMethod",
	"change": "myDataChangedMethod"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>min</th><td><i>number</i></td><td>Min input number</td>
				</tr>
				<tr>
					<th>max</th><td><i>number</i></td><td>Max input number</td>
				</tr>
				<tr>
					<th>classList</th><td><i>array object</i></td><td>CSS class list for editable input type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
				<tr>
					<th>inject</th><td><i>string</i></td><td>Method to trigger while initialize input field<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
				<tr>
					<th>change</th><td><i>string</i></td><td>Method to trigger when field value changes<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Key type DATE</b></div><br>
		<pre><code class="json">  {
	"type": "date",
	"min": "2020-10-05",
	"max": "someOtherDateFieldDataKey",
	"format": "dd/mm/YYYY",
	"classList": ["form-control"],
	"filter": "true",
	"inject": "myInjectMethod",
	"change": "myDataChangedMethod"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>min</th><td><i>string</i></td><td>Min date, string ISO 8601 format 2020-10-05, or other date field key like "enddate"</td>
				</tr>
				<tr>
					<th>max</th><td><i>string</i></td><td>Max date, string ISO 8601 format 2020-10-05, or other date field key like "enddate"</td>
				</tr>
				<tr>
					<th>format</th><td><i>string</i></td><td>Date format, dd/mm/YYYY, d/m/YY and combinations of and any non alphanumerical delimiter allowed /-_., etc</td>
				</tr>
				<tr>
					<th>classList</th><td><i>array object</i></td><td>CSS class list for editable input type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
				<tr>
					<th>inject</th><td><i>string</i></td><td>Method to trigger while initialize input field<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
				<tr>
					<th>change</th><td><i>string</i></td><td>Method to trigger when field value changes<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Key type LIST</b></div><br>
		<pre><code class="json">  {
	"type": "list",
	"items": {
		"1": "&amp;#x2714;", // &#x2714;
		"2": "&amp;#x274C;" // &#x274C;
	},
	"classList": ["form-control"],
	"filter": "true",
	"inject": "myInjectMethod",
	"change": "myDataChangedMethod"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>items</th><td><i>object</i></td><td>Key value pair object for <b>select tag</b>, object key is option value and object value is option text. Use unicode for icons like in example above so the icons can be viewed inside <b>select tag</b></td>
				</tr>
				<tr>
					<th>classList</th><td><i>array object</i></td><td>CSS class list for editable input type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
				<tr>
					<th>inject</th><td><i>string</i></td><td>Method to trigger while initialize input field<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
				<tr>
					<th>change</th><td><i>string</i></td><td>Method to trigger when field value changes<br>The parameters passed are <b>(event, editableClassObject, rulesObject)</b></td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Key type CHECKBOX</b></div><br>
		<pre><code class="json">  {
	"type": "checkbox",
	"filter": "true"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
			</tbody>
		</table><br><br>
		<div><br><b>Key type PROGRESS BAR</b></div><br>
		<pre><code class="json">  {
	"type": "progressbar",
	"text": "true",
	"border": "false",
	"textcolor": "beige",
	"bgcolor": "beige",
	"percentbgcolor": "purple",
	"width": "100px",
	"classList": ["form-control"],
	"filter": "true"
  }
		</code></pre>
		<table cellspacing="0" cellpadding="0" class="table table-condensed table-striped">
			<thead>
				<tr>
					<th>Attribute name</th><th>Attribute value</th><th>Description</th>
				</tr>
			</thead>
			<tbody>
				<tr>
					<th>type</th><td><i>string</i></td><td>Field type</td>
				</tr>
				<tr>
					<th>text</th><td><i>boolean</i></td><td>Show or hide percentage text inside progress bar</td>
				</tr>
				<tr>
					<th>border</th><td><i>boolean</i></td><td>Show or hide progress bar border</td>
				</tr>
				<tr>
					<th>textcolor</th><td><i>string</i></td><td>Percentage text color, name <b>navy</b> or hexadecimal value <b>#336699</b></td>
				</tr>
				<tr>
					<th>bgcolor</th><td><i>string</i></td><td>Progress bar background color, name <b>navy</b> or hexadecimal value <b>#336699</b></td>
				</tr>
				<tr>
					<th>percentbgcolor</th><td><i>string</i></td><td>Percentage bar background color, name <b>navy</b> or hexadecimal value <b>#336699</b></td>
				</tr>
				<tr>
					<th>width</th><td><i>string</i></td><td>Progress bar total width defined in pixels or percent</td>
				</tr>
				<tr>
					<th>classList</th><td><i>array object</i></td><td>CSS class list for editable input type</td>
				</tr>
				<tr>
					<th>filter</th><td><i>boolean</i></td><td>Activate filters for column</td>
				</tr>
			</tbody>
		</table><br><br>