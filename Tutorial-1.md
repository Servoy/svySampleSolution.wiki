# Create your first grid

In this step of the tutorial, you will become familiar with some of the Servoy basics. You will build a product catalog and learn how to build a form having a feature rich grid, format data, derive calculated data.

## Introduction

The Servoy sample solution is the starting point for this tutorial. You will be walked through how the solution has been built creating new screens with new features learning the basic Servoy techniques.
Make sure your environment is properly setup to start this journey. You will need the Servoy sample database and the Servoy Sample solution to be your active solution.
You can follow the [tutorial-0](https://github.com/Servoy/svySampleSolution/wiki/Tutorial-0) to setup your environment.

## Create Form

You will now create the product catalog as your first grid Form. A Servoy **Form** is the object end-users can interact with in your application. You can compose your user interface using 1 or more Forms; you can nest Forms into each other and interchange them dynamically as the user operates with your application.
When creating a Form you need to enter an unique Form name. You can choose any form name that makes sense to you. The first Form created with this tutorial will be called productsTableView. 

**NOTE**: Despite the fact that you can choose any name, it is recommended to use the same naming of this tutorial since objects name will be referenced in future steps.

Secondly pick a **Datasource** for the form. The Datasource is an optional property of the form; as the name suggests a Datasource is a source of data. It can be an SQL table, a view or any other source of data (e.g. the result-set of a Web Service).

When a Datasource is set for your form, it allows your form and the elements in it to bind to the Datasource data. By doing this, you can select its columns, calculations and aggregations as a "data provider" on form elements, so that record (a data entry item) values are automatically displayed and synchronized between the application and the source of data.

Let’s select as Datasource of your form the products table from the example_data database. You will be able to view the product’s catalog via binding.


![Create Form](https://content.screencast.com/users/paronne/folders/Jing/media/d4d0c449-0aa1-4ea8-8d8d-c03e76edbd47/2020-01-09_1721.png)

### Set title text

![Title Text](https://content.screencast.com/users/paronne/folders/Jing/media/511cb15f-6c1e-4201-984f-1c6fc9043801/2020-01-09_1740.png)

### Add Columns

![Add Column](https://content.screencast.com/users/paronne/folders/Jing/media/60832ee2-9f0f-4bd2-99c5-850ac83bc347/2020-01-09_1728.png)

Add 3 columns to the grid:
- productname
- related categoryname
- supplier's companyname

### Add Menu Item

Edit __mainNavMenu__ form's script: edit the function __loadMenuItems__. 
You can place the new Product menu at any position; in this sample is placed as 2nd menu option right after the Home menu entry.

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

### Column properties

Add 3 more columns to the grid:
- unitprice : format 
- quantity per unit categoryname
- units in stock: 
  - format
  - styleClassDataprovider

```
function unitsInStockIcon() {
	
	if (!unitsinstock) {
		return "btn-label-danger font-weight-bold";
	} else if (unitsinstock < 10) {
		return "btn-label-warning font-weight-bold";
	} else if (unitsinstock > 20) {
		return "btn-label-success font-weight-bold";
	} else {
		return "btn-label-info font-weight-bold";
	}
}
```
### Editable columns

EXTRA
- How to build a table from scratch