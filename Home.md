Welcome to the Munchie-Manager-Project wiki!

# Here's a list of all of the API calls we have implemented so far: 

## GET Calls

/test() - GET - prints a test message

/checkdb() - GET - prints all registered names

/getAllMenu() - GET - returns all data in the menu items table

/getMenu(int restID) - GET - gets all menu items at given restaurant

/retrieve_all_employees(int restID) - GET - gets all employees at given restaurant

/delete_employee(long empID) - GET - deletes employee with ID empID. Returns true if employee deleted, false if employee does not exist.

/getRestInv(long restID) - GET - returns all inventory items of restaurant with restID

/getAvail(long restID) - GET - returns all menuItems the restaurant a with restID can make with the items they have in their inventory

/removeMenuItem (long itemID) - removes menu item if it exists. Returns false if item does not exist.

## POST Calls

/employeeregister(Employee_Bean) - saves employee bean to DB with no modification

/customerregister(Customer_Bean) - saves customer to DB

/login(String info) - returns employee with credentials "Username,Password)  - pass as plain string with comma between

/updateEmployee(Employee_Bean) - deletes the old employee, saves the one passed in

/addInvItem(Inventory_Bean) - if item not already in DB, adds it and quits. If already in DB, it adds the count of the passed in object to what's already there. This call can be used without checking if the item is already in the DB.

/removeInvItem(Inventory_Bean) - this call removes X inventory items, where X is the amount in the inventory bean passed in, but only if the item is in the DB already. If the count is zero or below, the item is deleted. Otherwise, the count is decremented and resaved. If the item does not exist, nothing happens. If the item is depleted, returns false, otherwise returns true.

### The following calls just send the data directly to the DB
/newMenuItem(menu_bean)
/add_employee(Employee_Bean)

## Bean Structures

### Customer_Bean
long id;
String firstname;
String lastname;
String email;
String username;
String password;
int privilege;

### Employee_Bean
	long id;
	String firstname;
	String lastname;
	String email;
	String username;
	String password;
	String restaurant_name;
	String restaurant_address;
	int privilege;

### Inventory_Bean
	long id;
	long rest_id;
	String name;
	int amount;

### Menu_Bean
 	long id;
	String name;
	long rest_id;
	long ingredients[];
	int quantity[];
	int price;
	boolean visible;

### Name --IDK if this is actually used
	private long table_id;
	private String Fname;
	private String Lname;