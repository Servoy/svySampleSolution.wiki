# Create your first grid

In this step of the tutorial, you will become familiar with some of the Servoy basics. You will build a product catalog and learn how to build a form having a feature rich grid, format data, derive calculated data.

## Introduction
Solex
- Active solution
- go to step 1 for introduction

## Create Form
- explain datasource
- explain extend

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