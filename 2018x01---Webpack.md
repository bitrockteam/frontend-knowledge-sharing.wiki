Install minimal setup (Webpack + a live development webserver and a plugin to generate HTML file):

```bash
yarn add webpack webpack-cli webpack-dev-server html-webpack-plugin --dev
```

following this structure:

```
-/src/index.js
-/src/assets/index.html
webpack.config.js
package.json
```

you can configure Webpack via the `webpack.config.js` file to bundle Javascript files in the source folder to a `/dist` folder and generate dinamically an HTML file from a template:

```javascript
/* webpack.config.js */

// importing Node's path utility, the Webpack HTML plugin and the package.json
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const pkg = require('./package.json');

// all of Webpack configuration must be wrapped in here
module.exports = {
  // source(s) of the dependency tree bundling
  entry: {
    main: './src/index.js'
  },
  // the ouput file(s), you can use a few variables to have dynamic filenames
  output: {
    path: path.join(__dirname, './dist'),
    filename: '[name].js',
  },

  mode: 'development',  // you can choose between 'development' and 'production'
  devtool: 'source-map',  // create source map file for dev tools
  
  plugins: [
    // configuring the HTML plugin with a source template and a custom title
    new HtmlWebpackPlugin({
      title: pkg.name,
      template: './src/assets/index.html'
    })
  ],

  // configuration for the live development server
  devServer: {
    contentBase: path.join(__dirname, 'dist'),
    watchContentBase: true,
    watchOptions: {
      poll: true
    },
    compress: true,
    port: 4000,
    host: 'localhost',
    hot: true,
    inline: true
  }
}
```

to learn more about Webpack's config file check [the official documentation](https://webpack.js.org/configuration/).

A simple `.html` file template can be:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">

  <title><%= htmlWebpackPlugin.options.title %></title>
</head>
<body>

  <h1><%= htmlWebpackPlugin.options.title %></h1>
  
</body>
</html>
```

Now you can run Webpack with the development server to edit the `.js` files and see real time changes with the command:

```bash
npx webpack-dev-server --hot
```

The dev server will not generate files on the disk, since they will only temporary exists in the server cache for development purpose, when you need to create the real deployable files you can just run Webpack without the dev server:

```bash
npx webpack
```

you will find the static files in the `./dist` folder specified in the configuration file.
Both the Webpack and the dev server commands can be defined as NPM scripts to execute them more quickly in the future, like this example:

```
// package.json
"scripts": {
  "dev": "webpack-dev-server --hot",
  "build: "webpack"
}

// bash
yarn dev
yarn build
```

 