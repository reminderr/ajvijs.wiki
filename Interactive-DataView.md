Check the link for live example of interactive DataView implemented in React
https://codesandbox.io/s/ajvijs-react-dataview-gtgw9

This example shows how to manipulate data by editing cells on dblclick, pagination, add or delete rows and save action.
For save action check immediate console to see posted data.

There are two ways how to implement AjviJS DataView.
The first way is programmatically like:

```javascript
this.DataView({
    name: 'myview',
    output: 'table',
    store: 'cowboysview',
    autoload: true,
    paginate: 4,
    editable: true,
    linenumber: true,
    classList: ['table', 'table-condensed', 'table-striped'],
    header: ['Cowboy', 'Birth', 'Country', 'Sheriff', 'Wanted', 'Start duty', 'End duty', 'Arrested', 'Allies', 'Riding'],
    footer: ['Cowboy', 'Birth', 'Country', 'Sheriff', 'Wanted', 'Start duty', 'End duty', 'Arrested', 'Allies', 'Riding'],
    actions: ['add', 'save', 'delete'],
    datakey: ['cowboy', 'birth', 'country', 'sheriff', 'wanted', 'startduty', 'endduty', 'arrested', 'allies', 'riding']
})

this.myview.view.At('tagname/id/DOMElement')
```

with store method defined as property value for above example.

```javascript
cowboysview(store) {
	store.fill = {
		url: 'mocks/cowboysview.json',
		response: 'json'
	}
	store.save = {
		url: 'mocks/cowboys.json',
		response: 'json'
	}
	store.delete = {
		url: 'mocks/cowboys.json',
		response: 'json',
		approved: this.deleteCheck
	}
}

deleteCheck(element, event) {		
	return confirm('Do ou really want delete this row?')
}

// register column rules [optional] if you need to cast data. The method name format is 'storeName'ColumnRules
cowboysviewColumnRules(hub) {
	hub(cowboysEditableRules)
}
```
The full code of first example:
```javascript
import {ajvi} from 'ajvijsmvc/abstract.js'
import cowboysEditableRules from './../mocks/cowboysrules.json'

export class dataview extends ajvi { 

	constructor() {
            super()

	    this.DataView({
                name: 'myview',
                output: 'table',
                store: 'cowboysview',
                autoload: true,
                paginate: 4,
                editable: true,
                linenumber: true,
                classList: ['table', 'table-condensed', 'table-striped'],
                header: ['Cowboy', 'Birth', 'Country', 'Sheriff', 'Wanted', 'Start duty', 'End duty', 'Arrested', 'Allies', 'Riding'],
                footer: ['Cowboy', 'Birth', 'Country', 'Sheriff', 'Wanted', 'Start duty', 'End duty', 'Arrested', 'Allies', 'Riding'],
                actions: ['add', 'save', 'delete'],
                datakey: ['cowboy', 'birth', 'country', 'sheriff', 'wanted', 'startduty', 'endduty', 'arrested', 'allies', 'riding']
           })

           this.myview.view.At('tagname/id/DOMElement')
           
        }

        cowboysview(store) {
		store.fill = {
			url: 'mocks/cowboysview.json',
			response: 'json'
		}
		store.save = {
			url: 'mocks/cowboys.json',
			response: 'json'
		}
		store.delete = {
			url: 'mocks/cowboys.json',
			response: 'json',
			approved: this.deleteCheck
		}
	}

	deleteCheck(element, event) {		
		return confirm('Do ou really want delete this row?')
	}

	// register column rules [optional] if you need to cast data
	cowboysviewColumnRules(hub) {
		hub(cowboysEditableRules)
	}
}
```

and the second way is by defining view in template and save template as <b>dataview_tpl.html</b>. 
The <b>autoload</b> attribute is mandatory for the bellow example. Note attribute definitions without values as DataView properties!

