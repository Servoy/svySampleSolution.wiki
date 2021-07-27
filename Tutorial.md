Welcome to the Servoy Tutorial !

This tutorial introduces you to the essentials of Servoy by walking you through building a simple Web Application with a product catalog.

# Create your first grid

In this step of the tutorial, you will become familiar with some of the Servoy basics. You will build a product catalog and learn how to build a form having a feature rich grid, inheriting an existing form.

![Product Catalog](https://content.screencast.com/users/paronne/folders/Jing/media/2f18e54c-e430-47d3-a0b8-c91630ba5fe3/2020-01-17_1415.png)

## Introduction

The Servoy sample solution, cloudSampleSolution is the starting point for this tutorial. You will be walked through how the solution has been built creating new user interfaces, new features, learning the basic Servoy techniques. Make sure your environment is properly setup to start this journey. You need the Servoy sample database and the Servoy Sample solution to be your active solution.

![Initial Setup](https://content.screencast.com/users/paronne/folders/Jing/media/cc5ed5f5-1c9b-4aca-8f20-85f934ad85d3/2020-01-17_1412.png)

## Create Form

You will now create the product catalog as your first grid Form. To create a new Form, in the **Solution Explorer** pane (left side), right-click the active Solution named *cloudSampleSolution* and select **Create new form**.

:information_source: *A Servoy **Form** is the object end-users can interact with in your application. You can compose your user interface using 1 or more Forms; you can nest Forms into each other and interchange them dynamically as the user operates with your application.*

**Form Name**<br/>

When creating a Form you need to enter an unique Form name. You can choose any form name that makes sense to you; however is suggested to use same naming proposed by this tutorial for convenience.
Type "productsTableView" into the Form name.

**NOTE**: Despite the fact that you can choose any name, it is recommended to use the same naming of this tutorial since objects name will be referenced in future steps.

**DataSource**<br/>
Secondly pick a Datasource for the form. The Datasource is an optional property of the form; as the name suggests a Datasource is a source of data. It can be an SQL table, a view or any other source of data (e.g. the result-set of a Web Service).

:information_source: _When a Datasource is set for your form, it allows your form and the elements in it to bind to the Datasource data. By doing this, you can select its columns, calculations and aggregations as a "data provider" on form elements, so that record (a data entry item) values are automatically displayed and synchronized between the application and the source of data._

Let’s select the Datasource of your form, expand the *example_data* server and select the *products* Datasource. You will be able to create the product’s catalog via data binding against the product’s table.

**Extends**<br/>
Thirdly, let the Form inherit UI & business logic from the existing base Form *baseTableAdvanced*.
Click Extends and select the super Form *baseTableAdvanced*. 

:information_source: _Servoy highly encourages reusability and extendability. The baseTableAdvanced Base Form has been created in the sample solution with the intent to be used as an extendable “template” for the grid interfaces created in the sample solution. It will offer base interface and base functionalities providing consistent look & feel and features across all grid interfaces. Note, any form can be extended; you can create anytime your own set of base For._

_Any Servoy Form can be extended and used at your best convenience; moreover, in the extended Form instance you will be able to modify and augment the base interface and base functionalities; as much as reusability is highly valuable, a high level of flexibility is also important in order to accomplish what a complex application may require._

![Create Form](https://content.screencast.com/users/paronne/folders/Jing/media/d4d0c449-0aa1-4ea8-8d8d-c03e76edbd47/2020-01-09_1721.png)

Finally click on Finish, you will be prompted to the Servoy Form Editor. The Form Editor is a graphical user interface that allows users to quickly and easily create and modify Servoy Forms without the need for manual coding. In the following steps you will edit the productsTableView Form so you can build your product catalog.

### Set title text

In your productsTableView, editable in the Form Editor, you will see with red dotted borders the Form’s Elements inherited from the baseTableAdvanced Form. 

:information_source: _A Form Element is an instance of a UI Component ( a reusable and encapsulated UI component with an unique behavior and appearance ). Every Element is configurable in the Form Editor Properties pane. Let’s now change the title of your new Form to something better suitable. The Label Component is a simple component which can display any text value._

Click onto the “Title” Element and in the **Property pane** (at the right side), change the value of the property text from 'Title' to 'Products Catalog' typing in it.


![Title Text](https://content.screencast.com/users/paronne/folders/Jing/media/511cb15f-6c1e-4201-984f-1c6fc9043801/2020-01-09_1740.png)


### Grid's Column

Is now time to start modeling the UI for your product catalog; the base Form already has a Table Element which you can use to display the list of products. The Form created is bound to the product Datasource; you can add Columns in the Table element and set the data binding for each single Column.

In the Form’s **Editor Palette**, where all components are listed (left corner of the Form Editor), type “Data Grid” into the search box; drag the **column** item from the Palette onto the Table Element in Form to add a column into the grid.

Set the Column bindings in the **Properties pane** (right side). The first Column in Table will display the Product Name:

* Choose the dataprovider value of the Column; select productname.
* Set the headerTitle value; type 'Product'.
* Specify an unique id; type 'productname'.


![Add Column](https://content.screencast.com/users/paronne/folders/Jing/media/60832ee2-9f0f-4bd2-99c5-850ac83bc347/2020-01-09_1728.png)


### Related Column

Add another Column onto the Table. The second Column will display the product’s Category type. Note, each product record has a categoryid which points to the id of the related Datasource categories. You can use the Relation object products_to_categories and bind the second Column to the related category’s name.

* Choose the dataprovider of the 2nd Column; select products_to_categories.categoryname.
* Set the headerTitle value; type 'Category'.
* Give the Column an unique id; type 'categoryname'. 


### Column with Valuelist

Add a third Column onto the Table to display the product’s supplier name. As like the categoryid, each product record has a supplierid pointing to the id of the related Datasource supplier. In the 2nd Column you have already used the relation object to display related values in grid. Let’s now learn something new and let’s use the suppliers Valuelist pattern to resolve the supplierid into the supplier’s name.

* Pick the dataprovider of the 3rd Column; select supplierid.
* Pick the Column’s valuelist, select the valuelist suppliers.
* Set the headerTitle value; type “Supplier”.
* Give the Column an unique id; type 'suppliername'..

The suppliers Valuelist will resolve the dataprovider value, supplierid, to the translated display value.

### Edit Main Menu

The Form is now ready to be accessed to visualize the product catalog. Let’s add a new entry into the main menu.
The main menu is a Sidenav Element of the Servoy Form _mainNavMenu_. Most of the application developed requires a menu that can be populated and manipulated dynamically; the menu can be indeed populated dynamically with a simple script.

In the SolutionExplorer right click the mainNavMenu Form and select **Open in Script Editor** to edit the Form’s script.

![Open Form Scripting](https://content.screencast.com/users/paronne/folders/Jing/media/22795e89-8276-42b5-8f54-32cfdecf84af/2020-01-17_1417.png)

The base function _loadMenuItems_ of the _mainNavMenu_ Form returns a list of menu items; edit the function loadMenuItems to include the new Product menu item. You can place the new Product menu item at any position; in this sample is placed as 2nd menu item right after the Home menu entry.

```
function loadMenuItems() {
	...

	// HOME
	menuItem = new Object();
	menuItem.id = "homeDashboard";
	menuItem.text = "DASHBOARD"
	menuItem.iconStyleClass = "fa fa-th-large";
	menuItems.push(menuItem);
	
	// PRODUCTS
	menuItem = new Object();
	menuItem.id = "productsTableView";
	menuItem.text = "PRODUCTS"
	menuItem.iconStyleClass = "fas fa-shopping-basket";
	menuItems.push(menuItem);

	// CUSTOMERS
	....

}
```

### Launch the Client

You can click __Launch NG Client__ to see the result of your work. Click the newly created PRODUCTS menu option to see in action your new product catalog.

You have performed few simple steps to get that far. Let's make few more simple and enhance your catalog.

## Other Column Properties

Is very simple to enhance your product catalog with nice extra features. In the following steps you will learn how to format columns and advanced filtering.
Add more Columns onto the Table with relevant information: Unit Price, Quantity per Unit and Units in Stock. Format the the value of the unit price and the units in stock using the Column’s Format Property.

### Format Data
Add more Columns onto the Table with relevant information: Unit Price, Quantity per Unit and Units in Stock. Format the the value of the unit price and the units in stock using the Column’s Format Property.

Add new Column for Unit Price:
* Pick unitprice as the dataprovider of the Column.
* Set the headerTitle value; type 'Unit Price'.
* Set the Column format value to ¤#.00.
* Change the Column width value; type 100. 
* Give the Column an unique id; type 'price'.

Add new Column for Quantity per Unit:
* Pick quantityperunit as the dataprovider of the Column.
* Set the headerTitle value; type 'Quantity p/u'.
* Give the Column an unique id; type 'quantityperunit'.

Add new Column for Units in Stock:
* Pick unitsinstock as the dataprovider of the Column.
* Set the headerTitle value; type 'Units in Stock'.
* Set the Column format value to #,###.
* Set the Column width value; type 80.
* Give the Column an unique id; type 'unitsinstock'.

### Column Filters

In Servoy there are multiple ways to filter data. To start with let’s use the default configuration of the Toolbar Filter Component.

:information_source: _The Toolbar Filter Component provides out-of-the-box modern UX patterns to filter data in a grid; is also extensible allowing customizations and other UX patterns and filter types._

In the base Form, which your productsTableView is extending, the Table Element is already connected with the Toolbar Filter Component. Column filter is enabled via the FilterType property; set the FilterType for the column and will be available in the filter toolbar.

:information_source: _Note the advanced filters applied by the end-user will be persisted and restored at the next login for the same user._

Select the following Columns in Table and set the Column Property filterType as suggested below:

* Productname: set filterType to TEXT
* Category: set filterType to TEXT
* Supplier: set filterType to TEXT
* Price: set filterType to NUMBER
* Unitsinstock: set filterType to NUMBER

### Multiselect Filter

Note the category filter behaves differently compared to the supplier filter; the supplier filter makes use the of valuelist Column property, which you have already set before, to populate the list of available options. The end user can pick from the list which values to filter on.

What about the product’s category ? Let’s change the category Column so that you can provide the same user experience given with the supplier filter.

Edit the category column as follow:

- Change the selected dataprovider from products_to_categories.categoryid to categoryid.
- Pick the Column’s valuelist: select the valuelist categories.

### Editable Columns

_“Can I edit data directly in the grid ?”_

_“Of course you can !”_

You can enable inline grid editing in the Table component by setting the EditType Property of each editable column. As end-user you can double click into any editable cell and start editing straight away; use the Tab key of your keyboard to move to the next editable cell.

Select the following Columns in Table and set the Column Property editType as suggested below:

* Productname: set editType to TEXTFIELD
* Supplier: set editType to COMBOBOX
* Price: set editType to TEXTFIELD
* Unitsinstock: set editType to TEXTFIELD

Note the supplier will use the Valuelist Column Property, which you have already set before, to populate the list of available options the end user can select from for the supplier field.

What about the product’s category ? Similarly to the supplier field, you would like the end-user to pick one of the existing categories. Let’s change the category Column so that you can use the COMBOBOX editType as is being used for the supplier Column.

Edit the category column as follow:
* Change the selected dataprovider from products_to_categories.categoryid to categoryid
* Pick the Column’s valuelist: select categories
* Set editType to COMBOBOX

Once you have made all fields editable launch the application and click the “add” button in the top-right corner of your product catalog and enter a new product in catalog.

### Launch the Client

You can click __Launch NG Client__ to see the result of your work. Click the newly created PRODUCTS menu option to see in action your new product catalog.
