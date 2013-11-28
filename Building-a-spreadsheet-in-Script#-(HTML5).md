Building large scale applications in Javascript like [Microsoft Excel](http://office.microsoft.com/en-us/excel/) can get tedious when it involves complex logic and data types. Using Script# to write such applications allows us to leverage the productivity of C#, Visual Studio IDE and related tools like ReSharper. In this tutorial, we will create a basic spreadsheet application in Script# using the HTML5 Application project.

### Prerequisites

* [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World)

***

###  Step 1: Create a new *HTML5 Application* Project
Create a new Script# HTML5 Application project called Spreadsheet following the steps 1-4 from the [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World) tutorial.

***

###  Step 2: Create a stylesheet

Add a new stylesheet to the project and call it **spreadsheet.css**. We will add styling rules for our project in this file as needed. 

Once you create the file, go to solution explorer and select **spreadsheet.css**. Then go the the properties window (F4) and set the option for "Copy to Output Directory" to "Copy Always" (just like we did for spreadsheet.html). This will ensure that the updated file is copied to the bin\debug folder every time we build the project.

###  Step 2: Modify spreadsheet.html

Now, add a reference to **spreadsheet.css** in the html's head section:

    <link rel="stylesheet" type="text/css" href="spreadsheet.css"/>

Next, create a div element in the body which will be used as the container for the spreadsheet:

    <div id="spreadsheet">
    </div>`

We're done with modifying the html file for the rest of the tutorial. All our logic to generate and control the spreadsheet will be written in Script#.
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

### Step 4: Modify Page.cs, add a reference to the Spreadsheet project and HTML namespace:

    using System.Html;
    using Spreadsheet;

In the static constructor of *Page.cs*, create an instance of the Sheet class and assign the table that it generates as a child of the spreadsheet div element that we created in the HTML file.

    static Page()
    {
        Sheet sheet = new Sheet();
        Document.GetElementById<DivElement>("spreadsheet").AppendChild(sheet.Table);
    }

FYI, here's what that code is translated into in Javascript:

    (function() {
        var sheet = new Sheet();
        document.getElementById('spreadsheet').appendChild(sheet.get_table());
    })();

Feel free to checkout the generated javascript code in spreadsheet.js as we proceed. It's a fantastic way to brush up on Javascript if you need to. We're now done modifying Page.cs for the rest of the tutorial. The rest of our logic will be placed in **sheet.cs** and style related changes in **spreadsheet.css**. Let's go to the bin\debug folder and run our application by double clicking **spreadsheet.html** and look at the debugger console to ensure there are no errors. If everything is good so far, let's proceed with the fun stuff!!

