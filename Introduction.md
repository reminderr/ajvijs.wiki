<h2>Introduction</h2>
		<div><br><b>Requirements</b><br><br>First we have to install some staff to make it work.<br>Use Git Bash and navigate to your project directory.<br>Be sure you have the <b>package.json</b> file like bellow.<br><br></div>
		<pre><code class="json">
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
		</code></pre><br><br>Then write in Git Bash <b>npm install</b>. You shoud see node_modules folder installed in your project folder and <b>ajvijs</b> folder inside.
		<div><br><b>Webpack module configuration</b><br><br>Set <b>webpack-config.js</b> as bellow. Target <b>proxy</b> to where you have access to PHP or other backend scripts.</div>
		<br>
		<pre><code class="json">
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
		</code></pre>
		<div><br><b>Application root tree.</b><br><br>Configure your application root tree as bellow for best practice.</div>
		<pre><code class="txt">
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
	    </code></pre>
		<div><br><b>Example writing component</b><br><br>Let start the journey with Hello AjviJS component.<br><br>
			For Webpack import html or other plain files use raw-loader or html-loader<br><br>tpl/hellotpl.html</div>
		<pre><code class="html">
	&lt;div&gt;Hello AjviJS&lt;/div&gt;
		</code></pre><br>If import outside the Webpack enviorment we must use <b>export default ``</b> and the file extension must be <b>.js</b>
		<br><br>tpl/hellotpl.js</div>
		<pre><code class="html">
	export default `
		&lt;div&gt;Hello AjviJS&lt;/div&gt;
	`
		</code></pre>
		<div><br>src/hellocmp.js</div>
		<pre><code class="javascript">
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
		</code></pre>
		<div><br>src/output.js</div>
		<pre><code class="javascript">
	import {hellocmp} from './hellocmp.js'

	let myapp = new hellocmp

	myapp.init()
		</code></pre>
		<div><br>index.html</div>
		<pre><code class="javascript">
	&lt;!doctype html&gt;
	&lt;html&gt;
	  &lt;head&gt;
	    &lt;title>My app&lt;/title&gt;
	    &lt;script src="main.js"&gt;&lt;/script&gt;
	  &lt;/head&gt;
	  &lt;body&gt;&lt;/body&gt;
	&lt;/html&gt;
		</code></pre>
		<div><br><b>Run application</b><br><br>Use Bash and navigate to Myapp folder and start application.</div>
		<pre><code class="bash">
	npm run start:dev
		</code></pre>
		<div><b>If everything is Ok you can see Hello AjviJS on http://localhost:8080.</b></div><br><br>
