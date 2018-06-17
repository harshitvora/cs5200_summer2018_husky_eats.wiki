### Problem statement

To create a food delivery app that can act as a central platform for customers, restaurant managers/owners and delivery staff to place orders and fulfill them. The app should provide users an easy way to pick restaurants based on their preferences, order food and track their orders. The app should also act as a easy to use tool for restaurant owners and delivery staff to fulfil these orders in a timely fashion.

### Solution

FoodHusky is a food delivery app serving three kinds of users - customers, restaurant managers and delivery staff. Customers using this app can search for specific restaurants, or search recommendations based on location and cuisine. They can look at restaurant details, food menus and ratings by other customers. The customers can then create an order, based on their selection of dishes. The customers can select the location where the food has to be delivered and track the delivery status of their order. On successful delivery they can tip and rate the delivery person. A manager using this app can manage the restaurant page and manage delivery staff. Delivery staff can view all the orders he has to deliver. He can view the delivery location where the order has to be delivered. Through the app he can also update the status of the delivery. 



- 3 Domain objects  
... Restaurant, Order, Menu, Item, Review 
- 3 Human users  
... Customer, Manager, Delivery Staff
- 3 goals user can accomplish  
... Search Restaurant
... Order food
... Provide Review
For each user: 2 relation with other users
	Customer: Customer follows customer
			Customer rates Delivery staff
	Manager: Manager hires staff
			Manager hires manager			
Delivery Staff: Staff reports manager
		Staff delivers orders to Customers
For each user: 2 relation with domain objects
	Customer: Customer creates Review
			Customer places Order
			Customer cancels Order
	Manager: Manager manages Restaurants
			Manager uploads Menu			
Delivery Staff: Staff delivers Orders
		Staff picks Orders from Restaurants
	
### API

**Grubhub / Yelp / Foursquare**

This API will be used to retrieve restaurant data such as: Menus, address, hours, cuisine types, contact details, price level. This information can be used to display a restaurant page. The app allows a user to search for food delivery options from local restaurants.Users can search by type of food to discover convenient local bites. The API will be used to update restaurant information such as addresses, hours, and cuisine types. The API will also be used to retrieve menu information from a database of 10,000+ restaurants. 

**Google maps**

The Google Maps API lets a user customize maps with their own content and imagery for display on web pages and mobile devices. This API can be used to display a map of some geographic location. This API will be used to display the location information of a user. Our app allows a customer to set his delivery location and view the delivery person’s location. The delivery person can update his location and see the customer’s delivery location. These features will use the Google maps API.