```html
<table class="table table-condensed table-striped" store="cowboysview" paginate="4" editable autoload linenumber>
	<thead>
		<tr>
			<th>Cowboy</th>
			<th>Birth</th>
			<th>Country</th>
			<th>Sheriff</th>
			<th>Wanted</th>
			<th>Start duty</th>
			<th>End duty</th>
			<th>Arrested</th>
			<th>Indian allies</th>
			<th>Riding</th>
			<th>
				<div class="btn-group" role="group">
					<button class="btn btn-outline-success btn-sm" cowboysview="add">Add</button> 
					<button class="btn btn-outline-primary btn-sm" cowboysview="save">Save</button>
				</div>
			</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>{{cowboy}}</td>
			<td>{{birth}}</td>
			<td>{{country}}</td>
			<td>{{sheriff}}</td>
			<td>{{wanted}}</td>
			<td>{{startduty}}</td>
			<td>{{endduty}}</td>
			<td>{{arrested}}</td>
			<td>{{allies}}</td>
			<td>{{riding}}</td>
			<td><button class="btn btn-outline-warning btn-sm btn-block" cowboysview="delete">Delete</button></td>
		</tr>
	</tbody>
	<tfoot>
		<tr>
			<th colspan="11">
				<div class="btn-group" role="group">
					<button class="btn btn-outline-success btn-sm" cowboysview="first"><<</button> 
					<button class="btn btn-outline-primary btn-sm" cowboysview="prev"><</button>
					<input type="text" class="form-control" style="width: 60px; text-align: center;" cowboysview="page">
					<button class="btn btn-outline-primary btn-sm" cowboysview="next">></button> 
					<button class="btn btn-outline-success btn-sm" cowboysview="last">>></button>
				</div>
			</th>
		</tr>
	</tfoot>
</table>
```

the store method name as above example.

The full code of second example:


```javascript
import {ajvi} from 'ajvijsmvc/abstract.js'
import dataview_tpl from './../tpl/dataview_tpl.html'

export class dataview extends ajvi { 

	constructor() {
	    super({
		template: dataview_tpl
	    })	
        }

        cowboysview(store) {
		store.fill = {
			url: 'mocks/cowboysview.json',
			response: 'json'
		}
		store.save = {
			url: 'mocks/cowboys.json',
			response: 'json'
		}
		store.delete = {
			url: 'mocks/cowboys.json',
			response: 'json',
			approved: this.deleteCheck
		}
	}

	deleteCheck(element, event) {		
		return confirm('Do ou really want delete this row?')
	}

	// register column rules [optional] if you need to cast data
	cowboysviewColumnRules(hub) {
		hub(cowboysEditableRules)
	}

}

Then we import and instantiate dataview .js like
```javascript
import { dataview } from './dataview .js'

new dataview ().init()
```
```
Example of DataView rules for data casting.
```json
{
	"unique": "id",
	"rules": {
		"cowboy" : {
			"type": "text",
			"minlength": "3",
			"maxlength": "9",
			"pattern": "[a-z][A-Z]",
			"classList": ["form-control"],
			"filter": "true"
		},
		"birth": {
			"type": "time",
			"format": "HH:ii:ss",
			"classList": ["form-control"],
			"filter": "true"
		},
		"country": {
			"type": "text",
			"minlength": "3",
			"maxlength": "9",
			"pattern": "[a-z]",
			"classList": ["form-control"],
			"filter": "true"
		},
		"sheriff": {
			"type": "list",
			"items": {
				"1": "&#x2714;", 
				"2": "&#x274C;"
			},
			"classList": ["custom-select"],
			"inject": "buildSelect",
			"filter": "true"
		},
		"wanted": {
			"type": "checkbox",
			"filter": "true"
		},
		"startduty": {
			"type": "datetime",
			"min": "1977-09-01",
			"max": "endduty",
			"format": "dd/mm/YYYY",
			"classList": ["form-control"],
			"filter": "true"
		},
		"endduty": {
			"type": "date",
			"min": "1977-09-01",
			"max": "startduty",
			"format": "dd/mm/YYYY",
			"classList": ["form-control"],
			"filter": "true"
		},
		"arrested": {
			"type": "number",
			"min": "1",
			"max": "6000",
			"classList": ["form-control"],
			"filter": "true"
		},
		"allies": {
			"type": "text",
			"minlength": "3",
			"maxlength": "10",
			"pattern": "[a-z][A-Z]",
			"classList": ["form-control"],
			"filter": "true"
		},
		"riding": {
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
	}
}


```


