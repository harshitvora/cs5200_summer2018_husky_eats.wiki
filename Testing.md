**Use Case 1** -
user to user relation use case:

Login as an end user (eg. alice)   
User can view the huskies assigned to his/her orders in his profile  
Husky can view the customer of the all the orders in his profile  
A user can follow another user and views his reviews  

**Use Case 2** -  
user to domain object use case:  

Login as an end user (eg. alice)  
Go to Search tab  
Search by cuisine name  
Search by location  
Click on one of the results  
On this page you can view multiple Restaurants   

**Use Case 3** -  
domain object to domain object use case:  

Login as an end user (eg. alice)  
Go to Search tab  
Search by cuisine name or by providing some location  
Click on one of the results  
On this page you can view multiple Restaurants  
Clicking on a particular restaurant displays more details of the restaurant  
Like restaurant name, reviews, ratings, location on the map and menu  

**Use Case 4** -  
user to domain objects related to the user  

Login as an end user (eg. alice)  
Go to Search tab  
Search by cuisine name or by providing some location  
Click on one of the results  
On this page you can view multiple Restaurants  
Click on one of the restaurants  
user can view the menu and add item to cart  
the user will be able to see the placed order on this profile page  
Login as a husky (eg. bob)  
Click on profile tab  
Husky will be able to see all the orders placed by customers on his profile page  

**Use Case 5** -  
detail view of a user with other related user:  

Go to home page or search tab  
Enter cuisine, restaurant name or your desired location and search  
Click on one of the results to navigate to details view of the restaurant  
Click on the reviews tab of the restaurant  
User will be able to see reviews from other customers  
He can follow users of his choice  
user can go on his profile by clicking on profile tab  
The user can click on follow tab and view the users he is following  

**Use Case 6** -  
user related to domain object:  

Login as an end user (eg. alice)  
Search for cuisine or restaurant  
Click on restaurant and view menu  
Add items from the menu to cart  
Place the order for that restaurant  
User can view this placed order in his profile and track its status  

**Use Case 7** -  
domain object related to another domain object  

customer can add items to an order using use Case-6  
the order will contain several items from the menu of a particular restaurant  
Login as a manager (eg. Charlie)  
Click on restaurant he want to become a manager of  
Click on become Manager button at the bottom  
manager can see the restaurant in his profile now  
he can add menus to restaurant  
he can add items to menus  

**Use Case 8, 9, 10, 11** -  
admin creates, lists, updates, deletes a user/users  

Login as admin (eg. admin)  
admin can view a list of all the users of the application   
Either edit or delete user from the list of users  
Click on create user button to create a new user  

