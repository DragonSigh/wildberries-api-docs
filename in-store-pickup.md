---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/in-store-pickup
crawled_at: 2025-10-01T11:31:34.176822
---

  * General
  * Product Management
  * FBS Orders
  * DBW Orders
  * DBS Orders
  * In-Store Pickup Orders
    * In-Store Pickup Assembly Orders
    * In-Store Pickup Metadata
  * FBW Supplies
  * Marketing and Promotions
  * Customer Communication
  * Pricing Plans
  * Analytics and Data
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * In-Store Pickup Orders
  * In-Store Pickup Assembly Orders
    * getGet new assembly orders list/api/v3/click-collect/orders/new
    * patchTransfer to assembly/api/v3/click-collect/orders/{orderId}/confirm
    * patchNotify that the assembly order is ready for pickup/api/v3/click-collect/orders/{orderId}/prepare
    * postBuyer information/api/v3/click-collect/orders/client
    * postCheck if the order belongs to the buyer/api/v3/click-collect/orders/client/identity
    * patchNotify that the order has been accepted by the buyer/api/v3/click-collect/orders/{orderId}/receive
    * patchNotify that the buyer refused the order/api/v3/click-collect/orders/{orderId}/reject
    * postGet assembly order statuses/api/v3/click-collect/orders/status
    * getRetrieve information on completed assembly orders/api/v3/click-collect/orders
    * patchCancel the assembly order/api/v3/click-collect/orders/{orderId}/cancel
  * In-Store Pickup Metadata
    * getGet assembly order metadata/api/v3/click-collect/orders/{orderId}/meta
    * delDelete assembly order metadata/api/v3/click-collect/orders/{orderId}/meta
    * putAssign a Data Matrix code to the assembly order/api/v3/click-collect/orders/{orderId}/meta/sgtin
    * putAdd UIN (unique identification number) to the assembly order/api/v3/click-collect/orders/{orderId}/meta/uin
    * putAdd IMEI to the assembly order/api/v3/click-collect/orders/{orderId}/meta/imei
    * putAdd GTIN to the assembly order/api/v3/click-collect/orders/{orderId}/meta/gtin


# In-Store Pickup Orders (instorepickup)
Management of [assembly orders](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders) and [order metadata](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata) for the In-Store Pickup scheme.
#  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Orders)In-Store Pickup Orders
Management of [assembly orders](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders) and [order metadata](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata) for the In-Store Pickup scheme.
#  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders)In-Store Pickup Assembly Orders
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
Work order by scheme:
  1. [Get new assembly order](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1new/get)
  2. [Transfer it for assembly](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1confirm/patch)
  3. After this, [information about the buyer](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1client/post) (name, phone number) becomes available for the order.
  4. After assembly, [report that the assembly order is ready for pickup](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1prepare/patch)
  5. After the assembly order receives the status **Ready for pickup** , you can check whether [the assembly order belongs to the buyer](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1client~1identity/post).
  6. After delivering the order to the buyer, you need to inform our server that [the assembly order has been accepted by the buyer](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1receive/patch) or that [the buyer refused the assembly order](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1reject/patch).


##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1new/get)Get new assembly orders list /api/v3/click-collect/orders/new
gethttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/new
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/new
Method description
The method provides a list of all new [assembly orders](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders) that the seller has at the time of the request.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **In-Store Pickup assembly orders** methods:  Period | Limit | Interval | Burst  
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
      *  "ddate": "29.10.2024", 
 
      *  "salePrice": 14000, 
 
      *  "requiredMeta": [
        * "sgtin"
 ], 
 
      *  "article": "wb1702fyjh", 
 
      *  "rid": "1234567673554519872.0.0", 
 
      *  "createdAt": "2024-10-29T10:19:30Z", 
 
      *  "warehouseAddress": "Москва, район Якиманка, Софийская набережная, 4 с1", 
 
      *  "orderCode": "23457822-6667", 
 
      *  "payMode": "prepaid", 
 
      *  "skus": [
        * "2041546265353"
 ], 
 
      *  "id": 1234567890, 
 
      *  "warehouseId": 1234567, 
 
      *  "nmId": 123456789, 
 
      *  "chrtId": 987654321, 
 
      *  "price": 14000, 
 
      *  "finalPrice": 14000, 
 
      *  "convertedPrice": 14000, 
 
      *  "convertedFinalPrice": 14000, 
 
      *  "currencyCode": 643, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "cargoType": 1, 
 
      *  "isZeroOrder": false 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1confirm/patch)Transfer to assembly /api/v3/click-collect/orders/{orderId}/confirm
patchhttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/confirm
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/confirm
Method description
The method transfers the assembly order to the status `confirm` — on assembly.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
Not found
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
  *  "message": "Incorrect parameter is passed" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1prepare/patch)Notify that the assembly order is ready for pickup /api/v3/click-collect/orders/{orderId}/prepare
patchhttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/prepare
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/prepare
Method description
The method transfers the assembly order to the status `prepare` — ready for pickup.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
Not found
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
  *  "message": "Incorrect parameter is passed" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1client/post)Buyer information /api/v3/click-collect/orders/client
posthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/client
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/client
Method description
The method provides information about the buyer based on the assembly order ID.   
  
Available only for assembly orders with the following statuses:
  * `confirm` — in assembly
  * `prepare` — ready for pickup


Restrictions:
  * Information can only be obtained for assembly orders that are in the assembly process — status `confirm` and ready for pickup — status `prepare`.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **In-Store Pickup assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orders |  Array of integers Assembly orders IDs list  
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
    * 1234567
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
      *  "phone": "+71111111111", 
 
      *  "firstName": "Иван", 
 
      *  "orderID": 1234567, 
 
      *  "phoneCode": 1234567 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1client~1identity/post)Check if the order belongs to the buyer /api/v3/click-collect/orders/client/identity
posthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/client/identity
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/client/identity
Method description
The method indicates whether the checked order belongs to the buyer based on the provided code.   
  
