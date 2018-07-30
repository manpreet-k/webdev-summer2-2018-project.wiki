# Weedhub UML Diagrams

## Class Diagram

![Class Diagram](https://github.com/manpreet-k/webdev-summer2-2018-project/blob/master/Design/WeedHubUML.jpeg)

Short Description :- 

List of Users:-

•	Buyer – Potential customers willing to buy products(Marijuana & oil etc.) through online marketplace

•	Retailer – One who wishes to act as middle man between the buy and producer

•	Producer –  Marijuana & related product growers wish to sell this produce


Domain Objects:-

•	Shopping Cart – Holds list of products for a given buyer intended to checkout immediately/later 

•	Warehouse – Stock storage place for a given Retailer  

•	Product - Represents the marijuana leaves, oil and its types (one or many)

Relationships:-

•	Many to Many –  Between Retailer and producer ,( Buyer & Retailer) ,( Product & Warehouse)

•	One to many – Retailer Rating (Retailer to Buyer  , Product Rating(product to Buyer)  , (Cart to product)

Aggregation & Composition:–

•	Strong aggregation  - Warehouse & Retailer (Warehouse dies if retailer is gone) ,Buyer & a shopping cart ( a Cart is not applicable if buyer wish to withdraw )

•	Weak aggregation – Buyer and product ( Cart is the link and if it doesn’t exists product any opted by a new buyer)


## Sequence Diagram diagram

![Sequence Diagram](https://github.com/manpreet-k/webdev-summer2-2018-project/blob/master/Design/WeedHubSequenceDiagram.png)