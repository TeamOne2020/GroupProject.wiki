The current list of API calls and data models listed below: 

## _**US Menu API**_

US Menu API, also titled XYZ Menu API is a "freemium" restaurant database hosted on RapidAPI. <br />
We began all API testing using this resource, until transitioning to a related resource: Documenu API. 


Legacy Link: <br />
[https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703](https://rapidapi.com/restaurantmenus/api/us-restaurant-menus?endpoint=apiendpoint_1a3a66d7-82b0-4e76-aa71-a61b44466703)

## _**Documenu API**_

Related to the previously used US Menu API, this database was launched during the course of this project and builds on <br />
the elements of that API. We transitioned over once realized that this API allowed for more query inputs and simplified our fetch functionality. <br />
The most important new query selection was the fullmenu bool variable, which allows us to only display restaurants with recorded menus. 

Link: <br />
https://documenu.com/

**GET Restaurant By State:**

**`fetch("https://api.documenu.com/v2/restaurants/state/WA?page=1&size=10&fullmenu=true&exact=true&key=xxxxxxx`**

**Response** (Raw Output):

`"result":{6 items` <br/>
`"totalResults":7329`<br/>
`"data":[25 items`<br/>
`0:`<br/>
`{10 items`<br/>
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

**Response** (Formatted):

Total Results: 7329<br/>
Page: 1<br/>
Array Element: 0<br/>
Longitude: -122.21098<br/>
Lattitude: 47.707401<br/>
Hours: "NA"<br/>
Address: 9758 Ne 119th Way KIRKLAND, WA 98034<br/>
Restaurant phone:(425) 307-1122<br/>
Restaurant ID:309060<br/>
Price Range": $$$<br/>
Cuisines: American, Pizza, Salads, Wings<br/>
Name: Garlic Jim's Famous Gourmet Pizza<br/>

**GET Restaurant By ZIP:**

**`fetch("https://api.documenu.com/v2/restaurants/zip_code/98015?page=1&size=10&fullmenu=true&exact=true&key=xxxxxxx`**

**Response** (Raw Output):

`"result":{6 items`<br/>
`"totalResults":156`<br/>
`"data":[25 items`<br/>
`0:{10 items`<br/>
`"geo":{...}2 items`<br/>
`"hours":" "`<br/>
`"address":{10 items`<br/>
`"city":"Beverly Hills"`<br/>
`"formatted":413 N Bedford Dr Beverly Hills, CA 90210`<br/>
`"street":"413 N Bedford Dr"`<br/>
`"state":"CA"`<br/>
`"postal_code":"90210"`<br/>
`}`<br/>
`"restaurant_phone":"(424) 285-8874"`<br/>
`"restaurant_id":389069`<br/>
`"price_range":"$$"`<br/>
`"menus":[]0 items`<br/>
`"price_range_100":2`<br/>
`"cuisines":[2 items`<br/>
`0:"Coffee &amp; Tea"`<br/>
`1:"Sandwiches"`<br/>
`]`<br/>
`"restaurant_name":"Comoncy"`<br/>
`}`<br/>

**Response** (Formatted):

Total Results: 133<br/>
Page: 1<br/>
Array Element: 0<br/>
Longitude: -118.405348<br/>
Lattitude: 34.06808<br/>
Hours: ""Mon-Fri: 9am-5pm Sat: 9am-5pm"<br/>
Address: 413 N Bedford Dr Beverly Hills, CA 90210<br/>
Restaurant phone:(424) 285-8874<br/>
Restaurant ID:389069<br/>
Price Range": $$<br/>
Cuisines: Coffee &amp; Tea, Sandwiches<br/>
Name: Comoncy<br/>

**GET Restaurant By Category:**

**`fetch("https://api.documenu.com/v2/menuitems/search/geo/lat=/lon=/search=chicken?page=1&size=10&fullmenu=true&exact=true&key=xxxxxxx`**

**Response** (Raw Output):

`"result":{6 items`<br/>
`"totalResults":463`<br/>
`"data":[25 items`<br/>
`0:{10 items`<br/>
`"geo":{...}2 items`<br/>
`"hours":" "`<br/>
`"address":{10 items`<br/>
`"city":"Sarasota"`<br/>
`"formatted":5446 Fruitville Road Sarasota, FL 34232`<br/>
`"street":"5446 Fruitville Road"`<br/>
`"state":"FL"`<br/>
`"postal_code":"34232"`<br/>
`}`<br/>
`"restaurant_phone":"(424) 285-8874"`<br/>
`"restaurant_id":389069`<br/>
`"price_range":"$$"`<br/>
`"menus":[]0 items`<br/>
`"price_range_100":3`<br/>
`"cuisines":[2 items`<br/>
`0:"Fried Chicken; Chicken Brisket"`<br/>
`1:"Chicken Soup"`<br/>
`]`<br/>
`"restaurant_name":"Argo Pub"`<br/>
`}`<br/>

**Response** (Formatted):

Total Results: 463<br/>
Page: 1<br/>
Array Element: 0<br/>
Address: 5446 Fruitville Road Sarasota, FL 34232<br/>
Restaurant phone:(453) 246-2076<br/>
Restaurant ID:381866<br/>
Price Range": $$$<br/>
Cuisines: Fried Chicken, Chicken Brisket, Chicken Soup<br/>
Name: Argo Pub<br/>

**GET Restaurant ID Search:**

**`fetch("https://api.documenu.com/v2/restaurant/47689903117410820?page=1&size=10&fullmenu=true&exact=true&key=xxxxxxx`**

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

**Response**

`"data":[25 items`<br/>
`0:{14 items`<br/>
`"address":{...}5 items`<br/>
`"cuisines":[...]3 items`<br/>
`"geo":{...}2 items`<br/>
`"menu_item_name":"Grilled Chicken Sandwich"`
`"item_id":1274122903`<br/>
`"menu_item_description":"all-white breast fried chicken grilled to perfection and served with lettuce, tomato and mayonnaise"`<br/>
`"menu_item_pricing":[1 item`<br/>
`0:{3 items`<br/>
`"currency":"USD"`<br/>
`"price":2.99`<br/>
`"priceString":".29"`<br/>
`}`<br/>
`]`<br/>
`"price_range":""`<br/>
`"restaurant_hours":""`<br/>
`"restaurant_id":168494`<br/>
`"restaurant_name":"Dairy Queen"`<br/>
`"restaurant_phone":"(989) 354-7056"`<br/>
`"subsection":"Sandwiches,Chicken,Hot Eats"`<br/>
`"subsection_description":" "`<br/>

**Response** (Formatted):

Total Results: 77<br/>
Page: 1<br/>
Array Element: 0<br/>
Restaurant Name: Dairy Queen<br/>
Restaurant Phone:(989) 354-7056<br/>
Menu Item Name: Grilled Chicken Sandwich<br/>
Menu Item Description: All-white breast fried chicken grilled to perfection and served with lettuce, tomato, and mayonnaise.<br/>
Menu Subsection: Sandwiches, Chicken, Hot Eats<br/>
Price Range": $<br/>
Price: $2.99<br/>