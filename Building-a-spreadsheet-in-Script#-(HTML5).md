Building large scale applications in Javascript like [Microsoft Excel](http://office.microsoft.com/en-us/excel/) can get tedious when it involves complex logic and data types. Using Script# to write such applications allows us to leverage the productivity of C#, Visual Studio IDE and related tools like ReSharper. In this tutorial, we will create a basic spreadsheet application in the Script# HTML5 Application project.

### Prerequisites

* [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World)

***

###  Step 1: Create a new *HTML5 Application* Project
Create a new Script# HTML5 Application project called Spreadsheet following the steps 1-4 from the [Hello World](https://github.com/nikhilk/scriptsharp/wiki/Creating-your-first-HTML5-Application:-Hello-World) tutorial.

***

###  Step 2: Create a stylesheet

Add a new stylesheet to the project and call it **spreadsheet.css**. We will add styling rules for our project in this file as needed. 

Once you create the file, go to solution explorer and select **spreadsheet.css**. Then go the the properties window (F4) and set the option for "Copy to Output Directory" to "Copy Always" (just like we did for spreadsheet.html). This will ensure that the updated file is copied to the bin\debug folder every time we build the project.

***

###  Step 3: Modify spreadsheet.html

Now, add a reference to **spreadsheet.css** in the html's head section:

    <link rel="stylesheet" type="text/css" href="spreadsheet.css"/>

Next, create a div element in the body which will be used as the container for the spreadsheet:

    <div id="spreadsheet">
    </div>

We're done with modifying the html file for the rest of the tutorial. All our logic to generate and control the spreadsheet will be written in Script#.

***

###  Step 4: Create a new Script class called Sheet.cs

![scriptcs](https://f.cloud.github.com/assets/749084/1633364/1d213ca8-5787-11e3-867e-57f3e4e125b1.JPG)

Add a private field to reference the table that will represent the spreadsheet:

    private readonly TableElement _table;    // Table element that will contain the spreadsheet

Create a public constructor and initializes the table in it:

    /// <summary>
    /// Spreadsheet Constructor
    /// </summary>
    public Sheet()
    {
        // Create a Table Element in memory
        _table = (TableElement)Document.CreateElement("table");
    }

Next, let's add a method to render the table in the HTML:

    /// <summary>
    /// This function renders the spreadsheet in an HTML element
    /// </summary>
    /// <param name="divName">Name of a container div to create the spreadsheet in</param>
    public void Render(string divName)
    {
        // Get a reference to the Div Element and add the table as its child element
        Document.GetElementById<DivElement>(divName).AppendChild(_table);
    }

***

### Step 5: Modify Page.cs, add a reference to the Spreadsheet project:

    using Spreadsheet;

In the static constructor of *Page.cs*, create an instance of the Sheet class and assign the table that it generates as a child of the spreadsheet div element that we created in the HTML file.

    static Page()
    {
        // Create a new instance of the spreadsheet
        Sheet sheet = new Sheet();

        // Render the spreadsheet in the "spreadsheet" div element of the html file    
        sheet.Render("spreadsheet");
    }

FYI, here's what that code is translated into in Javascript:

    (function() {
        var sheet = new Sheet();
        sheet.render('spreadsheet');
    })();

Notice that comments are not part of the output and this is the unminified version of the output file. As we proceed with the tutorial, feel free to view the generated javascript code in spreadsheet.js. It's a nice way to brush up on Javascript if you are a bit rusty. 

Now we're done modifying Page.cs for the rest of this tutorial. The remaining logic will be placed in **sheet.cs** and the related style rules will be placed in **spreadsheet.css**. 

Next, go to the **bin\debug** folder and run the application by double clicking **spreadsheet.html**. Ensure that there are no errors in the the console debugger and if everything looks good let's proceed with the fun stuff!!!

***

### Step 6: Creating column headers

Add a method called **RenderColumnHeaders()**:

    // Render Column Headers
    private void RenderColumnHeaders()
    {
        // Create an instance of a table row element in memory
        TableRowElement header = _table.InsertRow();

        // Add a cell to the header row
        header.InsertCell(0);

        // Create 26 Column Headers and name them with the letters of the English Alphabets
        // Iterating through the ASCII indexes for A-Z
        for (int i = 65; i < 91; i++)
        {
            // Create a cell element in the header row starting at index 1 
            TableCellElement cell = header.InsertCell(i - 64);

            // Set the cell id to the letter corresponding to the ASCII index
            cell.ID = string.FromCharCode(i);

            // Set the value of the cell toe the letter corresponding to the ASCII index
            cell.TextContent = string.FromCharCode(i);
        }
    }

Call the above method in the **Sheet()** constructor:

    public Sheet()
    {
        // Create a Table Element in memory
        _table = (TableElement)Document.CreateElement("table");
        
        RenderColumnHeaders();
    }

