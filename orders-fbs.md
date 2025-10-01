---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/orders-fbs
crawled_at: 2025-10-01T11:31:22.792056
---

  * General
  * Product Management
  * FBS Orders
    * FBS Assembly Orders
    * FBS Metadata
    * FBS Supplies
    * FBS Passes
  * DBW Orders
  * DBS Orders
  * In-Store Pickup Orders
  * FBW Supplies
  * Marketing and Promotions
  * Customer Communication
  * Pricing Plans
  * Analytics and Data
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * FBS Orders
  * FBS Assembly Orders
    * getGet new assembly orders/api/v3/orders/new
    * getGet assembly orders/api/v3/orders
    * postGet assembly orders statuses/api/v3/orders/status
    * getGet all assembly orders for re-shipment/api/v3/supplies/orders/reshipment
    * patchCancel the assembly order/api/v3/orders/{orderId}/cancel
    * postGet assembly orders stickers/api/v3/orders/stickers
    * postGet a list of links to stickers that are required for cross-bordering/api/v3/files/orders/external-stickers
    * postStatus history for cross-border orders/api/v3/orders/status/history
    * postOrders with client information/api/v3/orders/client
  * FBS Metadata
    * getGet assembly order metadata/api/v3/orders/{orderId}/meta
    * delDelete assembly order metadata/api/v3/orders/{orderId}/meta
    * putAdd Data Matrix code to the assembly order/api/v3/orders/{orderId}/meta/sgtin
    * putAdd UIN (unique identification number) to the assembly order/api/v3/orders/{orderId}/meta/uin
    * putAdd IMEI to the assembly order/api/v3/orders/{orderId}/meta/imei
    * putAdd GTIN to the assembly order/api/v3/orders/{orderId}/meta/gtin
    * putAdd expiration date to the assembly order/api/v3/orders/{orderId}/meta/expiration
  * FBS Supplies
    * postCreate a new supply/api/v3/supplies
    * getGet a supplies list/api/v3/supplies
    * patchAdd the assembly order to the supply/api/v3/supplies/{supplyId}/orders/{orderId}
    * getGet supply details/api/v3/supplies/{supplyId}
    * delDelete the supply/api/v3/supplies/{supplyId}
    * getGet the supply orders/api/v3/supplies/{supplyId}/orders
    * patchMove the supply to the delivery/api/v3/supplies/{supplyId}/deliver
    * getGet the supply QR code/api/v3/supplies/{supplyId}/barcode
    * getGet supply boxes list/api/v3/supplies/{supplyId}/trbx
    * postAdd boxes to the supply/api/v3/supplies/{supplyId}/trbx
    * delDelete boxes from the supply/api/v3/supplies/{supplyId}/trbx
    * postGet the supply box QR code stickers/api/v3/supplies/{supplyId}/trbx/stickers
  * FBS Passes
    * getGet offices for pass/api/v3/passes/offices
    * getGet passes/api/v3/passes
    * postCreate pass/api/v3/passes
    * putUpdate pass/api/v3/passes/{passId}
    * delDelete the pass/api/v3/passes/{passId}


# FBS Orders (order)
Management of Orders, deliveries, warehouses, and passes   

