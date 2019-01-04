This tutorial show how to build an Electron desktop application using Angular. We will use the Typescript language not only in Angular components, but also in the Electron part, which is normally written in Javascript.

Everything is done with Visual Studio Code from the command line, using the Angular CLI.

## Prerequisites
* Visual Studio Code
* Node.js
* Angular

## Create the Angular App

From a command-line window, scaffold a new Angular application using the Angular CLI:
```
ng new ng-electron
```
Open it as a VS Code folder:
```
code ng-electron
```

## Create the Electron app
_Note: for a full introduction about creating Electron apps, see [Electron - Quick Start](https://electronjs.org/docs/tutorial/quick-start)_ 

Open a VS Code terminal window and install the Electron package by running:
```
npm install --save-dev electron
```
As we will develop our Angular app in Typescript, we want to do the same for the Electron back-end.
Create then the `src\main.ts` file with this content:
```typescript
import { app, BrowserWindow } from "electron";
import * as path from "path";

let mainWindow: Electron.BrowserWindow;

function createWindow() {
  mainWindow = new BrowserWindow({
    height: 600,
    width: 800,
  });
  mainWindow.loadFile(path.join(__dirname, "../index.html"));
}
app.on("ready", createWindow);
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
Finally, edit the `package.json` file and change the following lines:
```node.js
{
...
  "main": "main.js",
  "scripts": {
     "start": "tsc && electron ./dist/main.js"
   }
...
}
```
## First run of the app
Once you've created your initial `main.ts`, `index.html`, `tsconfig.json` and `package.json` files, you can try your app by running:
```
npm start
```
from your application's directory.

This will first compile, using Typescript, your `main.ts` file into a `main.js` file in the `dist` folder. The Electron runtime will be then started, and it will open the `index.html` file in its embedded browser (an instance of the `BrowserWindow` object).

