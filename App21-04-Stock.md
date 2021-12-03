# App21-04: Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs) and use this [IntelliJ Template Repository](https://github.com/BNU-CO452/IJ-App214-stock/tree/master)

![IJ Image](https://github.com/BNU-CO452/bluej-apps21-nicu-danci/blob/master/ij-App214-Stock/app214.PNG)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **StockDemo**, **ProductList** and **Product** classes from App03 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is used to provide test data in the form of a list of 10 products.  Please use "Add class from file" in BlueJ to copy those classes from App21-03-products into the App21-04-stock folder and then restart BlueJ if you are using it.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/classes.jpg)

## Requirements
### "Running" a Java Program 
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
![Program Heading](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/menu.jpg) 
  
Most methods accessed by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.

### Basic Requirements - User Menu

The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application

### Main Requirements

Once the basic menu is working then extend the menu to offer the following additional features.  
You may want to use the **StockDemo** class to add more products to the stock to make testing easier.

1. **Remove** find a product by id and remove it from stock list.
2. **Buy** a quantity of product (between 1 and 10)
3. **Sell** a quantity of product (between 1 and 10)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
8. **Quit** the application     

### Advanced Requirements
1. **Re-Stock** Re-stock all the low stock items up to a set minimum level

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-nicu-danci/blob/master/ij-App214-Stock/App214-Stock%20use%20case.png)

### UML: Class Diagram (10 marks)

![UML: Class Diagram](https://github.com/BNU-CO452/bluej-apps21-nicu-danci/blob/master/ij-App214-Stock/App214-Stock.png)  
 
## Testing

### Black Box Testing (10 marks)


| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed | 10 Products printed | |
| 02 | Quit App | "quit" | Application ends | Application ends | |
| 03 | Add Product | "add", new ID and name | Product added | Product added | |
| 04 | Add Product | "add", existing ID | Error Message | Error Message | This product ID already exists ! |
| 05 | Remove Product | "remove", existing ID | Product Removed | Product Removed | |
| 06 | Remove Product | "remove", non-existing ID | Error Message | Error Message | Product ID not found ! |
| 07 | Buy Product | "buy", non-existing ID | Error Message | Error Message | Product ID not found ! |
| 08 | Buy Product | "buy", id = 110, amount = 4 | Stock increased by 4 | Stock increased by 4  | |
| 09 | Sell Product | "sell", non-existing id | Error Message | Error Message  | Product ID not found ! |
| 10 | Sell Product | "sell", id = 110, amount = 4 | Stock decreased by 4 | Stock decreased by 4 | |
| 11 | Sell Product | "sell", amount bigger then quantity in stock | Error Message | Error Message | Cannot sell 100 of Lenovo ThinkPad C13 because only have 0|
| 12 | Search Products | "search", name = "Asus" | Products that match "Asus" |  Products that match "Asus" | |
| 13 | Low stock Products | "low stock", quantity = 1 | List of low stock products | List of low stock products | |
| 14 | Re-stock Products | "re-stock", quantity = 1 | List of products re-stocked | List of products re-stocked | |

  

[Tests 1 to 7.txt](https://github.com/BNU-CO452/bluej-apps21-nicu-danci/blob/master/ij-App214-Stock/test04-1-7.txt)   
[Tests 7 to 14.txt](https://github.com/BNU-CO452/bluej-apps21-nicu-danci/blob/master/ij-App214-Stock/test04-8-14.txt)   

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
1. Improvement: adding a graphical user interface.
2. Improvement: when adding a new product, automatically assign the next free id.
3. Improvement: adding a history of how many products were sold in a specified time frame.
4. Limitation: No storage of data after exiting the application.
5. Improvement: adding more details about products(price, description, technical details, etc)