**Methods for working with assembly orders of the DBW model (Delivery by Wildberries) are now in a[separate environment](https://dev.wildberries.ru/en/release-notes?id=312). **
#  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Orders)FBS Orders
Management of Orders, deliveries, warehouses, and passes   

**Methods for working with assembly orders of the DBW model (Delivery by Wildberries) are now in a[separate environment](https://dev.wildberries.ru/en/release-notes?id=312). **
#  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders)FBS Assembly Orders
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1new/get)Get new assembly orders /api/v3/orders/new
gethttps://marketplace-api.wildberries.ru/api/v3/orders/new
https://marketplace-api.wildberries.ru/api/v3/orders/new
Method description
Returns a list of all new assembly orders
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
### Responses
**200 **
Success
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Response samples
  * 200
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    *  { 
      *  "address": { 
        *  "fullAddress": "Chelyabinsk Region, Chelyabinsk, 51st Arabkir Street, Building 10A, Apartment 42", 
 
        *  "longitude": 44.519068, 
 
        *  "latitude": 40.20192 
  }, 
 
      *  "ddate": "17.05.2024", 
 
      *  "salePrice": 504600, 
 
      *  "requiredMeta": [
        * "uin"
 ], 
 
      *  "deliveryType": "fbs", 
 
      *  "comment": "Упакуйте в плёнку, пожалуйста", 
 
      *  "scanPrice": null, 
 
      *  "orderUid": "165918930_629fbc924b984618a44354475ca58675", 
 
      *  "article": "one-ring-7548", 
 
      *  "colorCode": "RAL 3017", 
 
      *  "rid": "f884001e44e511edb8780242ac120002", 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "offices": [
        * "Калуга"
 ], 
 
      *  "skus": [
        * "6665956397512"
 ], 
 
      *  "id": 13833711, 
 
      *  "warehouseId": 658434, 
 
      *  "officeId": 123, 
 
      *  "nmId": 123456789, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 1014, 
 
      *  "finalPrice": 1014, 
 
      *  "convertedPrice": 28322, 
 
      *  "convertedFinalPrice": 1014, 
 
      *  "currencyCode": 933, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "cargoType": 1, 
 
      *  "isZeroOrder": false, 
 
      *  "options": {
        *  "isB2b": true 
 } 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders/get)Get assembly orders /api/v3/orders
gethttps://marketplace-api.wildberries.ru/api/v3/orders
https://marketplace-api.wildberries.ru/api/v3/orders
Method description
Returns assembly orders information without current status.   
You can get data for a specified period, maximum of 30 calendar days per request.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer [ 1 .. 1000 ] Pagination parameter. Sets the limit for the amount of data returned.  
---|---  
nextrequired |  integer <int64> Pagination parameter. Sets the value from which to retrieve the next batch. It should start at 0 to get the full list of data. For the subsequent requests, you must take the value from the `next` field in the response.  
dateFrom |  integer Period start date in Unix timestamp format. By default date is 30 days before the request  
dateTo |  integer Period end date in Unix timestamp format  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "next": 13833711, 
 
  *  "orders": [
    *  { 
      *  "address": { 
        *  "fullAddress": "Chelyabinsk Region, Chelyabinsk, 51st Arabkir Street, Building 10A, Apartment 42", 
 
        *  "longitude": 44.519068, 
 
        *  "latitude": 40.20192 
  }, 
 
      *  "scanPrice": 1500, 
 
      *  "deliveryType": "fbs", 
 
      *  "supplyId": "WB-GI-92937123", 
 
      *  "orderUid": "165918930_629fbc924b984618a44354475ca58675", 
 
      *  "article": "one-ring-7548", 
 
      *  "colorCode": "RAL 3017", 
 
      *  "rid": "f884001e44e511edb8780242ac120002", 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "offices": [
        * "Kaluga"
 ], 
 
      *  "skus": [
        * "6665956397512"
 ], 
 
      *  "id": 13833711, 
 
      *  "warehouseId": 658434, 
 
      *  "officeId": 123, 
 
      *  "nmId": 12345678, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 1014, 
 
      *  "convertedPrice": 28322, 
 
      *  "currencyCode": 933, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "cargoType": 1, 
 
      *  "comment": "Упакуйте в плёнку, пожалуйста", 
 
      *  "isZeroOrder": false, 
 
      *  "options": {
        *  "isB2b": true 
 } 
  } 
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1status/post)Get assembly orders statuses /api/v3/orders/status
posthttps://marketplace-api.wildberries.ru/api/v3/orders/status
https://marketplace-api.wildberries.ru/api/v3/orders/status
Method description
Returns the statuses of assembly orders from the request.
`supplierStatus` is a status of an assembly order. Its change is always triggered only by the supplier.  

Possible values of `supplierStatus`:
Status | Description | How to move the assembly orders to this status  
---|---|---  
`new` | **New order** |   
`confirm` |  **In assembly**   
For delivery by Wildberries `fbs` | [Add assembly orders to the supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/Supplies-FBS/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1orders~1%7BorderId%7D/patch)  
`complete` |  **In delivery**   
For delivery by Wildberries `fbs` and by WB courier `wbgo` | For `fbs` — [transfer the supply to delivery](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/Supplies-FBS/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1deliver/patch)   
For `wbgo` — [transfer the assembly orders to delivery](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/WB-Courier-Delivery-\(DBW\)/paths/~1api~1v3~1orders~1%7BorderId%7D~1assemble/patch)  
`cancel` | **Canceled by seller** | [Cancel the order](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/Assembly-Orders/paths/~1api~1v3~1orders~1%7BorderId%7D~1cancel/patch)  
`receive` |  **Received by the buyer**  
For WB courier `wbgo` | The status changes automatically  
`reject` |  **Buyer rejection upon receipt**  
For WB courier `wbgo` | The status changes automatically  
`wbStatus` — is a status of an order on the Wildberries side.
Possible values for this field are:
  * `waiting` — the supplier confirmed the order, and the Wildberries has not received it yet
  * `sorted` — the Wildberries warehouse sorted the order
  * `sold` — the order is sold
  * `canceled` — the supplier canceled the order
  * `canceled_by_client` — the buyer canceled the order upon receipt
  * `declined_by_client` — the buyer canceled the order in the first hour   
Cancellation is available to the buyer in the first hour from the moment of order, if the order is not transferred to confirm status.
  * `defect` — cancellation of the order due to a defect
  * `ready_for_pickup` — the assembly orders came at pickup point and waiting for the client
  * `postponed_delivery` — courier delivery is postponed


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
ordersrequired |  Array of integers <int64> [ 1 .. 1000 ] items [ items <int64 > ] List of assembly order IDs  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    * 5632423
 ] 

 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    *  { 
      *  "id": 5632423, 
 
      *  "supplierStatus": "new", 
 
      *  "wbStatus": "waiting" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1supplies~1orders~1reshipment/get)Get all assembly orders for re-shipment /api/v3/supplies/orders/reshipment
