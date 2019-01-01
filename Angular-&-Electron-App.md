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
  "main": "main.js"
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