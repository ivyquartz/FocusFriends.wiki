# Design Guidelines
These guidelines provide information about C# Markup elements and any tips or nuances that may not be easily discernable.

## Grid Layout
Many pages in the application use the grid layout. By default, a Grid contains one row and one column. Using row and column definitions we can change how many rows and columns are on the page as well as how large each section is.

When defining rows and columns we can use integer values to set the height of rows or width of columns in undefined units (most likely pixels).
However, we can also use * (Defined as Star in C#) which allocates any remaining space not taken by defined values. 

We can also use stars to divide into fractions. 
Example: Rows.Define(2*, *) This creates 2 rows where  the 1st row takes 2/3 of the screen while the 2nd row takes 1/3 of the screen.

Below is an example of defining 4 rows (One 80 unit high row and 3 evenly sized rows) and defining 2 columns (2 evenly sized columns)

`RowDefinitions = Rows.Define(80, Star, Star, Star), ColumnDefinitions = Columns.Define(Star, Star),`

## Listview Data Binding
To bind data to a listview in C# Markup, we must define our ItemSource and our DataTemplate outside of the ListView element and bind our properties there.

See the Social View in application for example
# Pages
- **`MainPage.cs`** holds the navigation and enables Hot Reload functionality for the application.
    - It is the only Content Page in the application
    - Tab navigation is handled by Sharpnado.Tabs' with a `TabHostView` holding the tab buttons and a `ViewSwitcher` displaying the selected tab's view

## Social Page
This page uses a grid layout consisting of 4 rows and 2 columns. The top row is reserved for the header and user profile picture. This page features a list view populated by the user's currently focused friends (Currently Placeholder).

## Settings Page