gethttps://marketplace-api.wildberries.ru/api/v3/supplies/orders/reshipment
https://marketplace-api.wildberries.ru/api/v3/supplies/orders/reshipment
Method description
Returns all assembly orders that require re-shipment
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    *  { 
      *  "supplyID": "WB-GI-1234567", 
 
      *  "orderID": 5632423 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1{orderId}~1cancel/patch)Cancel the assembly order /api/v3/orders/{orderId}/cancel
patchhttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/cancel
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/cancel
Method description
Moves the assembly orders to `cancel` ("Canceled by the supplier") status.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
### Responses
**204 **
Canceled
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**409 **
Error updating a status
**429 **
Too many requests
### Response samples
  * 400
  * 401
  * 403
  * 404
  * 409
  * 429


Content type
application/json
Copy
`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "Передан некорректный параметр" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1stickers/post)Get assembly orders stickers /api/v3/orders/stickers
posthttps://marketplace-api.wildberries.ru/api/v3/orders/stickers
https://marketplace-api.wildberries.ru/api/v3/orders/stickers
Method description
Returns a list of stickers according to the requested assembly orders. You can request a sticker in `svg`, `zplv` (vertical), `zplh` (horizontal) and `png` formats.
**Method limitations** :
  * You cannot request more than 100 stickers at a time (no more than 100 assembly orders IDs in a request).
  * The method returns stickers only for assembly orders that are in assembly (in `confirm` status).
  * Available dimensions:
    * 580x400 px, with parameters `width` = 58, `height` = 40
    * 400x300 px, with parameters `width` = 40, `height` = 30


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### query Parameters
typerequired |  string Enum: "svg" "zplv" "zplh" "png" Sticker format  
---|---  
widthrequired |  integer Enum: 58 40 Sticker width  
heightrequired |  integer Enum: 40 30 Sticker height  
##### Request Body schema: application/json
orders |  Array of integers <int64> [ 1 .. 100 ] items [ items <int64 > ] List of assembly order IDs  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    * 5346346
 ] 

 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "stickers": [
    *  { 
      *  "orderId": 5346346, 
 
      *  "partA": "231648", 
 
      *  "partB": "9753", 
 
      *  "barcode": "!uKEtQZVx", 
 
      *  "file": "PD94bWwgdmVyc2lvbj0iMS4wIj8+CjwhLS0gR2VuZXJhdGVkIGJ5IFNWR28gLS0+Cjxzdmcgd2lkdGg9IjQwMCIgaGVpZ2h0PSIzMDAiCiAgICAgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIgogICAgIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIj4KPHJlY3QgeD0iMCIgeT0iMCIgd2lkdGg9IjQwMCIgaGVpZQiIGhlaWdodD0iMTcwIiBzdHlsZT0iZmlsbDpibGFjayIgLz4KPHJlY3QgeD0iMzE4IiB5PSIyMCIgd2lkdGg9IjYiIGhlaWdodD0iMTcwIiBzdHlsZT0iZmlsbDpibGFjayIgLz4KPHJlY3QgeD0iMzI2IiB5PSIyMCIgd2lkdGg9IjIiIGhlaWdodD0iMTcwIiBzdHlsZT0iZmlsbDpibGFjayIgLz4KPHJlY3QgeD0iMzMwIiB5PSIyMCIgd2lkdGg9IjQiIGhlaWdodD0iMTcwIiBzdHlsZT0iZmlsbDpibGFjayIgLz4KPHJlY3QgeD0iMjAiIHk9IjIwMCIgd2lkdGg9IjM1MCIgaGVpZ2h0PSI5MCIgc3R5bGU9ImZpbGw6YmxhY2siIC8+Cjx0ZXh0IHg9IjMwIiB5PSIyNDAiIHN0eWxlPSJmaWxsOndoaXRlO2ZvbnQtc2l6ZTozMHB0O3RleHQtYW5jaG9yOnN0YXJ0IiA+MjMxNjQ4PC90ZXh0Pgo8dGV4dCB4PSIzNTAiIHk9IjI3MCIgc3R5bGU9ImZpbGw6d2hpdGU7Zm9udC1zaXplOjUwcHQ7dGV4dC1hbmNob3I6ZW5kIiA+OTc1MzwvdGV4dD4KPC9zdmc+Cg==" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1files~1orders~1external-stickers/post)Get a list of links to stickers that are required for cross-bordering /api/v3/files/orders/external-stickers
posthttps://marketplace-api.wildberries.ru/api/v3/files/orders/external-stickers
https://marketplace-api.wildberries.ru/api/v3/files/orders/external-stickers
Method description
Returns a list of links to stickers that are required for cross-bordering.
**Method limitations** :
  * You cannot request more than 100 stickers at a time (no more than 100 assembly order IDs in a request).
  * The method returns stickers only for assembly orders that are in delivery (in `complete` status).


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
orders |  Array of integers <int64> [ 1 .. 100 ] items [ items <int64 > ] List of assembly order IDs  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    * 5346346
 ] 

 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "stickers": [
    *  { 
      *  "orderID": 5346346, 
 
      *  "url": "", 
 
      *  "parcelID": "WB0000000001" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1status~1history/post)Status history for cross-border orders /api/v3/orders/status/history
posthttps://marketplace-api.wildberries.ru/api/v3/orders/status/history
https://marketplace-api.wildberries.ru/api/v3/orders/status/history
Method description
Returns status history for cross-border orders
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
orders |  Array of integers [ 1 .. 100 ] items Assembly orders IDs  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [ 
    *  123456789,
 
    * 987654321
  ] 

 }`
