This tutorial show how to build a web application using ASP.NET Core and Angular.

Everything is done with Visual Studio Code and the command line, using the Angular and the .NET Core CLI.

## Prerequisites
* Visual Studio Code
* Node.js
* .NET Core
* Angular CLI
* ["C# for Visual Studio Code"](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp) plugin (optional)

## Create the project
Scaffold the ASP.NET Core project with the .NET CLI:
```
dotnet new webapi -o HelloApp
```
open the folder with VS Code:
```
code HelloApp
```
VS Code will prompt to install missing assets to build the application, answer "yes".

## Static Files Support
The first thing that we will do is adding static files support: this will permit the web app to serve the Angular front-end. 

The `StaticFiles` package enables us to configure our server to serve static files from a specific directory, `/wwwroot` by default.

Open a terminal window in Visual Studio Code and run this command:
```
dotnet add package Microsoft.AspNetCore.StaticFiles --version 2.1.1
```
We need to tell ASP.NET Core to look for the Angular app when the requested URL is not those of an API.

Open the Startup.cs file, and replace everything in the `Configure(…)` method with the following:
```c#
app.Use(async (context, next) => {
   await next();
   if  (
          context.Response.StatusCode == 404 &&
          !Path.HasExtension(context.Request.Path.Value) &&
          !context.Request.Path.Value.StartsWith("/api/")
       ) 
   {
      context.Request.Path = "/index.html";
      await next();
   }
});
app.UseMvcWithDefaultRoute();
app.UseDefaultFiles();
app.UseStaticFiles();
```
## Create a controller

In the Controllers folder add a file named HelloController.cs with the following content:
```c#
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;

namespace MyApp.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class HelloController : ControllerBase
    {
        [HttpGet]
        public IEnumerable<string> Get() 
        {
            return new string[] { "Hello", "World" };
        }    
    }
}
```
## Create the Angular App

Open a terminal/command prompt in VS Code, and scaffold a new Angular application
```
ng new my-app --skip-install
```
This will scaffold the Angular app without automatically installing the dependencies.

Move the files of the `my-app` folder to the root of the project, and remove the empty folder.

Install the Angular application’s dependencies
```
npm install
```

Enable HTTP and Form Binding: open your `src/app/app.module.ts` file and import the `FormsModule` and `HttpModule`
```ts
...
import { FormsModule } from '@angular/forms';
import { HttpModule } from '@angular/http';
...
imports: [
...
    FormsModule,
    HttpModule
]
...
```
When the Angular-CLI to builds the application, it will now output the assets to the `/wwwroot` directory — the same directory we configured ASP.NET Core to serve static files from. Open the `.angular-cli.json` file and set the out dir:
```
...
      "outDir": "wwwroot",
...
```
Call the our server’s API from the Angular app. Open the src/app/app.component.ts file and update it to:
```ts
...
import { Component, OnInit } from '@angular/core';
import { Http } from '@angular/http'
...
export class AppComponent implements OnInit {
   constructor(private _httpService: Http) { }
   apiValues: string[] = [];
   ngOnInit() {
      this._httpService.get('/api/hello').subscribe(values => {
         this.apiValues = values.json() as string[];
      });
   }
}
...
```
When Angular is running on the server, it will make a GET request to the ValuesController we created and return a string array.

Next, open the src/app/app.component.html file and update it to:
```html
<h1>Application says what?</h1>
<ul>
   <li *ngFor="let value of apiValues">{{value}}</li>
</ul>
```
The `*ngFor` loop will iterate over each value of the apiValues array and output each one into a list item.
## Build and Run the Web Application
Finally we can build and run our application

Build the Angular application
```
ng build
```
Run the application
```
dotnet run
```
Opne the browser and navigate to `http://localhost:5000` to see the result.