Available if at least one assembly order from the order is in `prepare` status — ready for pickup.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 30 requests | 2 seconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orderCode |  string Unique buyer order ID  
---|---  
passcode |  string Confirmation code  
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
**409 **
Incorrect verification code entered
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "orderCode": "170046918-0011", 
 
  *  "passcode": "4567" 
 
 }`
### Response samples
  * 200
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
  *  "ok": true 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1receive/patch)Notify that the order has been accepted by the buyer /api/v3/click-collect/orders/{orderId}/receive
patchhttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/receive
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/receive
Method description
The method transitions the assembly order to the status `receive` — received by the buyer.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
Not found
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
  *  "message": "Incorrect parameter is passed" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1reject/patch)Notify that the buyer refused the order /api/v3/click-collect/orders/{orderId}/reject
patchhttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/reject
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/reject
Method description
The method transitions the assembly order to the status `reject` — refusal upon receipt.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
Not found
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
  *  "message": "Incorrect parameter is passed" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1status/post)Get assembly order statuses /api/v3/click-collect/orders/status
posthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/status
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/status
Method description
The method provides the statuses of assembly orders by their ID.   
  
`supplierStatus` — the status of the assembly order. The trigger for its change is the action of the seller himself.
Possible values for `supplierStatus`:
Status | Description | How to set the assembly order to this status  
---|---|---  
`new` | **New assembly order** |   
`confirm` | **In assembly** | [Transfer to assembly](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1confirm/patch)  
`prepare` | **Ready for pickup** | [Notify that the assembly order is ready for delivery](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1prepare/patch)  
`receive` | **Received by buyer** | [Notify that the order has been accepted by the buyer](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1receive/patch)  
`reject` | **Buyer refusal** | [Notify that the buyer has declined the order](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1reject/patch)  
`cancel` | **Canceled by seller** | [Cancel the order](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1cancel/patch)  
`cancel_shelf_life` | **Canceled due to shelf life expiration** | Automatically transitions upon event occurrence  
`wbStatus` — the status of the assembly order in the WB system.
Possible values for wbStatus:
  * `waiting` - assembly order is in progress
  * `sorted` - assembly order is sorted
  * `sold` - the buyer got the order
  * `canceled` - assembly order canceled
  * `canceled_by_client` - buyer canceled the order upon receipt
  * `declined_by_client` - buyer canceled the order within the first hour   
Cancellation is available to the buyer within the first hour from the time of order, if the order has not been transitioned to assembly
  * `defect` - order canceled due to defect
  * `ready_for_pickup` - assembly order is ready for pickup


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **In-Store Pickup assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
orders |  Array of integers Assembly orders IDs list  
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
    * 1234567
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
      *  "supplierStatus": "confirm", 
 
      *  "wbStatus": "waiting", 
 
      *  "id": 1234567 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders/get)Retrieve information on completed assembly orders /api/v3/click-collect/orders
gethttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders
Method description
The method provides information on completed assembly orders after the sale or cancellation of an order.
You can get data for a specified period, maximum of 30 calendar days per request.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for **In-Store Pickup assembly orders** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer [ 1 .. 1000 ] Pagination parameter. Sets the maximum number of returned data.  
---|---  
nextrequired |  integer Pagination parameter. Sets the value from which the next batch of data should be retrieved. To obtain the complete list of data, it should be set to 0 in the first request. For subsequent requests, the values should be taken from the field with the same name in the response.  
dateFromrequired |  integer Period start date in the Unix timestamp format  
dateTorequired |  integer Period end date in the Unix timestamp format  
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
 
  *  "next": 12345566, 
 
  *  "orders": [
    *  { 
      *  "article": "wb6scpbwvp", 
 
      *  "cargoType": 1, 
 
      *  "chrtId": 12345676, 
 
      *  "createdAt": "2025-03-21T09:53:31Z", 
 
      *  "price": 5000, 
 
      *  "finalPrice": 5000, 
 
      *  "convertedPrice": 5000, 
 
      *  "convertedFinalPrice": 5000, 
 
      *  "currencyCode": 643, 
 
      *  "convertedCurrencyCode": 643, 
 
      *  "id": 123456789, 
 
      *  "isZeroOrder": false, 
 
      *  "nmId": 1234567898765, 
 
      *  "orderCode": "21117866-0006", 
 
      *  "payMode": "prepaid", 
 
      *  "rid": "5044304527347733263.0.0", 
 
      *  "skus": [
        * "2043227963145"
 ], 
 
      *  "warehouseAddress": "Москва, район Якиманка, Софийская набережная, 4 с1", 
 
      *  "warehouseId": 1162157 
  } 
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1cancel/patch)Cancel the assembly order /api/v3/click-collect/orders/{orderId}/cancel
patchhttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/cancel
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/cancel
Method description
The method cancels the assembly order and changes its status to `cancel` — canceled by the seller.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
  *  "message": "Incorrect request body" 

 }`
#  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata)In-Store Pickup Metadata
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
Using these methods, you can [retrieve](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta/get), [delete](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta/delete), and edit metadata of assembly orders:
  * [Data Matrix code](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta~1sgtin/put)
  * [UIN](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta~1uin/put)
  * [IMEI](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta~1imei/put)
  * [GTIN](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta~1gtin/put)


##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta/get)Get assembly order metadata /api/v3/click-collect/orders/{orderId}/meta
gethttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta
Method description
Returns assembly order metadata.   
  
The list of metadata available for the assembly order can be obtained in the [list of new assembly orders](https://dev.wildberries.ru/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1new/get), field `requiredMeta`.   
  

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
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
    *  "gtin": {
      *  "value": "123456789012345" 
 }, 
 
    *  "imei": {
      *  "value": "123456789012345" 
 }, 
 
    *  "sgtin": {
      *  "value": [
        * "123456789012345"
 ] 
 }, 
 
    *  "uin": {
      *  "value": "123456789012345" 
 } 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta/delete)Delete assembly order metadata /api/v3/click-collect/orders/{orderId}/meta
deletehttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta
Method description
The method deletes the metadata value of an assembly order for the provided key. Possible metadata: `imei`, `uin`, `gtin`, `sgtin`. Only one value is passed.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **getting and deleting In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
---|---  
##### query Parameters
keyrequired |  string The name of the metadata to be deleted (`imei`, `uin`, `gtin`, `sgtin`). Only one value is passed.  
---|---  
### Responses
**204 **
Deleted
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**429 **
Too many requests
### Response samples
  * 401
  * 403
  * 404
  * 429


Content type
application/json
Copy
`{
 
  *  "title": "unauthorized", 
 
  *  "detail": "token problem; token is malformed: could not base64 decode signature: illegal base64 data at input byte 84", 
 
  *  "code": "07e4668e--a53a3d31f8b0-[UK-oWaVDUqNrKG]; 03bce=277; 84bd353bf-75", 
 
  *  "requestId": "7b80742415072fe8b6b7f7761f1d1211", 
 
  *  "origin": "s2s-api-auth-catalog", 
 
  *  "status": 401, 
 
  *  "statusText": "Unauthorized", 
 
  *  "timestamp": "2024-09-30T06:52:38Z" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta~1sgtin/put)Assign a Data Matrix code to the assembly order /api/v3/click-collect/orders/{orderId}/meta/sgtin
puthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/sgtin
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/sgtin
Method description
The method assigns a Data Matrix code (Chestny ZNAK) to the assembly order.  
  

You can assign a Data Matrix code only if there is an `sgtin` field in the [assembly order metadata](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta/get) and the assembly order is in the [status](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Assembly-Orders/paths/~1api~1v3~1click-collect~1orders~1status/post) `confirm`.
You can retrieve the uploaded Data Matrix codes in the [assembly order metadata](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1%7BorderId%7D~1meta/get).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
---|---  
##### Request Body schema: application/json
required
sgtins |  Array of strings List of Data Matrix codes. From 16 to 135 symbols for one Data Matrix code  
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
Not found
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
Copy
`{
  *  "message": "Incorrect request body" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta~1uin/put)Add UIN (unique identification number) to the assembly order /api/v3/click-collect/orders/{orderId}/meta/uin
puthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/uin
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/uin
Method description
The method sets the UIN for the order. The order can only have one UIN. You can add the code only for orders in the `confirmed` status and that are delivered by WB.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
---|---  
##### Request Body schema: application/json
required
uin |  string UIN  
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
Not found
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
  *  "uin": [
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
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta~1imei/put)Add IMEI to the assembly order /api/v3/click-collect/orders/{orderId}/meta/imei
puthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/imei
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/imei
Method description
The method sets the IMEI for the order. The order can have only one IMEI. You can add the code only for orders in the `confirmed` status and that are delivered by WB.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
---|---  
##### Request Body schema: application/json
required
imei |  string IMEI  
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
Not found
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
  *  "imei": [
    * "123456789012345"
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
##  [](https://dev.wildberries.ru/en/openapi/in-store-pickup#tag/In-Store-Pickup-Metadata/paths/~1api~1v3~1click-collect~1orders~1{orderId}~1meta~1gtin/put)Add GTIN to the assembly order /api/v3/click-collect/orders/{orderId}/meta/gtin
puthttps://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/gtin
https://marketplace-api.wildberries.ru/api/v3/click-collect/orders/{orderId}/meta/gtin
Method description
The method sets the GTIN (Belarus product unique identifier) for the order. The order can only have one GTIN. You can add the code only for orders in the `confirmed` status and that are delivered by WB.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods for **adding In-Store Pickup metadata** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1000 requests | 60 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
orderIdrequired |  integer Assembly order ID  
---|---  
##### Request Body schema: application/json
required
gtin |  string GTIN  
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
Not found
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
  *  "gtin": [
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
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
