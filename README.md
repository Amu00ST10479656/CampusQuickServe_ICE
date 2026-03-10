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

  
