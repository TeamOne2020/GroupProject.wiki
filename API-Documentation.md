The current list of API calls and data models listed below: 

**US Menu API**

GET Restaurant By State --
`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/state/WA");`
<br/>
GET Restaurant By Zip --
`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/zip_code/90210");`
<br/>
GET Restaurant By ID --
`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/search/ids");`
<br/>
GET Restaurant By Field --
`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/search/fields");`
<br/>
GET Menu Items -- 
`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurant/%7Bid%7D/menuitems");`