This tutorial show how to build an Electron desktop application using Angular. We will use the Typescript language not only in Angular components, but also in the Electron part, which is normally written in Javascript.

Everything is done with Visual Studio Code from the command line, using the Angular CLI.

## Prerequisites
* Visual Studio Code
* Node.js
* Angular

## Create the Electron app
_Note: for a full introduction about creating Electron apps, see [Electron - Quick Start](https://electronjs.org/docs/tutorial/quick-start)_ 

Create a folder for your application, i.e. `ng-electron` and open it as a VS Code folder:
```
code ng-electron
```
Open a terminal window and initialize the project as a Node.js application by running:
```
npm init
```
As we will develop our Angular app in Typescript, we want to do the same for the Electron back-end: we configure then the Typerscript compiler for the application:
```
tsc --init
```
This will create a predefined `tsconfig.json` file, that we will edit and change in this way:
```node.js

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