### Response samples
  * 200
  * 401
  * 403
  * 404
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    *  { 
      *  "deliveryDate": "string", 
 
      *  "statuses": [
        *  { 
          *  "date": null, 
 
          *  "code": "SORTED" 
  } 
 ], 
 
      *  "orderID": 123456789 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1orders~1client/post)Orders with client information /api/v3/orders/client
posthttps://marketplace-api.wildberries.ru/api/v3/orders/client
https://marketplace-api.wildberries.ru/api/v3/orders/client
Method description
The method allows getting information about the client by assembly order ID.   
Only for cross-border orders from **Turkey**
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orders |  Array of integers Orders list  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [ 
    *  987654321,
 
    * 123456789
  ] 

 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 404
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "orders": [
    *  { 
      *  "firstName": "Иван", 
 
      *  "fullName": "Андреев Иван Васильевич", 
 
      *  "lastName": "Андреев", 
 
      *  "middleName": "Васильевич", 
 
      *  "orderID": 134567, 
 
      *  "phone": 79871234567, 
 
      *  "phoneCode": 0 
  } 
 ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata)FBS Metadata
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
With these methods, you can [get](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta/get), [delete](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta/delete) and edit the metadata of [assembly orders](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders):
  * [Data Matrix code](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1sgtin/put)
  * [UIN](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1uin/put)
  * [IMEI](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1imei/put)
  * [GTIN](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1gtin/put)
  * [Expiration date](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1expiration/put)


##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta/get)Get assembly order metadata /api/v3/orders/{orderId}/meta
gethttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta
Method description
Returns assembly order metadata.   
  
Possible metadata are:
  * `imei` — [IMEI](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1imei/put)
  * `uin` — [UIN](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1uin/put)
  * `gtin` — [GTIN](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1gtin/put)
  * `sgtin` — [Data matrix code](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1sgtin/put)
  * `expiration` — [Expiration date](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1expiration/put)


If any of the metadata objects are not returned in the response, it means that the assembly order cannot have such metadata, and they cannot be added
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
### Responses
**200 **
Success
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**429 **
Too many requests
### Response samples
  * 200
  * 401
  * 403
  * 404
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "meta": { 
    *  "imei": {
      *  "value": "123456789012345" 
 }, 
 
    *  "uin": {
      *  "value": "123456789012345" 
 }, 
 
    *  "gtin": {
      *  "value": "123456789012345" 
 }, 
 
    *  "sgtin": {
      *  "value": [
        * "123456789012345"
 ] 
 }, 
 
    *  "expiration": {
      *  "value": "12.09.2030" 
 } 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta/delete)Delete assembly order metadata /api/v3/orders/{orderId}/meta
deletehttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta
Method description
Removes all assembly order metadata values for the passed key.   
  
