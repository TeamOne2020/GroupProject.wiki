The current list of API calls and data models listed below: 

## _**US Menu API**_

US Menu API, also titled XYZ Menu API is a "freemium" restaurant database hosted on RapidAPI. Link below: <br />
[https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703](https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703)

**GET Restaurant By State:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/state/WA");`

Response:

`"result":{6 items` <br/>
`"totalResults":7329`<br/>
`"data":[25 items`<br/>
`0:{10 items`<br/>
`"geo":{2 items`<br/>
`"lon":-122.21098`<br/>
`"lat":47.707401`<br/>
`}`<br/>
`"hours":""`<br/>
`"address":{5 items`<br/>
`"city":"KIRKLAND"`<br/>
`"formatted":"9758 Ne 119th Way KIRKLAND, WA 98034"`<br/>
`"street":"9758 Ne 119th Way"`<br/>
`"state":"WA"`<br/>
`"postal_code":"98034"`<br/>
`}`<br/>
`"restaurant_phone":"(425) 307-1122"`<br/>
`"restaurant_id":309060`<br/>
`"price_range":"$$$"`<br/>
`"menus":[]0 items`<br/>
`"price_range_100":3`<br/>
`"cuisines":[...]4 items`<br/>
`"restaurant_name":"Garlic Jim's Famous Gourmet Pizza"`<br/>
`}`<br/>

**GET Restaurant By ZIP:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/zip_code/90210");`

Result:

`"result":{6 items`<br/>
`"totalResults":156`<br/>
`"data":[25 items`<br/>
`0:{10 items`<br/>
`"geo":{...}2 items`<br/>
`"hours":" "`<br/>
`"address":{5 items`<br/>
`"city":"SEATTLE"`<br/>
`"formatted":"2650 Ne University Vlg SEATTLE, WA 98105"`<br/>
`"street":"2650 Ne University Vlg"`<br/>
`"state":"WA"`<br/>
`"postal_code":"98105"`<br/>
`}`<br/>
`"restaurant_phone":"(206) 525-3565"`<br/>
`"restaurant_id":57797`<br/>
`"price_range":"$$"`<br/>
`"menus":[]0 items`<br/>
`"price_range_100":2`<br/>
`"cuisines":[2 items`<br/>
`0:"American"`<br/>
`1:"Pub Food"`<br/>
`]`<br/>
`"restaurant_name":"The Ram Restaurant and Brewery"`<br/>
`}`<br/>

**GET Restaurant ID Search:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurants/search/ids");`

Response:
`{1 item`<br/>
`"result":{6 items`<br/>
`"totalResults":823`<br/>
`"data":{1 item`<br/>
`"restaurant_ids":[100 items`<br/>
`0:357203`<br/>
`1:250275`<br/>
`2:401244`<br/>
`3:250274`<br/>
`4:297188`<br/>
`5:150737`<br/>
`etc...`<br/>

**GET Menu Items:**

`var req = unirest("GET", "https://us-restaurant-menus.p.rapidapi.com/restaurant/%7Bid%7D/menuitems");`

Result:

`"data":[25 items`<br/>
`0:{14 items`<br/>
`"address":{...}5 items`<br/>
`"cuisines":[...]3 items`<br/>
`"geo":{...}2 items`<br/>
`"item_id":1274122903`<br/>
`"menu_item_description":"chicken, shredded cheddar cheese, bacon, bits and tomatoes"`<br/>
`"menu_item_name":"Grilled Chicken Salad "`<br/>
`"menu_item_pricing":[1 item`<br/>
`0:{3 items`<br/>
`"currency":"USD"`<br/>
`"price":4.29`<br/>
`"priceString":".29"`<br/>
`}`<br/>
`]`<br/>
`"price_range":""`<br/>
`"restaurant_hours":""`<br/>
`"restaurant_id":168494`<br/>
`"restaurant_name":"Dairy Queen"`<br/>
`"restaurant_phone":"(989) 354-7056"`<br/>
`"subsection":"Hot Eats - Salads"`<br/>
`"subsection_description":" "`<br/>