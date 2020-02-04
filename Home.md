
Assignment 1
**Project Summary**
Course
_Web Application & Service Development with Spring Framework v5 - 2019/2020_

Project author pseudonym:_ i_love_chocolate, nori_

Instructor


Projct name:
**Online Rent A Car System (ORACS)**

    **1. Short project description (Business needs and system features)**
Over the years not only cars technology has expanded but also the ways you can book the desired car for your perfect travel. Our Online Rent A Car System can provide users the desired comfort, speed, charge and reliability of driving to your destination. It allows users to register, book the wanted car by browsing through a wide variety of models available at different destinations and choose the perfect one which is tested to be safe for driving.
The system will be developed using Spring 5 Application Development Framework. It will implement web-based front-end client using JSP templates and jQuery or React.js/Vue.js/Angular JavaScript/TypeScript libraries for asynchronous page data updates. Each page will have a distinct URL, and the routing between pages will be done server side using SpringMVC/ WebFlux. The backend will be implemented as a REST/JSON API using JSON data serialization. There will be also a real-time event streaming from the server to the web client using WebFlux and Server Sent Events (SSE)/WebSocket in order to allow the Administrator to monitor real-time position of each rented car and also give information to the customer for speed tests, charges and comparison of different models. The main user roles (actors in UML) are:
•	Anonymous User – can only view the information pages and some example car comparisons and speed tests and maybe one car’s information page.
•	Registered User (extends Registered User) – can login, filter cars, view cars, view real-time position of a vehicle and statistics, compare different models, order/rent a car, logout.
•	Operator (extends Registered User) – will be involved in maintainance of cars - can add new cars, can put cars in and out of service, are they charged(if electric) ( for a repair and after ), can also remove cars, see the Realtime positions of cars, and check charges and states of travelers, also can report frauds and other misfortune events.
•	Administrator (extends Registered User) – can manage (create, edit car and user data and delete) all Registered Cars and Users, as well as view real time Statistics For Payments – profits and losses, Test drives and Test Results.



**    2. Main Use Cases / Scenarios**
Use case name
Brief Descriptions
Actors Involved
     **   2.1. Filter and browse models and see information**
The User can filter the information by location, price, model, date and he gets suggestions for different type of cars.
Choosing one he can see information about it’s state and characteristics.
All users except Anonymous user
      **  2.2. Register**
Anonymous User can register in the system by providing a valid e-mail address, first and last name, mobile phone numbers, and choosing password. By default, all new registered users have User role. 
Administrator can add new users by entering User Data and choosing a Role (Student, Operator, or Administrator).
Anonymous User, Administrator
        **2.3. Validate user registration**
User data should be checked by sending confirmation email for identifying the user and associating him with a real person.
Administrator, Operator
       ** 2.4. Change User Data **
Registered User can view and edit her personal User Data (but not the provided id as it is used in case of damages.
Administrator can view and edit User Data of all Users and assign them Roles: Student, Operator, or Administrator.
Registered User, Administrator
        **2.5. Rent a car**
Users can rent a car by choosing the car by it’s position, model and other characteristics. User should give the date of getting the car from the chosen car station and an around date ( of maximum 2days overdue) and place to return it. Also should provide a travel region description.
User
        **2.6. Manage/ Maintain cars**
All cars are going to be added, put in (and out of ) service station and deleted. Cars will be checked when rented and monitored their real time positions. All kinds of eventual damages, frauds and policy breaking events will be displayed.
Administrator, Operator
      **  2.7. Check charges and account**
User can check his charges (which will be added according chosen car and the next charges) and account.
Registered User
     **   2.8. Monitor comparisons of cars**
Users can see real time comparisons between different cars.
User, Administrator, Operator
      **  2.9. Monitor profits and losses (Payments)**
View real time profits and losses to change charges.
Administrator, Operator

    **3. Main Views (Frontend)**
View name
Brief Descriptions
URI
      **  3.1. Index**
Presents to the Anonymous user the advantages of using the system as showing a model and providing the ability to view a sample description of a car and some tests and statistics. Mentioning the ability to compare cars.
/index
      **  3.2. Login**
A modern looking login modal.
/login
      **  3.3. Registration**
A modern looking register modal with validation fields.
/registration
        **3.4. Browse a car**
Presents a screen with wide variety of models the user can choose from and a filtering tree in the right.(location, charges...etc.)
/home
        **3.5. Car view**
Presents a view allowing the User to see the description of the car - brand, model, type of gas and other specifications.
/{carId}
        **3.6. Car tests, statistics and information**
By a button from the car view screen to see more information for test drives, statistics, charges, etc.
{carId}/Information
      **  3.7. Car comparison**
Provides ability to compare 2 models and make the choice easier.
/{carId1}_vs_{carId2}
     **   3.8. User information**
Presents ability to browse, filter and manage User information.

/userInformation/{userId} 
      **  3.9. Admin profit and losses view**
Presents in real time profits and losses of the system.
/dashboard
 **       3.10. Real time monitoring of cars position**

Presents ability to monitor real time position of the car.

/carPosition/{carId}

    **4. API Resources (Node.js Backend)**
View name
Brief Descriptions
URI
        **4.1. Users**
GET User Data for all users, and POST new User Data (Id is auto-filled by ORACS and modified entity is returned as result from POST request). Available only for Administrators.
/api/users
       ** 4.2. User**
GET, PUT, DELETE User Data for User with specified userId, according to restrictions described in UCs.
/api/users/{userId}
        **4.3. Login**
POST User Credentials (e-mail address and password) and receive a valid Security Token to use in subsequent API requests.
/api/login
       ** 4.4. Logout**
POST a logout request for ending the active session with ORACS, and invalidating the issued Security Token.
/api/logout
        **4.5. Car information**
GET Car information, and POST new cars or in/out of service (Id is auto-filled by ORACS and modified entity is returned as result from POST request), according to User's Role and identity security restrictions.
/api/cars
       ** 4.6. Car statistics**
GET, PUT, DELETE Car Statistics (including test drives, charges, etc)
/statisttics/{carId}
      **  4.7. Rent a car**
POST users request to rent a specific car with provided  information
/api/order/{orderId}
        **4.8. Add, Edit, Remove a car**
GET, PUT, DELETE Car Data with specified carId.
/api/cars/{carId}
        **4.9. Monitor cars **
GET Car Results for specific car by id, and POST new Car Information result as displaying diagrams and test drive results(how?) (Id is auto-filled by ORACS and modified entity is returned as result from POST request).
/api/cars/information/{carId}
    **    4.10. Monitor profits and losses**
GET profit and losses results in diagram charts.
/api/profitAndLosses
        **4.11. Active orders**
SSE event streaming of Cars’ renting status on currently active Cars.
/api/active-rents
