# App05: Product Stock Application (with console based UI)
Students need to take a copy of this wiki page for their documentation, See Wiki Documentation which has a link to a video demonstration

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench. It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the StockManager and Product classes from App04 and adds a user interface class StockApp and a Program class which can be used to run the application without having to create any objects first.

The InputReader class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

Class Diagram

## Requirements
Feature Stage 1 - User Output
The application should be a standard Java Application with a Program class and a main() method which can be used without creating a Program object. The main() method in the Program class should create a StockApp which can print out a simple heading with the name of the application and the author name (you). It should look something like what is shown below

Program Heading
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make. Marks will be deducted for unclear or incomplete messages to the user.

Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices. The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-

Add a new Product to stock list
Print all the products in stock
Quit the application
Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features. You may want to use the StockDemo class to add more products to the stock to make testing easier.

Remove a product from stock list
Deliver a quantity of product
Sell a quantity of product
Print all the products in stock
Search and print a list of products based on part of the product name
Low Stock print a list of products whose stock levels are low
Re-Stock Re-stock all the low stock items up to a set minimum level
Quit the application
Program Design
UML: Use Case Diagram
UML: Use Case Diagram

UML: Class Diagram (10 marks)
I have investigated the different Java IDEs (Integrated Development Environments) as some of them support UML, and in particular JDeveloper by Oracle can be used to easily create a full class diagram (see below). JDeveloper also can create use case, sequence and activity diagrams. It is also free.

## Best Java IDEs for 2020

BlueJ Extensions
Please watch this short video (10 mins) on how to extend BlueJ so that it can produce a more detailed Class diagram, however it is difficult to product and has no ability to show the relationships between the classes. The multi-project workspace extension, is in my view worth installing and I use it all the time. Similarly adding getter/setters automatically is worth using.
Installing BlueJ Extensions Video

Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code. Only the Standard Edition and above can create a class diagram from java code. So you can use that by downloading and installing the 1 month free trial edition.

Please watch this video How to Create Class and Use Case Diagrams using Visual Paradigm

The student must replace this UML diagram with their own class diagram!

UML: Class Diagram

## Testing
Black Box Testing (10 marks)
The student must complete the following black box tests. The actual product and id can be changed
| Test No  |  Proposed Test |  Data Entered  | Expected Result  |  Actual Result |  Comments |
|---|---|---|---|---|---|
| 01  |  Add Product |  ID: 111 Name: "NBA Jam" | Product added.  | Product added to list.  | All working correctly.  |
|  02 |  Add Product |  ID: 112 Name: Skyrim |  Product added. | Product added to list.  | All working correctly.  |
|  03 |  Add Product |  ID: 113 Name: Tony Hawk|  Product added. | Product added to list.  | All working correctly.  |
|  04 |  Add Product |  ID: 114 Name: Fast And Furious|  Product added. | Product added to list.  | All working correctly.  |
| 05  |  Add Product  | ID: 115 Name: Naurto The Game|  Product added. | Product added to list.  | All working correctly.  |
| 06  |  Add Product (duplicate ID) | ID: 109  | Rejection due to existing.  |  Error message. | All working correctly.  |
|  07 |  Add Product (Blank name) | ID: 116 Name: None | Rejection, no name.  | Error message.  | All working correctly.  |
| 08  |  Remove Prdouct | ID: 114  | Remove product from list.  | Removed from list.  | All working correctly.  |
| 09  |  Remove Product (invalid ID) |  ID: 200 | Rejection, ID doesn't exist.  | Error message.  |  All working correctly. |
|  10 | Print all Products  | printall  | Prints all items.  |  All items printed. | All working correctly.  |
|  11 | Deliver Product  | ID: 113 Amount: 8  |  Delivers products. | Items added to stock.  | All working correctly.  |
|  12 | Deliver Product(-ve amount)  | ID: 106 Amount: -60  | Nothing happens.  | Stock stayed at 0.  | All working correctly.  |
| 13  | Sell Product  | ID: 104 Amount: 3  | Three are sold.  | Stock has gone down.  | All working correctly.  |
|  14 | Sell Product(>stock)  | ID: 109 Amount: 30  | All sold down to 0.  | Stock set to 0.  | All working correctly.  |
|  15 |  Sell Product(-ve quantity) |  ID: 103 Amount: -4 | Nothing happens.  | Added stock.  | Needs to be corrected.  |
|  16 |  Sell Product(-ve quantity) |  ID: 103 Amount: -60 | Nothing happens.  |  Restart the selling process. | Fixed and working correctly.  |
| 17  | Search Product  | Search: Ca  | Call of Duty Stock  | Information relayed.  | All working correctly.  |
|  18 | Low stock  |  Check | List of items to refill  | List displayed.  | All working correctly.  |

## Evaluation (10 Marks)
After finishing this project, I believe that the application I made meets the requirements. I'd like to have more time to be able to implement more features such as a basket or making the user interface cleaner. I made quite a lot of small mistakes to begin with error checking which held me up during the process, next time I'd like to focus more on the application than fixing the backend. Otherwise I believe I did a good job with the application, and can be used effectively. 

**Amazon features:**
1. Sets limits of the ID's to ensure consistantancy.
2. Allows the user to search for items in a list quickly.
3. Check if any of the stock is low, and if so restock.
4. Adding products to the list is simple.
5. Able to print the entire list of products to check the stock.

Stock manager provide access to the Stock ArrayList
![image](https://user-images.githubusercontent.com/61013618/102107129-48bf2600-3e29-11eb-99ae-c22d70386e96.png)