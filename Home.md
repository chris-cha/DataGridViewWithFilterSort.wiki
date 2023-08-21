
# Data GridView With Filter and Sort
The Windows Winform GridView supports very basic filter and sort features.
So, I am using DataGridViewFilter https://github.com/DartAlex/DataGridViewWithFilter/wiki

### The goal of this article is for the followings:

* Showing Data in Gridview with Winform
* With Filtering
* With Sorting
* Showing Row number in the row header

This Winform grid view is simple and easy to use.

The following files are required.
```c#
ColumnFilterClickedEventArg.cs
DataGridFilterHeader.cs
DataGridViewWithFilter.cs
FilterStatus.cs
```
# Where to save it?

Ideally, create a folder and keep it and rename the namespace to reference it.

# Sorting

![image](https://github.com/chris-cha/DataGridViewWithFilterSort/assets/4674272/e43c94e6-c2db-4599-a7cc-7e34b880aa86)

Adding Sort function to DataGridViewWithFilter.cs
```csharp
public void Sort(object sender, EventArgs e)void textBoxCtrl_TextChanged(object sender, EventArgs e)
        {
            (this.DataSource as DataTable).DefaultView.RowFilter = string.Format("convert([" + 
```

# Filter for DateTime with the proper format:

![image](https://github.com/chris-cha/DataGridViewWithFilterSort/assets/4674272/5aa56832-b530-49e2-90af-560391c5a260)

```c#
void DateTimeCtrl_TextChanged(object sender, EventArgs e)
        {
            (this.DataSource as DataTable).DefaultView.RowFilter = string.Format("convert([" + this.Columns[columnIndex].Name + "], 'System.String') >= #{0}#", DateTimeCtrl.Value.ToString("MM/dd/yyyy"));
        }

```

# Sorting

![image](https://github.com/chris-cha/DataGridViewWithFilterSort/assets/4674272/f419fa98-ceb8-40eb-b804-3da1fa15dfa0)

To sort data by a column header, you need to create the ColumnHeaderMouseClick in the GridView.
```c#
private void gridViewDash_ColumnHeaderMouseClick(object sender, DataGridViewCellMouseEventArgs e)
{
   //new column status just clicked
    DataGridViewColumn newColumn = gridViewDash.Columns[e.ColumnIndex];

    if (newColumn != null)
    {
       //Finding and set it to ListSortDirection variable
        ListSortDirection direction = newColumn.HeaderCell.SortGlyphDirection == SortOrder.Ascending ?
            ListSortDirection.Descending : ListSortDirection.Ascending;

       //set the new direction to my gridview
        gridViewDash.Sort(newColumn, direction);
       //Set the direction symbol too
        newColumn.HeaderCell.SortGlyphDirection = direction == ListSortDirection.Ascending ? 
            SortOrder.Ascending : SortOrder.Descending;
    }
}
```

# Showing Row number in the row header:

![image](https://github.com/chris-cha/DataGridViewWithFilterSort/assets/4674272/59721acd-78b7-4b9d-82d6-c08ff344abeb)

```c#
private void gridViewDash_RowPostPaint(object sender, DataGridViewRowPostPaintEventArgs e)
{
    // Cast the sender as a DataGridView control
    var grid = sender as DataGridView;

    // Get the index of the current row and convert it to a string
    var rowIdx = (e.RowIndex + 1).ToString();

    // Create a rectangle that represents the bounds of the row header cell
    var headerBounds = new Rectangle(e.RowBounds.Left, e.RowBounds.Top, grid.RowHeadersWidth, e.RowBounds.Height);

    // Draw the row index text using TextRenderer.DrawText with center alignment
    TextRenderer.DrawText(e.Graphics, rowIdx, this.Font, headerBounds, SystemColors.ControlText, TextFormatFlags.VerticalCenter | TextFormatFlags.HorizontalCenter);
}
```
Setting the SortMode property of each column in the DataGridView control to DataGridViewColumnSortMode.Programmatic. This means that when a user clicks on a column header, the ColumnHeaderMouseClick event will be raised, allowing the user to handle the sorting logic.

By default, the SortMode property is set to Automatic, which means that the control will handle sorting automatically based on the data type of each column. However, this behavior may not always be desirable or appropriate for your needs.

# Binding different source

I have many buttons with one Gridview. So, when I click each button, I want to load data from a DB and bind it to the Gridview.
So, each data is ready, I call a function to bind the data table source.
DataTable type is easier to bind to a Gridview rather than an object type to handle all these features for my experience.
```c#
public void LoadDataToGridView(DataTable dtSourceTable, string searchExpression = null)
{
    // If the source table is null, return
    if (dtSourceTable == null) return;

    try
    {
        // Create a new DataTable based on the search expression, or use the source table if no expression is provided
        gridViewDash.DataSource = string.IsNullOrEmpty(searchExpression) ? 
            dtSourceTable : dtSourceTable.Select(searchExpression).CopyToDataTable();

        // Set the column auto-sizing mode for the grid view
        SetGridViewColumnAutoSizeMode(ref gridViewDash);

        // Show the total count of rows in the top-left header cell
        gridViewDash.TopLeftHeaderCell.Value = gridViewDash.RowCount.ToString();
        gridViewDash.TopLeftHeaderCell.Style.ForeColor = Color.Blue;

        // Activate the main tab
        tabMain.SelectedIndex = TabDataViewIndex;
    }
    catch (Exception ex)
    {
        // Display an error message if an exception occurs
        MessageBox.Show(ex.Message);
    }
}
```

# Binding with Filtered data.
![image](https://github.com/chris-cha/DataGridViewWithFilterSort/assets/4674272/ba7f0e24-710a-471e-ad37-c135f5a5b420)

You can load data from DB or Files, and sometimes you need to show only what you need for some reason.
Then you can apply the filter option before binding data to the gridview.
See the above SelectsearchExpression).
Here you can see my example. But you can find more details in MS online document.
```c#
searchExpression = " (ETA > 7.5 OR ETA < -2.0) ";
```