Possible metadata are:
  * `imei` — [IMEI](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1imei/put)
  * `uin` — [UIN](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1uin/put)
  * `gtin` — [GTIN](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1gtin/put)
  * `sgtin` — [Data matrix code](https://dev.wildberries.ru/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta~1sgtin/put)


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### query Parameters
key |  string Name of the metadata to remove (`imei`, `uin`, `gtin`, `sgtin`)  
---|---  
### Responses
**204 **
Deleted
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**409 **
Error deleting metadata
**429 **
Too many requests
### Response samples
  * 400
  * 401
  * 403
  * 409
  * 429


Content type
application/json
Example
IncorrectRequest IncorrectParameterIncorrectRequest
Copy
`{
  *  "message": "Incorrect request parameters" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta~1sgtin/put)Add Data Matrix code to the assembly order /api/v3/orders/{orderId}/meta/sgtin
puthttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/sgtin
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/sgtin
Method description
The method allows attaching a Data Matrix code 
Attaching a Data Matrix code to an assembly order is only possible if this field is returned in the response of the method [to get the metadata of the order](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta/get), and the assembly order is in the confirm status.
The loaded Data Matrix code can be retrieved through the method [to get the metadata of the order](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta/get)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
sgtins |  Array of strings [ 1 .. 24 ] items List of Data Matrix codes.  
---|---  
### Responses
**204 **
Sent
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**409 **
Error adding a Data Matrix code
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "sgtins": [
    * "1234567890123456"
 ] 

 }`
### Response samples
  * 400
  * 401
  * 403
  * 404
  * 409
  * 429


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Copy
`{
  *  "message": "Incorrect request body" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta~1uin/put)Add UIN (unique identification number) to the assembly order /api/v3/orders/{orderId}/meta/uin
puthttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/uin
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/uin
Method description
Sets the UIN for the assembly order. The assembly order can only have one UIN. You can add the code only for assembly orders in the `confirm` status.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
uinrequired |  string = 16 characters UIN  
---|---  
### Responses
**204 **
Updated
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**409 **
Error updating metadata
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "uin": "1234567890123456" 

 }`
### Response samples
  * 400
  * 401
  * 403
  * 409
  * 429


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Copy
`{
  *  "message": "Incorrect request body" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta~1imei/put)Add IMEI to the assembly order /api/v3/orders/{orderId}/meta/imei
puthttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/imei
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/imei
Method description
Sets the IMEI for the assembly order.   
  
The assembly order can have only one IMEI. If a device has two IMEIs — **IMEI** and **IMEI2** or **IMEI1** and **IMEI2** — you should only specify **IMEI** or **IMEI1**. You don't need to specify ****. You can add the code only for assembly orders in the`confirm` status.**
**
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
imeirequired |  string = 15 characters IMEI  
---|---  
### Responses
**204**
Updated
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**409**
Error updating metadata
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
  *  "imei": "123456789012345" 

 }`**
### Response samples
  * **400**
  * **401**
  * **403**
  * **409**
  * **429**


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Copy
**`{
  *  "message": "Incorrect request body" 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta~1gtin/put)Add GTIN to the assembly order /api/v3/orders/{orderId}/meta/gtin
puthttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/gtin
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/gtin
**Method description**
**
Sets the GTIN (Belarus product unique identifier) for the assembly order. The assembly order can only have one GTIN. You can add the code only for assembly orders in the `confirm` status.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
gtinrequired |  string = 13 characters GTIN  
---|---  
### Responses
**204**
Updated
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**409**
Error updating metadata
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
  *  "gtin": "1234567890123" 

 }`**
### Response samples
  * **400**
  * **401**
  * **403**
  * **409**
  * **429**


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Copy
**`{
  *  "message": "Incorrect request body" 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1{orderId}~1meta~1expiration/put)Add expiration date to the assembly order /api/v3/orders/{orderId}/meta/expiration
puthttps://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/expiration
https://marketplace-api.wildberries.ru/api/v3/orders/{orderId}/meta/expiration
**Method description**
**
Sets the expiration date for the assembly order.   
The expiration date can only be added for assembly orders that are delivered by WB and are in the `confirm` status.   
  
You can get the uploaded data in the [metadata of the assembly order](https://dev.wildberries.ru/openapi/orders-fbs#tag/FBS-Metadata/paths/~1api~1v3~1orders~1%7BorderId%7D~1meta/get).   
To change the expiration date, send a request with the new date. It is impossible to remove the expiration date from the metadata of the assembly order.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding FBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
expiration |  string <date (dd.mm.yyyy)> The date until which the product is valid. No less than 30 days from the current date.  
---|---  
### Responses
**204**
Sent
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**409**
Error updating metadata
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
  *  "expiration": "12.09.2030" 

 }`**
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **409**
  * **429**


Content type
application/json
Example
LowExpirationDate IncorrectRequestBody IncorrectRequest IncorrectParameterLowExpirationDate
**The specified expiration date is less than the allowable limit**
Copy
**`{
 
  *  "code": "LowExpirationDate", 
 
  *  "message": "Не удалось обновить срок годности. Указан срок меньше допустимого" 
 
 }`**
#  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies)FBS Supplies
**To access the methods, use a[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category **
**Work order:
  1. [Create a new supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies/post). The ID of the created supply will be returned in the format `WB-GI-1234567`.
  2. In the current new supply, [add assembly orders](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1orders~1%7BorderId%7D/patch) that you will transport to the warehouse or pickup point. When adding assembly order to the supply, they will be moved to the `confirm` status — in assembly.
  3. [Create a box in the supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1trbx/post)
  4. [Check the list of boxes](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1trbx/get)
  5. [Get the box stickers](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1trbx~1stickers/post), print them out and affix the stickers to the boxes according to the orders distributed in them.
  6. After the supply has been equipped with the necessary assembly orders, it must [be handed over for delivery](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1deliver/patch). If the supply is not handed over for delivery, accepting the first product at the pickup point will automatically close the supply. When handing over assembly order for delivery, they will automatically be assembled and moved to the `complete` status — in delivery.
  7. If a supply was scanned at the acceptance point but still has unscanned products, after a certain time, you must deliver them again. Check [all assembly order requiring reshipment at this time](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Assembly-Orders/paths/~1api~1v3~1supplies~1orders~1reshipment/get). [These assembly order can be transferred to another active supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1orders~1%7BorderId%7D/patch). The assembly order will also be moved to the `confirm` status — in assembly.


You can also:
  1. [Remove a box from the supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1trbx/delete), but only while the supply is still in assembly.
  2. [Get a list of all assembly order added to the supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1orders/get).
  3. Get information [about all the seller's supplies](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies/get) or [about a specific supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D/get).
  4. [Delete a supply](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D/delete) provided that it is active and not tied to any assembly orders.
  5. [Move assembly orders between active supplies](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1orders~1%7BorderId%7D/patch). You cannot move an assembly order from a supply that is already closed, unless it requires reshipment.
  6. [Get the supply's QR code](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D~1barcode/get) in SVG, ZPL, or PNG formats. Available only after the supply has been handed over for delivery.

**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies/post)Create a new supply /api/v3/supplies
posthttps://marketplace-api.wildberries.ru/api/v3/supplies
https://marketplace-api.wildberries.ru/api/v3/supplies
**Method description**
**
**Supplies limitations** :
  * Supplies applicable only for assembly orders in the FBS (Fulfillment by Seller) delivery.
  * All assembly orders added to supply automatically transferred from the `new` status to the `confirm` status.
  * Please note that if you will `cancel` (`Canceled by the seller`) the order, we will automatically remove it from the supply.
  * A supply can only be assembled from assembly jobs (orders) with the same dimensional type (cargoType). A new supply does not have a dimensional attribute. When the first assembly order is added to a supply, the supply acquires the dimensional attribute of that assembly order.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### Request Body schema: application/json
required
name |  string [ 1 .. 128 ] characters Supply name  
---|---  
### Responses
**201**
Created
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
  *  "name": "Some test supply" 

 }`**
### Response samples
  * **201**
  * **400**
  * **401**
  * **403**
  * **429**


Content type
application/json
Copy
**`{
  *  "id": "WB-GI-1234567" 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies/get)Get a supplies list /api/v3/supplies
gethttps://marketplace-api.wildberries.ru/api/v3/supplies
https://marketplace-api.wildberries.ru/api/v3/supplies
**Method description**
**
Returns the supply list.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### query Parameters
limitrequired |  integer [ 1 .. 1000 ] Pagination parameter. Sets the limit for the amount of data returned.  
---|---  
nextrequired |  integer <int64> Pagination parameter. Sets the value from which to retrieve the next batch. It should start at 0 to get the full list of data. For the subsequent requests, you must take the value from the `next` field in the response.  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**429**
Too many requests
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`{
 
  *  "next": 13833711, 
 
  *  "supplies": [
    *  { 
      *  "id": "WB-GI-1234567", 
 
      *  "done": true, 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "closedAt": "2022-05-04T07:56:29Z", 
 
      *  "scanDt": "2022-05-04T07:56:29Z", 
 
      *  "name": "My test supply", 
 
      *  "cargoType": 0, 
 
      *  "destinationOfficeId": 123 
  } 
 ] 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1orders~1{orderId}/patch)Add the assembly order to the supply /api/v3/supplies/{supplyId}/orders/{orderId}
patchhttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/orders/{orderId}
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/orders/{orderId}
**Method description**
**
Adds an assembly order to a supply and moves it to `confirm` status.   
It can also move the assembly order between active supplies. Or from a closed to an active supply, if the assembly order requires reshipment.
`cargoType` field [in the field](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1%7BsupplyId%7D/get).  
After that, you can only add tasks of the same dimensional type as the supply. 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for the method of **adding the assembly order to the supply** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
### Responses
**204**
The assembly order assigned to the supply
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**409**
Error adding the assembly order to the supply
**429**
Too many requests
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **409**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "Передан некорректный параметр" 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}/get)Get supply details /api/v3/supplies/{supplyId}
gethttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}
**Method description**
**
Returns supply details.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "id": "WB-GI-1234567", 
 
  *  "done": true, 
 
  *  "createdAt": "2022-05-04T07:56:29Z", 
 
  *  "closedAt": "2022-05-04T07:56:29Z", 
 
  *  "scanDt": "2022-05-04T07:56:29Z", 
 
  *  "name": "My test supply", 
 
  *  "cargoType": 0, 
 
  *  "destinationOfficeId": 123 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}/delete)Delete the supply /api/v3/supplies/{supplyId}
deletehttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}
**Method description**
**
Deleted the supply if it is active and does not contain any assembly orders.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
### Responses
**204**
Deleted
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**409**
The supply contains orders
**429**
Too many requests
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **409**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "Передан некорректный параметр" 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1orders/get)Get the supply orders /api/v3/supplies/{supplyId}/orders
gethttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/orders
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/orders
**Method description**
**
Returns assembly orders assigned to the supply.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "orders": [
    *  { 
      *  "scanPrice": null, 
 
      *  "orderUid": "165918930_629fbc924b984618a44354475ca58675", 
 
      *  "article": "one-ring-7548", 
 
      *  "colorCode": "RAL 3017", 
 
      *  "rid": "f884001e44e511edb8780242ac120002", 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "offices": [
        * "Калуга"
 ], 
 
      *  "skus": [
        * "6665956397512"
 ], 
 
      *  "id": 13833711, 
 
      *  "warehouseId": 658434, 
 
      *  "nmId": 123456789, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 1014, 
 
      *  "convertedPrice": 28322, 
 
      *  "currencyCode": 933, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "cargoType": 1, 
 
      *  "isZeroOrder": false 
  } 
 ] 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1deliver/patch)Move the supply to the delivery /api/v3/supplies/{supplyId}/deliver
patchhttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/deliver
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/deliver
**Method description**
**
Closes the supply and moves all assembly orders to `complete` (`In Delivery`) status. You cannot add any assembly orders to the supply after it is closed.
If the supply wasn't handed over for delivery, than scanning its QR code or accepting the first product will automatically close the supply.
You can transfer the supply to delivery only if it contains at least one assembly order and no empty boxes.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
### Responses
**204**
The supply moved to the delivery
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**409**
Error closing supply
**429**
Too many requests
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **409**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "Передан некорректный параметр" 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1barcode/get)Get the supply QR code /api/v3/supplies/{supplyId}/barcode
gethttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/barcode
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/barcode
**Method description**
**
Returns the QR code in svg, zplv (vertical), zplh (horizontal), png.   
Available only after the supply has been transferred to the delivery. Available dimensions:
    580x400 px 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests **
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
##### query Parameters
typerequired |  string Enum: "svg" "zplv" "zplh" "png" Sticker format  
---|---  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**409**
Error requesting data
**429**
Too many requests
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **404**
  * **409**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "barcode": "WB-GI-12345678", 
 
  *  "file": "U3dhZ2dlciByb2Nrcw==" 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1trbx/get)Get supply boxes list /api/v3/supplies/{supplyId}/trbx
gethttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
**Method description**
**
Returns supply boxes list.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "trbxes": [
    *  {
      *  "id": "WB-TRBX-1234567" 
 } 
 ] 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1trbx/post)Add boxes to the supply /api/v3/supplies/{supplyId}/trbx
posthttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
**Method description**
**
Adds the required number of boxes to the supply.   
  
Boxes should only be added to deliveries shipped to the pickup points. Available only while the supply is being assembled
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
##### Request Body schema: application/json
amountrequired |  integer [ 1 .. 1000 ] Boxes amount to add to the supply.  
---|---  
### Responses
**201**
Created
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
  *  "amount": 4 

 }`**
### Response samples
  * **201**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "trbxIds": [
    * "WB-TRBX-1234567"
 ] 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1trbx/delete)Delete boxes from the supply /api/v3/supplies/{supplyId}/trbx
deletehttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx
**Method description**
**
The method deletes boxes from the supply. Available only while the supply is being assembled.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
##### Request Body schema: application/json
trbxIdsrequired |  Array of strings List of box IDs to delete from the supply.  
---|---  
### Responses
**204**
Deleted
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "trbxIds": [
    * "WB-TRBX-1234567"
 ] 

 }`**
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "Передан некорректный параметр" 
 
 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Supplies/paths/~1api~1v3~1supplies~1{supplyId}~1trbx~1stickers/post)Get the supply box QR code stickers /api/v3/supplies/{supplyId}/trbx/stickers
posthttps://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx/stickers
https://marketplace-api.wildberries.ru/api/v3/supplies/{supplyId}/trbx/stickers
**Method description**
**
Returns QR-code stickers in svg, zplv (vertical), zplh (horizontal), png.  
Available only if there are assembly orders in the box.  
Stickers dimensions: 580x400 px.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
supplyIdrequired |  string Example: WB-GI-1234567 Supply ID  
---|---  
##### query Parameters
typerequired |  string Enum: "svg" "zplv" "zplh" "png" Sticker format  
---|---  
##### Request Body schema: application/json
trbxIdsrequired |  Array of strings List of supply box IDs for the sticker generation  
---|---  
### Responses
**200**
Success
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "trbxIds": [
    * "WB-TRBX-1234567"
 ] 

 }`**
