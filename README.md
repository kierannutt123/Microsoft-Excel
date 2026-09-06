# Microsoft Excel Fundamentals

Microsoft Excel is Microsoft's spreadsheet application for organising, calculating and analysing data.

Within Microsoft 365, Excel integrates with services such as OneDrive, SharePoint and Teams, allowing spreadsheets to be stored in the cloud, shared and collaboratively edited.

---

## Workbooks and Worksheets

An Excel file is called a **workbook**.

Each workbook can contain one or more **worksheets**, which organise information into rows and columns.

The intersection of a row and column is called a **cell**.

Cells can contain:

- Text
- Numbers
- Dates
- Formulas

Each cell has a reference based on its column and row, such as **A1**, **B5** or **C10**.

---

## Excel File Types

Excel supports several file types depending on what the workbook needs to contain.

| File Type | Description |
|---|---|
| **.xlsx** | Standard modern Excel workbook |
| **.xls** | Older Excel workbook format used before Excel 2007 |
| **.xlsm** | Excel workbook that can contain macros |
| **.csv** | Plain-text format commonly used to store and transfer tabular data |
| **.xltx** | Excel template used as the basis for new workbooks |

### XLSX

`.xlsx` is the standard format for modern Excel workbooks. It can contain multiple worksheets as well as formulas, tables, charts and formatting.

### XLS

`.xls` is the older Excel workbook format. It may still be encountered when working with older systems or files.

### XLSM

`.xlsm` is similar to `.xlsx` but supports **VBA macros**.

Macros can automate actions within Excel, but macro-enabled files should be treated with additional caution because malicious macros can be used to execute unwanted code.

### CSV

`.csv` stands for **Comma-Separated Values** and is commonly used to transfer data between different systems.

For example, Microsoft 365 administration often involves exporting information to CSV so it can be viewed or processed using Excel.

Unlike an Excel workbook, a CSV does not retain features such as multiple worksheets, cell formatting or charts.

> **XLSX = Excel workbook with Excel features.**  
> **CSV = simple format for transferring tabular data between systems.**

---

## Formulas and Functions

Excel can perform calculations using **formulas**. Formulas begin with an `=` sign and can reference values stored in other cells.

For example, the formula below adds the values stored in cells A1 and A3:

`=A1+A3`

![Excel formula using cell references](excel.png)

Excel also contains built-in **functions** for common calculations.

| Function | Purpose |
|---|---|
| `SUM()` | Adds values together |
| `AVERAGE()` | Calculates an average |
| `MIN()` | Finds the lowest value |
| `MAX()` | Finds the highest value |
| `COUNT()` | Counts cells containing numbers |

For example, `=SUM(A1:A5)` adds together all values from A1 through A5.

---

## Sorting and Filtering

Excel can **sort** information alphabetically, numerically or by date.

**Filters** allow users to display only rows matching particular criteria without deleting the other data.

For example, an IT asset spreadsheet could be filtered to show only:

- Laptops
- Windows 11 devices
- Devices belonging to a particular department
- Devices requiring replacement

---

## Tables

A range of information can be converted into an **Excel Table**.

Tables make datasets easier to work with and provide features such as:

- Column headings
- Automatic filtering
- Sorting
- Consistent formatting
- Automatically expanding when new rows are added

This can be particularly useful for lists such as users, devices or IT assets.

---

## Formatting

Excel provides formatting tools to make spreadsheets easier to read, including:

- Font and text formatting
- Cell colours
- Borders
- Number and date formats
- Alignment
- Column and row sizing

**Conditional Formatting** can also automatically highlight cells based on their values.

For example, an IT asset spreadsheet could highlight devices with expired warranties.

---

## Excel in Microsoft 365

Excel files can be stored in **OneDrive or SharePoint** rather than only on a user's computer.

This provides features such as:

- AutoSave
- Sharing
- Co-authoring
- Version history
- Access from multiple devices
- Excel for the web

When multiple users need to maintain the same organisational spreadsheet, SharePoint is generally a more appropriate location than an individual's OneDrive.

---

## Practical IT Uses

Excel is commonly used within IT for:

- Asset inventories
- User and device lists
- Licence tracking
- IP address documentation
- Project tracking
- Hardware lifecycle information
- Importing and exporting CSV data

---

## Key Takeaways

- An Excel file is called a **workbook**.
- Workbooks contain **worksheets** made up of rows, columns and cells.
- `.xlsx` is the standard modern Excel workbook format.
- `.xlsm` supports macros.
- `.csv` is commonly used to transfer tabular data between systems.
- **Formulas and functions** perform calculations.
- **Sorting, filtering and tables** make datasets easier to manage.
- Excel files stored in OneDrive or SharePoint can be shared and collaboratively edited.
