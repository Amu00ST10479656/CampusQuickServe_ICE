# CampusQuickServe ICE1
# Discription
Campus QuickServe is a simple Java program designed to simulate a campus food ordering system. The program allows a customer to enter an item number, quantity and price per item. Then the system calculatesthe subtotal, applies a 15% VAT then the final total is displayed. The receipt shows the customer name, student number, item ordered , quantity, price per item, Subtotal,VAT and the total amount.This is to make the customer have a claer decription of what they ordered and ha conformation of how much they paid. 

# PR DESCRIPTION
* I’ve implemented an order class with encapsulated attributes, constructor and calculation methods.
* Built the Campus Quickserve_Ice1 as main  class to collect input via JoptionPane, created an order object and display a formatted receipt.
* Implemented discount logic = 10% applied before VAT if quantity > 3. 
* Format of a receipt withe a heading of the store and a footer
# ISSUES
* I had trouble strutering the project into two seperate classes in Netbeans.
* Needed to adjust the VAT calculation to ensure it is applied after the discount.
* Arranging the receipt neatly required some trial and error with string concatenation.

  # Program structure
  * Main Class
  - CampusQuickServe_ICE1
Main responsibilities:
*	Collect user input using JOptionPane
*	Create an Order object
*	Display the receipt
# Methods used:
   *	main()
* JOptionPane.showInputDialog()
*JOptionPane.showMessageDialog()
# Order Class
* Attributes:
*	item
* quantity
* pricePerItem
# Methods:
* calculateSubtotal()
* calculateDiscount() (if implemented)
 * calculateVAT()
* calculateTotal()
* Getter methods (e.g. getItem(), getQuantity())

  # How I approached the problem.
  First, I identified the inputs required for the program, which are the item number, quantity, and price per item. I used JOptionPane dialogs to collect this information from the user.

Next, I created an Order class to store the order details and perform calculations such as subtotal, VAT, and total price.

The main class then creates an object of the Order class and calls its methods to calculate the required values. Finally, the program formats and displays the receipt using a message dialog box.

This approach separates the user interface from the calculation logic, making the program easier to understand and maintain.

# OPP Concepts 
A class is a blueprint used to create objects. In this project, the Order class defines the structure for an order. An object is an instance of a class.

8 Encapsulation

Encapsulation is used by keeping the variables in the Order class private and accessing them through methods. This protects the data and ensures calculations are handled correctly.

* Constants

Constants are used for fixed values in the program. For example, the VAT rate (15%) can be stored as a constant so that it does not change during execution.

# Screenshot
<img width="1919" height="979" alt="Screenshot 2026-03-10 040112" src="https://github.com/user-attachments/assets/881399de-d079-48c5-acab-4151e0c484a0" />


  

  