### Response samples
  * **200**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`{
  *  "stickers": [
    *  { 
      *  "barcode": "$WBMP:1:123:1234567", 
 
      *  "file": "U3dhZ2dlciByb2Nrcw==" 
  } 
 ] 

 }`**
#  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes)FBS Passes
**To access the methods, use a[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category **
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes/paths/~1api~1v3~1passes~1offices/get)Get offices for pass /api/v3/passes/offices
gethttps://marketplace-api.wildberries.ru/api/v3/passes/offices
https://marketplace-api.wildberries.ru/api/v3/passes/offices
**Method description**
**
Returns a list of offices that require a pass.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
### Responses
**200**
Success
**401**
Unauthorized
**403**
Access denied
**429**
Too many requests
### Response samples
  * **200**
  * **401**
  * **403**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`[
  *  { 
    *  "name": "Koledino", 
 
    *  "address": "Kosmonavtov 10А", 
 
    *  "id": 1 
  } 

 ]`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes/paths/~1api~1v3~1passes/get)Get passes /api/v3/passes
gethttps://marketplace-api.wildberries.ru/api/v3/passes
https://marketplace-api.wildberries.ru/api/v3/passes
**Method description**
**
Returns a list of all seller's passes.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
### Responses
**200**
Success
**401**
Unauthorized
**403**
Access denied
**429**
Too many requests
### Response samples
  * **200**
  * **401**
  * **403**
  * **429**


