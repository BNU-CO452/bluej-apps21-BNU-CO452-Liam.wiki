# App21-03: Product Stock Control
## Description
The applications is used to keep track of the quantity of a set of products that are bought and sold.  
Each product must contain a name, and id and the quantity currently in stock.

## Basic Requirements

The application must simulate the following features
1. Create a new product
2. Print a product
3. Add any number of new products to a stock list
4. Buy various quantities of stock products
5. Sell various quantities of stock products
6. Print a list of all products and their stock levels   

## Main Requirements

1. **Demo** Adding 10 new products to the stock list. - **yes**
2. **Remove** a product from the stock list based on ID - **yes**
3. **Print** a list of products based on part of the product name - **yes**
4. **Print** a list of products whose stock levels are low - **yes**
5. **Demo** buying different quantities of 10 products - **yes**
6. **Demo** selling different quantities of 10 products - **yes**

The program must use an **ArrayList<Product>** so that there is no limit to how many products can be added to stock.
There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.  

For testing purposes add 10 products, buy 10 products and sell least 10 products from the stock list.  
Personalise the products the product list so that it is unique to you, and change the stock list heading so it has your name in it.

Make sure that errors messages will be displayed if a user tries to sell more of a product than is in stock or if they try to find a product that does not exists.

## Advanced Requirements
Add a feature so that it possible to automatically re-stock all those products that have fallen below a fixed minimum stock level. **added** 

## Testing
### Stage 1: Testing Product
Test your app by:-
1. Creating a new product.
2. Print that product
3. Decrease the quantity of that product
4. Print that product
5. Increase the quantity of that product
6. Print that product
7. Decrease the quantity of that product
8. Print that product
9. Create another new product
10. Add the two products to the stock list
11. Print the details of the stock list

*to be replaced by the student*
![Product Tests](https://github.com/BNU-CO452/bluej-apps21-BNU-CO453-Liam/blob/master/app213-products/Screenshot%202021-10-26%20at%2019.20.27.png)

*this image should be replaced by a screen shot taken by the student*
### Stage 2: Testing Stock List
Test stage 2 of your app by:-
1. Creating a Stock List
2. Add 2 new Products
3. Print list of 2 products

### Stage 3: Testing StockDemo
Test stage 3 of your app by:-
1. Create a StockList
2. Create a StockDemo with a StockList
3. Adding 10 unique products
4. Listing 10 Products
5. Buying different quantities (1-10) of 10 products
6. Selling different quantities (1-10) of 10 products
7. Remove a product
8. List all products that start with a phrase (e.g. "Samsung")
9. List all products whose stock levels are below a set level

<em>To be added by the student</em>

[A Link to the Terminal Window Printout of Tests Stage 1](https://github.com/BNU-CO452/bluej-apps21-BNU-CO453-Liam/blob/master/app213-products/testing01.txt)     
[A Link to the Terminal Window Printout of Tests Stage 2](https://github.com/BNU-CO452/bluej-apps21-BNU-CO453-Liam/blob/master/app213-products/testing02.txt)     
[A Link to the Terminal Window Printout of Tests Stage 3](https://github.com/BNU-CO452/bluej-apps21-BNU-CO453-Liam/blob/master/app213-products/testing03.txt)    

## Evaluation
A list of 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

<em>To be Added by the student</em>

1. Feature - Added a method to sell all available stock.
2. Limitation - If a product is already on the stock list, it cannot be added again.
3. Feature - verbose display when selling items.
4. Feature/Improvement/Limitation
5. Feature/Improvement/Limitation