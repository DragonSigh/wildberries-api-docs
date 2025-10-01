---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/orders-dbs
crawled_at: 2025-10-01T11:31:28.677466
---

  * General
  * Product Management
  * FBS Orders
  * DBW Orders
  * DBS Orders
    * DBS Assembly Orders
    * DBS Metadata
  * In-Store Pickup Orders
  * FBW Supplies
  * Marketing and Promotions
  * Customer Communication
  * Pricing Plans
  * Analytics and Data
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * DBS Orders
  * DBS Assembly Orders
    * getGet new orders list/api/v3/dbs/orders/new
    * getGet information on completed orders/api/v3/dbs/orders
    * postGet information on paid delivery/api/v3/dbs/groups/info
    * postBuyer information/api/v3/dbs/orders/client
    * postDelivery date and time/api/v3/dbs/orders/delivery-date
    * postGet orders statuses/api/v3/dbs/orders/status
    * patchCancel the order/api/v3/dbs/orders/{orderId}/cancel
    * patchTransfer to assembly/api/v3/dbs/orders/{orderId}/confirm
    * patchTransfer to delivery/api/v3/dbs/orders/{orderId}/deliver
    * patchNotify that the order has been accepted by the buyer/api/v3/dbs/orders/{orderId}/receive
    * patchNotify that the buyer has declined the order/api/v3/dbs/orders/{orderId}/reject
  * DBS Metadata
    * getGet order metadata/api/v3/dbs/orders/{orderId}/meta
    * delDelete order metadata/api/v3/dbs/orders/{orderId}/meta
    * putAdd Data Matrix code to the order (Chestny ZNAK)/api/v3/dbs/orders/{orderId}/meta/sgtin
    * putAdd UIN (unique identification number) to the order/api/v3/dbs/orders/{orderId}/meta/uin
    * putAdd IMEI to the order/api/v3/dbs/orders/{orderId}/meta/imei
    * putAdd GTIN to the order/api/v3/dbs/orders/{orderId}/meta/gtin


# DBS Orders (order)
Management of orders, metadata
#  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Orders)DBS Orders
Management of orders, metadata
#  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders)DBS Assembly Orders
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
**How to work:**
  1. [Get the new order](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1new/get) and save it until it is ready for assembly. If you do not save the order information in advance, you will only be able to access it after the order is completed (either canceled or sold). Check the [delivery date and time](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1delivery-date/post).
  2. [Transfer it for assembly](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1confirm/patch).
  3. [Transfer to delivery](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1deliver/patch).
  4. After the order is transferred to assembly, [buyer information](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1client/post) (name, phone) becomes available.
  5. After delivering the task to the buyer, you need to notify our server that the [order was accepted](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1receive/patch) by the buyer or that the [buyer declined the order](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1reject/patch).


##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1new/get)Get new orders list /api/v3/dbs/orders/new
gethttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/new
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/new
Method description
Returns a list of all new orders for the seller at the moment
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
### Responses
**200 **
Succes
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
      *  "salePrice": 504600, 
 
      *  "requiredMeta": [
        * "uin"
 ], 
 
      *  "comment": "Упакуйте в пленку, пожалуйста", 
 
      *  "options": {
        *  "isB2b": true 
 }, 
 
      *  "address": { 
        *  "fullAddress": "Chelyabinsk Region, Chelyabinsk, 51st Arabkir Street, Building 10A, Apartment 42", 
 
        *  "longitude": 44.519068, 
 
        *  "latitude": 40.20192 
  }, 
 
      *  "orderUid": "165918930_629fbc924b984618a44354475ca58675", 
 
      *  "groupId": "7a2c8810-1db2-4011-9682-5c7fa33afd83", 
 
      *  "article": "one-ring-7548", 
 
      *  "colorCode": "RAL 3017", 
 
      *  "rid": "f884001e44e511edb8780242ac120002", 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "deliveryType": "dbs", 
 
      *  "skus": [
        * "6665956397512"
 ], 
 
      *  "id": 13833711, 
 
      *  "warehouseId": 658434, 
 
      *  "nmId": 123456789, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 1014, 
 
      *  "finalPrice": 1014, 
 
      *  "convertedFinalPrice": 1014, 
 
      *  "convertedPrice": 1014, 
 
      *  "currencyCode": 643, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "cargoType": 1, 
 
      *  "isZeroOrder": false 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders/get)Get information on completed orders /api/v3/dbs/orders
