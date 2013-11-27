In this tutorial, we will create a basic spreadsheet application in the Script# HTML5 Application project.

### Prerequisites

* [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World)

***

###  Step 1: Create a new *HTML5 Application* Project
Create a new Script# HTML5 Application project called Spreadsheet following the steps 1-4 from the [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World) tutorial.

***

###  Step 2: Create a stylesheet

Let's add a new blank stylesheet to the project and call it **spreadsheet.html**. 

In the solution explorer, select the style sheet and set the "Copy to Output Directory" is set to "Copy Always" (just like we did for spreadsheet.html). This will ensure that the updated file is copied to the bin\debug folder every time we build the project.

###  Step 2: Modify spreadsheet.html

Now, let's add a reference to **spreadsheet.css** in the html head section:

    <link rel="stylesheet" type="text/css" href="spreadsheet.css"/>

Next, let's create a div element in the body which will be used as the container for the spreadsheet:

    <div id="spreadsheet">
    </div>`

***

###  Step 3: Create a new Script class called Sheet.cs

![scriptcs](https://f.cloud.github.com/assets/749084/1633364/1d213ca8-5787-11e3-867e-57f3e4e125b1.JPG)

Add a private field to reference the table that will represent the spreadsheet:

    private readonly TableElement _table;

Create a public constructor and initializes this table within it:

    public Sheet()
    {
        _table = (TableElement)Document.CreateElement("table");
    }
***

### Step 4: Modify Page.cs

First, let's add a reference to the Spreadsheet and HTML namespace:

    using System.Html;
    using Spreadsheet;

In the static constructor of *Page.cs*, let's create an instance of the Sheet class and assign the table that it generates as a child of the spreadsheet div element that we created in the HTML file.

    static Page()
    {
        Sheet sheet = new Sheet();
        Document.GetElementById<DivElement>("spreadsheet").AppendChild(sheet.Table);
    }

This creates the following code in Javascript:

    (function() {
        var sheet = new Sheet();
        document.getElementById('spreadsheet').appendChild(sheet.get_table());
    })();