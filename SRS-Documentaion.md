## _**Project Statement**_

This app is created to provide users with detailed information on restaurant menus, compiling the latest menu information, from small local start-ups to huge restaurant franchises.   

There are currently few mainstream resources for users to have a one-stop app that allows them to see detailed menus, including price, photos, reviews, etc. This app could become a great tool for users trying new locations, as well as a resource for restaurants to attract more customers. 

## _**Scope and Scale**_

This app is designed to be a functional, user-focused online menu. After the user opens the app, they can explore a variety of restaurants by location, name, restaurant category, ratings, etc. The restaurant and menu data would be accessed using Open Menu API, the largest and most thorough database of standardized restaurant cataloging. The user is then given a number of restaurant options based on their search and can open any specific option to see their menus and additional information. Menus are broken up into category tabs, with menu items in a list view containing photos, a description, price, etc. The additional information section will include links to external content like the restaurant website, reservations page, or a directions link.  

While the foundations of the app may seem rather simplistic, the purpose of the app is to have a clean and minimalistic design. And while outside of our current scope, there are many ways that the user experience could be improved. While it’s always a possibility to expand the scope, one direction that I don’t want this app to take is becoming a direct delivery service similar to Uber Eats or Door Dash, as the apps primary function should be a menu resource. 

## _**User Narrative**_

The user has decided to go out on their lunch break and sees that there are several similar fast food places nearby. Unfamiliar with all of the menu items and prices for the various fast food places the user decides to open the app and arrives at the home screen. The home screen allows them to choose from a variety of search options, as well as a few featured restaurants that the app recommends the user. The user isn’t interested in the featured restaurants at the moment and decides to search between the menus of the local restaurants. The user can search for restaurants based on proximity, cuisine category, ratings, open hours, etc. Once they select a search filter, the user will be displayed a vertically scrolling list of restaurants matching the search criteria. In this case, the user searches by proximity and using their GPS data or Zipcode, are able to quickly get a list of the nearby fast-food restaurants. The user selects on their desired restaurant from the list view and an expanded view is brought up featuring the restaurant’s menu, as well as additional external information. From there the user decides to search between the various restaurant burgers and compares the items between two or three different locations. He decides on his preference and can now go confidently into the restaurant knowing their order ahead of time. 

## _**System Technical Specification**_

1. When the URL foodies.com receives a request for the menu program, the system will launch the program home page.
1. The program allows the user to select a recommended restaurant or allows them to search from an array of categories, including searching by name, proximity, etc.
1. If the user selects to view a recommended restaurant, the program will fetch a completely random restaurant to the user and allow them to proceed to the menu or restaurant info options. 
1. Upon selecting a search category the system will display available search features. 
1. After the user selects a specific search feature the program will fetch the search results from the Open Restaurant API and display them.
1. The system presents all available restaurants that fit the search requirements.
1. The system allows the user to select an internal view of individual restaurants.
1. The system accesses the menu and restaurant info calls for the selected restaurant. 
1. The system displays menu and restaurant info on the HTML page, with HTML and CSS styles built-in. 
1. The system allows users to navigate between various pages. 

## _**List of steps**_

1.	Launch Site
2.	Enter Home Screen 
3.	View featured restaurants or browse by the selected category.
4.	Decide on the browsing category
5.	View the list of restaurants. 
6.	Select a restaurant and see a detailed view. 
7.	View restaurant’s menu categories and items, or restaurants external information.
8.	Decide to progress to restaurant external links or return to the list.
9.	Close the app. 

_**Test Plan**_

| Requirement       | Test       | 
| ------------- |:-------------|
| 1.	Launch Site           | Does the website open and load to the home screen? |
| - | Does the HTML load before the Javascript?  |  
| 2.	Home Screen           | Does the home page feature recommended restaurants and the searching tools?|
| - | Does the recommended restaurant change once the website is reloaded?  |  
|3.	Browse Restaurants    | Can you search the restaurants by different categories, does the site pull the correct results from the API? | 
| 4.	Select the Restaurants    | Can you select a restaurant from the list view and open a detailed view? | 
| 5.	Menu Info and Navigation  | Does the selected restaurant’s menu items load properly? | 
| 6.	Restaurant Info           | Is the restaurant info correct and accessible?  |
| - | Does the restaurant info page allow you to access the menu items page?  |
| - | Does reloading the page keep the API results loaded?  | 
| 7.	Menu Info                 | Is the restaurant menu correctly fetched from the API? |
| - | Does the menu page display all menu items at once? |  
| - | Does the menu page allow you to access the restaurant info page? |
| - | When API is missing menu items, is a user message displayed? | 
| 8.	Navigation handling       | Can you move between the detailed view back to the list view? | 


