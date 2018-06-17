### Problem statement

To create a food delivery app that can act as a central platform for customers, restaurant managers/owners and delivery staff to place orders and fulfill them. The app should provide users an easy way to pick restaurants based on their preferences, order food and track their orders. The app should also act as an easy to use tool for restaurant owners and delivery staff to fulfill these orders in a timely fashion.

### Solution

HuskyEats is a food delivery app serving three kinds of users - customers, restaurant managers and delivery staff. Customers using this app can search for specific restaurants, or search recommendations based on location and cuisine. They can look at restaurant details, food menus and ratings by other customers. The customers can then create an order, based on their selection of dishes. The customers can select the location where the food has to be delivered and track the delivery status of their order. On successful delivery they can tip and rate the delivery person. A manager using this app can manage the restaurant page and manage delivery staff. Delivery staff can view all the orders he has to deliver. He can view the delivery location where the order has to be delivered. Through the app he can also update the status of the delivery. 



- 3 Domain objects  
&nbsp;&nbsp;&nbsp;Restaurant, Order, Menu, Item, Review 
- Anonymous user
- Admin user
- 3 Human users  
&nbsp;&nbsp;&nbsp;Customer, Manager, Delivery Staff
- 3 goals user can accomplish  
&nbsp;&nbsp;&nbsp;Search Restaurant  
&nbsp;&nbsp;&nbsp;Order food  
&nbsp;&nbsp;&nbsp;Provide Review  

For each user: 2 relation with other users  
&nbsp;&nbsp;&nbsp;_Customer:_ Customer follows customer  
&nbsp;&nbsp;&nbsp;Customer rates Delivery staff  
&nbsp;&nbsp;&nbsp;_Manager:_ Manager hires staff  
&nbsp;&nbsp;&nbsp;Manager hires manager  
&nbsp;&nbsp;&nbsp;_Delivery Staff:_ Staff reports manager  
&nbsp;&nbsp;&nbsp;Staff delivers orders to Customers  

For each user: 2 relation with domain objects  
&nbsp;&nbsp;&nbsp;_Customer:_ Customer creates Review  
&nbsp;&nbsp;&nbsp;Customer places Order  
&nbsp;&nbsp;&nbsp;Customer cancels Order  
&nbsp;&nbsp;&nbsp;_Manager:_ Manager manages Restaurants  
&nbsp;&nbsp;&nbsp;Manager uploads Menu  
&nbsp;&nbsp;&nbsp;_Delivery Staff:_ Staff delivers Orders  
&nbsp;&nbsp;&nbsp;Staff picks Orders from Restaurants
	
### API

**Grubhub / Yelp / Foursquare**

This API provides access to a dataset of restaurants and interesting details about these places. It provides restaurant information such as :  Menus, Address, Hours, Cuisine types, Contact details, Price level. It also provides information retrieved based on search criteria such as location, cuisine and other such information. This API will be used to provide the user with a search functionality to help him pick a restaurant. Restaurant information will be used to display a restaurant page. This will allow a user to search for food delivery options from local restaurants. Users will also be able to search by type of food to discover convenient local bites. The API will be used to keep track of restaurant information such as addresses, hours, and cuisine types. The API will also be used to retrieve menu information from a database of 10,000+ restaurants. 

**Google maps**

The Google Maps API lets a user customize maps with their own content and imagery for display on web pages and mobile devices. This API can be used to display a map of some geographic location. This API will be used to display the location information of a user. Our app allows a customer to set his delivery location and view the delivery person’s location. The delivery person can update his location and see the customer’s (delivery) location. These features will use the Google maps API.