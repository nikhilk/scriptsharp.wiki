In this tutorial, we will get started with a new Script# HTML5 Application project and continue working towards building a basic spreadsheet application.

### Prerequisites

* [Using the development branch](https://github.com/nikhilk/scriptsharp/wiki/Using-the-development-branch)
* Understanding of the [AMD Pattern] (http://requirejs.org/docs/whyamd.html)
* Familiarity with [RequireJS] (http://www.requirejs.org/)

***

###  Step 1: Create a new *HTML5 Application* Project and call it Spreadsheet

![newspreadsheetproject](https://f.cloud.github.com/assets/749084/1609981/1885e118-5565-11e3-8ecb-31ce8e80806d.JPG)

***

###  Step 2: Take a look at the project files under Solution Explorer

![solutionexplorer](https://f.cloud.github.com/assets/749084/1610010/956ef4a2-5566-11e3-9488-c1f8ed8231f2.JPG)

1. **AssemblyInfo.cs** contains assembly level information for the C# DLL that's generated when the project is built. In our project, the file name will be called Spreadsheet.DLL. In addition, it also defines a script template which will be used for the generated file.

2. **FxCop.ruleset** contains code analysis rules. Generally, you can ignore this file.

3. **Script.Web** is a reference to the Script# HTML Library. You can explore the available API's explosed by that library by double clicking that reference and viewing it in the Object Browser.

![objectbrowser](https://f.cloud.github.com/assets/749084/1610046/ec99dc1e-5567-11e3-8111-3be23f904fcc.JPG)

4. **packages.config** contains package references. You will not need to modify this file. It is automatically updated as you add or remove references. In addition, Nuget will use this file to automatically download project references.

5. **Page.cs** is a static class with a static constructor that gets executed when the resulting Javascript file is loaded. 

***

###  Step 3: Create an HTML file

Create a static HTML file called **Spreadsheet.html** and set its "Copy to Output Directory property" as "Copy Always":

![copyalways](https://f.cloud.github.com/assets/749084/1610110/ebdef040-556a-11e3-961a-06c54936468c.JPG)

***

### Step 4: Add script references

Let's wire up our Spreadsheet.js file along with its dependencies by adding the following script tags to the head section of Spreadsheet.html:

    <script src="http://requirejs.org/docs/release/2.1.9/comments/require.js"></script>
    <script src="ss.js"></script>
    <script src="Spreadsheet.js"></script>

* **require.js** is an Javascript File and Module Loader that will allow us to load modules defined using the AMD pattern.

* **ss.js** is short for ScriptSharp.js. It provides us with some utility functions so we can potentially continue to think in C#. For example, Script# allows us to use Queues, but Javascript doesn't have a concept of queues. This Queue functionality is implemented in ss.js and the API is exposed via mscorlib.

* **spreadsheet.js** is the Script# compiler generated Javascript file that contains our code

***

###  Step 5: Modify Spreadsheet.html

Add the following code in the body section to create a button with an id="sayHello":

    <button id="sayHello">Say Hello!</button>

***

###  Step 4: Modify Page.cs

So far we have an HTML page with a button and a few Javascript files referenced in that HTML page. However, there's nothing interesting happening yet. So, let's add an event listener to the button and make it popup an alert box on click:

Let's add the following code to the static constructor in Page.cs:

        Document.GetElementById("sayHello").AddEventListener("click", delegate(ElementEvent @event) {
            Window.Alert("Hello World...");
        }, false);

Now, build the application and look inside the bin\Debug folder:

![bindebug](https://f.cloud.github.com/assets/749084/1610065/2383c0c2-5569-11e3-9709-c037f4b4b8b5.JPG)

You will notice that there's a file called Spreadsheet.js. Let's open this file and take a look at it:

![spreadsheetjs](https://f.cloud.github.com/assets/749084/1610167/c6182e26-556f-11e3-8da7-1c7fce469a06.JPG)

Notice that the C# code in Page.cs was translated to:

    document.getElementById('sayHello').addEventListener('click', function(eevent) {
        alert('Hello World...');
    }, false);

***

### Step 6: Run Spreadsheet.html

Double click on **bin\Debug\Spreadsheet.html** to open it in a web browser. You should see a button. When you click it, it should display an alert. If you don't see the alert, you should look at the debugger's console for errors. The process of debugging script# projects entails debugging the generated HTML/Javascript file in the browser.