gethttps://marketplace-api.wildberries.ru/api/v3/dbs/orders
https://marketplace-api.wildberries.ru/api/v3/dbs/orders
Method description
Returns information on completed orders (either canceled or sold).   
You can get data for a specified period, maximum of 30 calendar days per request.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer [ 1 .. 1000 ] Pagination parameter. Sets the limit for the amount of data returned.  
---|---  
nextrequired |  integer <int64> Pagination parameter. Sets the value from which to retrieve the next batch. It should start at 0 to get the full list of data. For the subsequent requests, you must take the value from the `next` field in the response.  
dateFromrequired |  integer Period start date in Unix timestamp format  
dateTorequired |  integer Period end date in Unix timestamp format  
### Responses
**200 **
Orders list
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
 
      *  "deliveryType": "string", 
 
      *  "options": {
        *  "isB2b": true 
 }, 
 
      *  "orderUid": "165918930_629fbc924b984618a44354475ca58675", 
 
      *  "groupId": "7a2c8810-1db2-4011-9682-5c7fa33afd83", 
 
      *  "article": "one-ring-7548", 
 
      *  "colorCode": "RAL 3017", 
 
      *  "rid": "f884001e44e511edb8780242ac120002", 
 
      *  "createdAt": "2022-05-04T07:56:29Z", 
 
      *  "skus": [
        * "6665956397512"
 ], 
 
      *  "id": 13833711, 
 
      *  "warehouseId": 658434, 
 
      *  "nmId": 12345678, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 1014, 
 
      *  "convertedPrice": 1014, 
 
      *  "currencyCode": 643, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "convertedFinalPrice": 1014, 
 
      *  "finalPrice": 1014, 
 
      *  "cargoType": 1, 
 
      *  "comment": "Упакуйте в пленку, пожалуйста", 
 
      *  "isZeroOrder": false 
  } 
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1groups~1info/post)Get information on paid delivery /api/v3/dbs/groups/info
posthttps://marketplace-api.wildberries.ru/api/v3/dbs/groups/info
https://marketplace-api.wildberries.ru/api/v3/dbs/groups/info
Method description
The method provides information on paid delivery for assembly orders that have been received at a single warehouse (warehouseId) as part of a single buyer transaction (orderUid).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
groups |  Array of strings <= 1000 items List of `groupId` values. Can be obtained from [new](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1new/get) and [completed](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders/get) assembly orders.  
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
  *  "groups": [ 
    *  "7a2c8810-1db2-4011-9682-5c7fa33afd83",
 
    * "5a8f4523-4cf2-5691-9682-5a7fd33afd73"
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
`[
  *  { 
    *  "groupID": "0596a30a-d11c-4210-a231-ee1c39d61fe4", 
 
    *  "deliveryCost": 1108, 
 
    *  "convertedDeliveryCost": 29803, 
 
    *  "currencyCode": 933, 
 
    *  "convertedCurrencyCode": 643 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1client/post)Buyer information /api/v3/dbs/orders/client
posthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/client
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/client
Method description
The method allows getting information about the buyer by order ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orders |  Array of integers Assembly orders ID list  
---|---  
### Responses
**200 **
Buyer information
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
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
      *  "replacementPhone": "79871234567", 
 
      *  "firstName": "string", 
 
      *  "fullName": "Иванов Иван Иванович", 
 
      *  "orderID": 134567, 
 
      *  "phone": "+79871234567", 
 
      *  "phoneCode": 1234567, 
 
      *  "additionalPhoneCodes": [ 
        *  "12345",
 
        * "65498"
  ] 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1delivery-date/post)Delivery date and time /api/v3/dbs/orders/delivery-date
posthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/delivery-date
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/delivery-date
Method description
Method provides information about the delivery date and time selected by the buyer for orders.   

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orders |  Array of integers[ items [ 1 .. 1000 ] items ] List of orders IDs  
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
    * 1234567890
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
      *  "dTimeFrom": "11:11", 
 
      *  "dTimeTo": "22:22", 
 
      *  "dTimeFromOld": "12:30", 
 
      *  "dTimeToOld": "22:30", 
 
      *  "dDateOld": "2025-01-28", 
 
      *  "dDate": "2025-02-20", 
 
      *  "id": 1234567890 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1status/post)Get orders statuses /api/v3/dbs/orders/status
posthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/status
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/status
Method description
Returns the statuses of orders based on the provided list of assembly order IDs
`supplierStatus` is a status of an order. The trigger for its change is the action of the seller himself.  
Possible values for this field are:
Status | Description | How to move an order to this status  
---|---|---  
`new` | **New order** |   
`confirm` | **Order on assembly** | [Transfer to assembly](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1confirm/patch)  
`deliver` |  **Order on delivery**  
| [Transfer to delivery](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1deliver/patch)  
`receive` |  **Received by the buyer**  
|  [Notify that the order has been accepted by the buyer](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1receive/patch)   
  
`reject` |  **Declined upon receipt**  
| [Notify that the buyer has declined the order](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1reject/patch)  
`cancel` | **Canceled by the supplier** | [Cancel the order](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1cancel/patch)  
`cancel_missed_call` |  **Cancellation due to unreachable buyer**  
| The status changes automatically  
`wbStatus` is a status of an order on the Wildberries side.  
Possible values for this field are:
  * `waiting` — assembly order in work
  * `sold` — the buyer got the order
  * `canceled` — assembly order canceled
  * `canceled_by_client` — the buyer canceled the order
  * `declined_by_client` — the buyer canceled the order in the first hour   
Cancellation is available to the buyer in the first hour from the moment of order, if the order is not transferred to confirm status.
  * `defect` — order canceled due to a defect
  * `ready_for_pickup` — the assembly order arrived the pickup point
  * `canceled_by_missed_call`— cancellation due to unreachable buyer. For delivery by supplier


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **DBS assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
ordersrequired |  Array of integers <int64> [ 1 .. 1000 ] items [ items <int64 > ] Orders IDs list  
---|---  
### Responses
**200 **
List of order statuses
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
 
      *  "wbStatus": "string" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1{orderId}~1cancel/patch)Cancel the order /api/v3/dbs/orders/{orderId}/cancel
patchhttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/cancel
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/cancel
Method description
Moves the order to `cancel` ("Canceled by the supplier") status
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
The resource is not found
**409 **
Status update error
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
  *  "message": "Incorrect parameter value" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1{orderId}~1confirm/patch)Transfer to assembly /api/v3/dbs/orders/{orderId}/confirm
patchhttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/confirm
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/confirm
Method description
Transfers the order to the status `confirm` ("On assembly")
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
Confirmed
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
**409 **
Status update error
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
  *  "message": "Incorrect parameter value" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1{orderId}~1deliver/patch)Transfer to delivery /api/v3/dbs/orders/{orderId}/deliver
patchhttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/deliver
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/deliver
Method description
Transfers the order to the status `deliver` ("In delivery")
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
Confirmed
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
**409 **
Status update error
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
  *  "message": "Incorrect parameter value" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1{orderId}~1receive/patch)Notify that the order has been accepted by the buyer /api/v3/dbs/orders/{orderId}/receive
patchhttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/receive
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/receive
Method description
Transfers the order to the status `receive` ("Received by the buyer")
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
required
code |  string Confirmation code. Displayed to the buyer on the website and in the Wildberries app  
---|---  
### Responses
**204 **
Confirmed
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
**409 **
Status update error
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "code": "123456" 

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
IncorrectParameter IncorrectRequestBody IncorrectRequestIncorrectParameter
Copy
`{
  *  "message": "Incorrect parameter value" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1{orderId}~1reject/patch)Notify that the buyer has declined the order /api/v3/dbs/orders/{orderId}/reject
patchhttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/reject
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/reject
Method description
Transfers to the status `reject` ("Declined upon receipt")
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
required
code |  string Confirmation code. Displayed to the buyer on the website and in the Wildberries app  
---|---  
### Responses
**204 **
Confirmed
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
**409 **
Status update error
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "code": "123456" 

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
IncorrectParameter IncorrectRequestBody IncorrectRequestIncorrectParameter
Copy
`{
  *  "message": "Incorrect parameter value" 

 }`
#  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata)DBS Metadata
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta/get)Get order metadata /api/v3/dbs/orders/{orderId}/meta
gethttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta
Method description
Returns assembly order metadata.   
  
