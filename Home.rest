Requirements

First we have to install some staff to make it work.
Use Git Bash and navigate to your project directory.
Be sure you have the package.json file like bellow.

 `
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
`

Then write in Git Bash npm install. You shoud see node_modules folder installed in your project folder and ajvijs folder inside.

Webpack module configuration

Set webpack-config.js as bellow. Target proxy to where you have access to PHP or other backend scripts.

 `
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
`
Application root tree.

Configure your application root tree as bellow for best practice.
 `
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
`
Example writing component

Let start the journey with Hello AjviJS component.

For Webpack import html or other plain files use raw-loader or html-loader

tpl/hellotpl.html
 `
	<div>Hello AjviJS</div>
`
If import outside the Webpack enviorment we must use export default `` and the file extension must be .js

tpl/hellotpl.js
 `
	export default '<div>Hello AjviJS</div>'
`
src/hellocmp.js
 `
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
			//      template: `<div>Hello AjviJS</div>`
			//      ---
 
			super({
				template: hellotpl
			})	
		}
 
		// ...
 
	}
`
src/output.js
 `
	import {hellocmp} from './hellocmp.js'
 
	let myapp = new hellocmp
 
	myapp.init()
`
index.html
 `
	<!doctype html>
	<html>
	  <head>
	    <title>My app</title>
	    <script src="main.js"></script>
	  </head>
	  <body></body>
	</html>
`
Run application

Use Bash and navigate to Myapp folder and start application.
 `
	npm run start:dev`
If everything is Ok you can see Hello AjviJS on http://localhost:8080.
