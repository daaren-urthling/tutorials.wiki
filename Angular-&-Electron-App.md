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
Create then the `src\app.ts` file with this content:
```typescript
import { app, BrowserWindow } from "electron";
import * as path from "path";
import * as url from "url";

let mainWindow: Electron.BrowserWindow;

function createWindow() {
    mainWindow = new BrowserWindow({
        height: 600,
        width: 800,
    });
    mainWindow.loadURL(url.format({
        pathname: path.join(__dirname, "index.html"),
        protocol: 'file:',
        slashes: true
    }));
}
app.on("ready", createWindow);
```
Adjust the `angular-cli.json` file to change the output directory for the Angular build:
```node.js
...
"architect": {
  "build": {
...
     "options": {
        "outputPath": "dist",
...
```
Finally, edit the `package.json` file and change the following lines:
```node.js
{
...
  "main": "dist/app.js",
  "scripts": {
     "start": "ng build --base-href ./ && tsc src/app.ts --outdir dist --sourcemap --typeRoots nodemodules/@types --moduleResolution node && electron ."
   }
...
}
```
## First run of the app
You can try your app by running:
```
npm start
```
from your application's directory.

This will first build the Angular app, then, using Typescript, will compile your `app.ts` file into an `app.js` file in the `dist` folder. The Electron runtime will be then started, and it will open the `index.html` file in its embedded browser (an instance of the `BrowserWindow` object).

## Installing further tools
To better interact with Electron from Angular, install `ngx-electron` module:
```
npm i ngx-electron --save
```
