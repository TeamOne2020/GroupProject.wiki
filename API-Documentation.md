The current list of API calls and data models listed below: 

## _**US Menu API**_

US Menu API, also titled XYZ Menu API is a "freemium" restaurant database hosted on RapidAPI. Link below: <br />
[https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703](https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703)

**GET Restaurant By State:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/state/WA");`

**GET Restaurant By ZIP:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/zip_code/90210");`

**GET Restaurant By ID:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/search/ids");`

**GET Restaurant By Field:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/search/fields");`

**GET Menu Items:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurant/%7Bid%7D/menuitems");`