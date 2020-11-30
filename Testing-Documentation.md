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

_**Test Results**_

Does the code work?  System tests while coding functionality, unit, and integration.<br/>
Does the working code solve the use case? Acceptance tests to meet initial user requirement (use case solution)

_**Test For Current Restaurant Info Test Branch**_

Launch Program - // Two prompt messages should appear in the center of the window. Input any number for the page number, and any number for the array number. If a string is added, the API will not recognize it. 

View Program // The page should display the API page/array element at the bottom along with a search feature and two buttons.

Enter int in the page search feature // Reloads page, feature not implemented yet.

Press the Next Array button // new array element loads on the page.

Press the Next Page button // no action, not implemented yet.