Content type
application/json
Copy
ExpandCollapse
**`[
  *  { 
    *  "firstName": "Alex", 
 
    *  "dateEnd": "2022-07-31 17:53:13+00:00", 
 
    *  "lastName": "Petrov", 
 
    *  "carModel": "Lamborghini", 
 
    *  "carNumber": "A456BC123", 
 
    *  "officeName": "Koledino", 
 
    *  "officeAddress": "Kosmonavtov 10А", 
 
    *  "officeId": 15, 
 
    *  "id": 1 
  } 

 ]`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes/paths/~1api~1v3~1passes/post)Create pass /api/v3/passes
posthttps://marketplace-api.wildberries.ru/api/v3/passes
https://marketplace-api.wildberries.ru/api/v3/passes
**Method description**
**
Creates a supplier pass.   
The pass is valid for 48 hours from the time of creation.
[minutes](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account 
**
##### **Authorizations:**
_HeaderApiKey_
##### Request Body schema: application/json
required
**The total length of the full name is limited from 6 to 100 characters. The car number can contain only letters and numbers.**
firstNamerequired |  string non-empty First name  
---|---  
lastNamerequired |  string non-empty Last name  
carModelrequired |  string [ 1 .. 100 ] characters Car model  
carNumberrequired |  string [ 6 .. 9 ] characters Car number  
officeIdrequired |  integer <int64> >= 1 Office ID  
### Responses
**201**
Created
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
 
  *  "firstName": "Alex", 
 
  *  "lastName": "Petrov", 
 
  *  "carModel": "Lamborghini", 
 
  *  "carNumber": "A456BC123", 
 
  *  "officeId": 15 
 
 }`**
### Response samples
  * **201**
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
**`{
  *  "id": 2 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes/paths/~1api~1v3~1passes~1{passId}/put)Update pass /api/v3/passes/{passId}
