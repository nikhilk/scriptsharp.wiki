In this tutorial, we will build a basic spreadsheet application in HTML5.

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

1. AssemblyInfo.cs contains assembly level information for the C# DLL that's generated when the project is built. In our project, the file name will be called Spreadsheet.DLL. In addition, it also defines a script template which will be used for the generated file.

2. FxCop.ruleset contains code analysis rules. You can ignore it for now.

3. Script.Web is a reference to the Script# HTML Library. You can explore the available API's explosed by that library by double clicking that reference and viewing it in the Object Browser.

![objectbrowser](https://f.cloud.github.com/assets/749084/1610046/ec99dc1e-5567-11e3-8111-3be23f904fcc.JPG)

