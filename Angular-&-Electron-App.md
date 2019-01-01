This tutorial show how to build an Electron desktop application using Angular.

Everything is done with Visual Studio Code from the command line, using the Angular CLI.

## Prerequisites
* Visual Studio Code
* Node.js
* Angular

## Create the Electron app
_Note: for a full introduction about creating Electron apps, see [Electron - Quick Start](https://electronjs.org/docs/tutorial/quick-start)_ 

Create a folder for your application, i.e. `ng-electron` and initialize it as a Node.js application by running:
```
npm init
```
Edit the `package.json` file and change the following lines:
```node.js
{
...
  "main": "main.js",
  "scripts": {
     "start": "electron ."
   }
...
}
```
Install then the Electron package by running:
```
npm install --save-dev electron
```
Create then the `main.js` file with this content:
```javascript
const { app, BrowserWindow } = require('electron')

function createWindow () {
  win = new BrowserWindow({ width: 800, height: 600 })
  win.loadFile('index.html')
}

app.on('ready', createWindow)
```
And the `index.html` file with this content:
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```
## First run of the app
Once you've created your initial `main.js`, `index.html`, and `package.json` files, you can try your app by running:
```
npm start
```
from your application's directory. 