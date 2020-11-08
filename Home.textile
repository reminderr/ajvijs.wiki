Welcome to the AjviJS wiki!

<h2>Installation</h2>
		<div><br><b>Requirements</b><br><br>First we have to install some staff to make it work.<br>Use Git Bash and navigate to your project directory.<br>Be sure you have the <b>package.json</b> file like bellow.<br><br></div>
```json
{
  "name": "myapp",
  "version": "1.0.0",
  "description": "My new project",
  "main": "index.js",
  "scripts": {
    "start:dev": "webpack-dev-server"
  },
  "author": "John Wayne",
  "license": "ISC",
  "dependencies": {
    "ajvijs": "^1.0.0",
    "file-loader": "^6.1.0",
    "raw-loader": "^4.0.1",
    "webpack": "^4.44.1",
    "webpack-cli": "^3.3.12",
    "webpack-dev-server": "^3.11.0"
  }
}
```
<br><br>Then write in Git Bash <b>npm install</b>. You shoud see node_modules folder installed in your project folder and <b>ajvijs</b> folder inside.
		<div><br><b>Webpack module configuration</b><br><br>Set <b>webpack-config.js</b> as bellow. Target <b>proxy</b> to where you have access to PHP or other backend scripts.</div>
		<br>
```javascript
module.exports = {
  entry: "./src/index.js",
  module: {
    rules: [
      {
        test: /\.(txt|html|css|scss)$/i,
        use: 'raw-loader',
      },{
         test: /\.(png|svg|jpg|gif)$/,
         use: [
           'file-loader',
         ],
       }
    ],
  },
  devServer: {
       proxy: {
          '*': {
            target: 'http://localhost/',
            secure: false
          }
      }
  },
  output: {
    publicPath: '/',
  },
};
```
		<div><br><b>Application root tree.</b><br><br>Configure your application root tree as bellow for best practice.</div>
```
	Myapp
	  |-src
	    |-output.js
	    |-hellocmp.js
	  |-tpl
	    |-hellotpl.html
	  |-css
	  |-node_modules
	  |-assets
	  index.html
	  webpack-config.js
	  package.json
	  ...
```
		<div><br><b>Example writing component</b><br><br>Let start the journey with Hello AjviJS component.<br><br>
			For Webpack import html or other plain files use raw-loader or html-loader<br><br>tpl/hellotpl.html</div>
```html
	<div>Hello AjviJS</div>
```
<br>If import outside the Webpack enviorment we must use <b>export default ``</b> and the file extension must be <b>.js</b>
		<br><br>tpl/hellotpl.js</div>
```javascript
	export default `
		<div>Hello AjviJS</div>
	`
```
		<div><br>src/hellocmp.js</div>
```javascript
// Required import for component class extension.
import {elements} from 'ajvijs/abstract.js'
// Optional template import. Note there are no brackets when importing markup templates.
// Note that for template imports we need the raw-loader in Webpack enviorment
import hellotpl from './../tpl/hellotpl.html'
// For template imports outside Webpack enviorment file extension must be .js
import hellotpl from './../tpl/hellotpl.js'

	export class hellocmp extends ajvi {

		constructor() {
			// Call super constructor and register template for the component.
			// Markup templates can also be registered as string literal like:
			//      ...
			//      template: `&lt;div&gt;Hello AjviJS&lt;/div&gt;`
			//      ---

			super({
				template: hellotpl
			})	
		}

		// ...

	}
```
		<div><br>src/output.js</div>
```javascript
import {hellocmp} from './hellocmp.js'

	let myapp = new hellocmp

	myapp.init()
```
		<div><br>index.html</div>
```html
	<!doctype html>
	<html>
	  <head>
	    <title>My app</title>
	    <script src="main.js"></script>
	  </head>
	 <body></body>
	</html>
```
		<div><br><b>Run application</b><br><br>Use Bash and navigate to Myapp folder and start application.</div>
```bash
	npm run start:dev
```
		<div><b>If everything is Ok you can see Hello AjviJS on http://localhost:8080.</b></div><br><br>


