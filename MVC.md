Bellow is the example on how to create a simple MVC controller class.
For live example check the link bellow
https://codesandbox.io/s/ajvijs-simple-mvc-example-xu5o2

The example bellow is simplemvc.js control
```javascript
import { ajvi } from "ajvijs/abstract.js";
// import some json data in format [{id:1,text:'a'},{id:2,text:'b'}] 
import listdata from "./../mocks/listdata.json";

export class list extends ajvi {
  constructor() {
    super();
    this.View(this.Tag("ul").Style({ "list-style-type": "none" }), {
      name: "mylist",
      store: "listData",
      then: "listItems"
    });
    return this.mylist;
  }

  listData(store) {
    store.fillData(listdata);
  }

  listItems() {
    this.mylist.Store().fill.forEach((item) =>
      this.Tag("li")
        .Id(item.id)
        .Html(item.text)
        .Style({
          cursor: "pointer",
          color: "navy"
        })
        .SetEvent("click", this.onClick)
        .At(this.mylist)
    );
  }

  onClick(scope, element, event) {
    console.log(
      `${element.Id()} ${element.Html()}`,
      scope.mylist.Store(),
      event
    );
    element
      .Style({
        color: "green",
        cursor: "default"
      })
      .UnsetEvent("click");
  }
}
```

Then we import and instantiate simplemvc.js like
```javascript
import { simplemvc} from './simplemvc.js'

let output = new simplemvc

output.At('root')
˛˛˛`