## _**System Technical Requirments**_

**Hardware Requirements**

The user has to have a web-enabled device that can open our menu program.

The user must have a downloaded browser capable of reading a web page, created in HTML/CSS/Javascript languages.

The user must have stable access to an internet connection.

Users must have GPS enabled for specific program functionality. 

**Order of Operation**
1. The application should have a home page that offers two restaurant search options: random and by preference. 
1. The application should offer a random restaurant if the user chooses the recommended restaurant. 
1. The application should transfer users to the page with search options. 
1. The search options page should give a choice of what type of search the user prefers: Search by category, search by price, search by location, search by name.   
1. Search by category option should include category names: Pizza, Burgers, Salads, Tacos, Vegan, Steak, Fast Food. 
1. Search by price option should include the minimum price and maximum price field to fill out. 
1. Search by location option should allow users to use the GPS systems and enter the location. 
1. Search by Name option should allow users to enter the preferred restaurant name. 
1. After the User fills the preferences, the application should list the restaurants that match the preferences. 
1. The application should provide a menu and information about restaurants after the restaurant would be chosen.  
1. Each page should have a “back” option to return to the previous page.

## _**Tables and Diagrams**_

_**Activity Flow Diagram**_
![](https://github.com/TeamOne2020/Images/blob/master/ActivityFlowDiagram.png)

_**Use Case Scenario**_
![](https://github.com/TeamOne2020/Images/blob/master/UseCaseScinario.png)

_**Class Diagrams**_<br/>
![](https://github.com/TeamOne2020/Images/blob/master/ClassDiagram.png)

_**Sequence Diagrams**_<br/>
![](https://github.com/TeamOne2020/Images/blob/master/sequenceDiagramUpdate.JPG)

_**ERD Diagram**_
![](https://github.com/TeamOne2020/Images/blob/master/ERD_Diagram.PNG)

_**State Diagram**_
![](https://github.com/TeamOne2020/Images/blob/master/State_Diagram.PNG)

_**Preliminary Interface Designs.**_
![](https://github.com/TeamOne2020/Images/blob/master/Menu%20App.png)

_**CRC Diagram**_

| Class     | Collaborator      | Responsibility |
| ------------- |:-------------|:-------------|
| User | Device Settings |  Receives the users display data   |
|      |Navigation       | Load new page elements   |
||-|-|
|Search  |Search Category|Retives search categories|
|        |Search Options| Displays search results |
||-|-|
|Restaurant   |Restaurant Info  | Displays restaurant info in the search limited view|
|  |Menu Info  |Creates a template for the restaurant menu |
|  |External Links|Displays restaurant info in the search expanded view|
||-|-|
| External Info | Restaurant Class |Displays menu for specific restaurant  |
|  | Restaurant API |Displays specific expanded info view for a selected restaurant |
||-|-|
| Menu |Menu API Library| Accesses the Menu API for a selected restaurant |
|  | Restaurant Class |Displays the Menu API in an organized method.   |

_**TOR Diagram**_
| Task     | Object   | Responsibility |
| ------------- |:-------------|:-------------|
|Retive users display data|displaySettings()|Configure the program display and layout based on users' device settings.|
|Load new page elements|movePage()|Determine that the user navigates to various parts of the program.|
|Retives search categories|search()|Return the program search options, including search by name or various categories.|
|Displays search results|displaySearch()|Modify the results of the search based on a search category|
|Displays restaurant info in the search limited view|limitedInfo()|Return restaurant info in both the limited and expanded views to the user|
|Creates a template for the restaurant menu|returnMenu()|Return the Menu API's menu information|
|Displays restaurant info in the search expanded view|expandedInfo()|Return a selected restaurant's public info|
|Displays menu for specific restaurant|returnMenu(displaySearch)|Collaberate with the previous restaurant class to select specific API info|
|Displays specific expanded info view for a selected restaurant|expandedInfo(displaySearch)|Retrive useful info including open hours, phone, etc.|
|Accesses the Menu API for a selected restaurant|menu API (displaySearch, search)|Access the menu API's library|
|Displays the Menu API in an organized method.|returnMenu(displaySearch)|Collaberate with the previous restaurant class to select specific Menu API info|