The list of metadata available for the assembly order can be obtained in the [list of new assembly orders](https://dev.wildberries.ru/openapi/orders-dbs#tag/DBS-Assembly-Orders/paths/~1api~1v3~1dbs~1orders~1new/get), field `requiredMeta`.   
  

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting DBS metadata** :  Period | Limit | Interval | Burst  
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
Succes
**401 **
Unauthorized
**403 **
Access denied
**404 **
The resource is not found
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
 } 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta/delete)Delete order metadata /api/v3/dbs/orders/{orderId}/meta
deletehttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta
Method description
Removes all order metadata values for the passed key. Possible metadata is `imei`, `uin`, `gtin`, `sgtin`.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting DBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### query Parameters
key |  string Name of metadata to delete (imei, uin, gtin, sgtin). Only one value is passed.  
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
Metadata delete error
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
IncorrectParameter IncorrectRequestIncorrectParameter
Copy
`{
  *  "message": "Incorrect parameter value" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta~1sgtin/put)Add Data Matrix code to the order (Chestny ZNAK) /api/v3/dbs/orders/{orderId}/meta/sgtin
puthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/sgtin
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/sgtin
Method description
This method allows you to assign a Data Matrix code (Chestny ZNAK marking) to an order.   
The assignment of a Data Matrix code to an order is only possible if this field is returned in the response of the [Get order metadata](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/Metadata/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1meta/get) method and the order is in the `confirm` status.
  
  
You can retrieve the uploaded Data Matrix code using the [Get order metadata](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/Metadata/paths/~1api~1v3~1dbs~1orders~1%7BorderId%7D~1meta/get) method.   
For more information about Data Matrix Codes please check:   

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding DBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
sgtins |  Array of strings [ 1 .. 24 ] items List of Data Matrix codes.From 16 to 135 characters for one label.  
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
The resource is not found
**409 **
Error adding label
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
Incorrect request body
Copy
`{
 
  *  "code": "IncorrectRequestBody", 
 
  *  "message": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta~1uin/put)Add UIN (unique identification number) to the order /api/v3/dbs/orders/{orderId}/meta/uin
puthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/uin
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/uin
Method description
Sets the UIN for the order. The order can only have one UIN. You can add the code only for orders in the `confirmed` status and that are delivered by Wildberries
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding DBS metadata** :  Period | Limit | Interval | Burst  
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
**404 **
The resource is not found
**409 **
Metadata update error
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
  * 404
  * 409
  * 429


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Incorrect request body
Copy
`{
 
  *  "code": "IncorrectRequestBody", 
 
  *  "message": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta~1imei/put)Add IMEI to the order /api/v3/dbs/orders/{orderId}/meta/imei
puthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/imei
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/imei
Method description
Sets the IMEI for the order. The order can have only one IMEI. You can add the code only for orders in the `confirmed` status and that are delivered by Wildberries
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding DBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
imeirequired |  string = 15 characters IMEI  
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
**404 **
The resource is not found
**409 **
Metadata update error
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "imei": "123456789012345" 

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
Incorrect request body
Copy
`{
 
  *  "code": "IncorrectRequestBody", 
 
  *  "message": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-dbs#tag/DBS-Metadata/paths/~1api~1v3~1dbs~1orders~1{orderId}~1meta~1gtin/put)Add GTIN to the order /api/v3/dbs/orders/{orderId}/meta/gtin
puthttps://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/gtin
https://marketplace-api.wildberries.ru/api/v3/dbs/orders/{orderId}/meta/gtin
Method description
Sets the GTIN (Belarus product unique identifier) for the order. The order can only have one GTIN. You can add the code only for orders in the `confirmed` status and that are delivered by Wildberries
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding DBS metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer <int64> Example: 5632423 Assembly order ID  
---|---  
##### Request Body schema: application/json
gtinrequired |  string = 13 characters GTIN  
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
**404 **
The resource is not found
**409 **
Metadata update error
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "gtin": "1234567890123" 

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
Incorrect request body
Copy
`{
 
  *  "code": "IncorrectRequestBody", 
 
  *  "message": "" 
 
 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