puthttps://marketplace-api.wildberries.ru/api/v3/passes/{passId}
https://marketplace-api.wildberries.ru/api/v3/passes/{passId}
**Method description**
**
Updates the seller's pass detail
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
passIdrequired |  integer <int64> Example: 45 Pass ID  
---|---  
##### Request Body schema: application/json
required
**The total length of the full name is limited from 6 to 100 characters. The car number can contain only letters and numbers.**
firstNamerequired |  string non-empty First name  
---|---  
lastNamerequired |  string non-empty Last name  
carModelrequired |  string [ 1 .. 100 ] characters Car model  
carNumberrequired |  string [ 6 .. 9 ] characters Car number  
officeIdrequired |  integer <int64> >= 1 Office ID  
### Responses
**204**
Updated
**400**
Bad request
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Request samples
  * **Payload**


Content type
application/json
Copy
**`{
 
  *  "firstName": "Alex", 
 
  *  "lastName": "Petrov", 
 
  *  "carModel": "Lamborghini", 
 
  *  "carNumber": "A456BC123", 
 
  *  "officeId": 15 
 
 }`**
### Response samples
  * **400**
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Example
IncorrectRequestBody WarehouseNameInvalidIncorrectRequestBody
Copy
**`{
  *  "message": "Incorrect request body" 

 }`**
##  [](https://dev.wildberries.ru/en/openapi/orders-fbs#tag/FBS-Passes/paths/~1api~1v3~1passes~1{passId}/delete)Delete the pass /api/v3/passes/{passId}
deletehttps://marketplace-api.wildberries.ru/api/v3/passes/{passId}
https://marketplace-api.wildberries.ru/api/v3/passes/{passId}
**Method description**
**
Deletes the seller's pass
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **FBS assembly orders, supplies and passes** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
**
##### **Authorizations:**
_HeaderApiKey_
##### path Parameters
passIdrequired |  integer <int64> Example: 45 Pass ID  
---|---  
### Responses
**204**
Deleted
**401**
Unauthorized
**403**
Access denied
**404**
Not found
**429**
Too many requests
### Response samples
  * **401**
  * **403**
  * **404**
  * **429**


Content type
application/json
Copy
**`{
 
  *  "title": "string", 
 
  *  "detail": "string", 
 
  *  "code": "string", 
 
  *  "requestId": "string", 
 
  *  "origin": "string", 
 
  *  "status": 0, 
 
  *  "statusText": "string", 
 
  *  "timestamp": "string" 
 
 }`**
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
