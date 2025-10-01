---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/orders-fbw
crawled_at: 2025-10-01T11:31:54.753427
---

  * General
  * Product Management
  * FBS Orders
  * DBW Orders
  * DBS Orders
  * In-Store Pickup Orders
  * FBW Supplies
    * Information for forming supplies
    * Supplies Information
  * Marketing and Promotions
  * Customer Communication
  * Pricing Plans
  * Analytics and Data
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * FBW Supplies
  * Information for forming supplies
    * getAcceptance coefficients/api/v1/acceptance/coefficients
    * postAcceptance options/api/v1/acceptance/options
    * getWarehouses list/api/v1/warehouses
    * getTransit directions/api/v1/transit-tariffs
  * Supplies Information
    * postSupplies list/api/v1/supplies
    * getSupply details/api/v1/supplies/{ID}
    * getSupply products/api/v1/supplies/{ID}/goods
    * getSupply package/api/v1/supplies/{ID}/package


# FBW Supplies (ordersfbw)
This section describes the methods for getting:
  * [information for forming supplies](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies)
  * [supplies information](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information)


#  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/FBW-Supplies)FBW Supplies
This section describes the methods for getting:
  * [information for forming supplies](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies)
  * [supplies information](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information)


#  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies)Information for forming supplies
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Supplies** category 
Getting information for forming supplies to WB warehouses:
  1. [Acceptance coefficients](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1acceptance~1coefficients/get)
  2. [Acceptance options](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1acceptance~1options/post)
  3. [Warehouses list](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1warehouses/get)
  4. [Transit directions](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1transit-tariffs/get)


##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1acceptance~1coefficients/get)Acceptance coefficients /api/v1/acceptance/coefficients
gethttps://supplies-api.wildberries.ru/api/v1/acceptance/coefficients
https://supplies-api.wildberries.ru/api/v1/acceptance/coefficients
Method description
The method returns the acceptance coefficients for specific warehouses for the next 14 days.
  
`coefficient` — `0` or `1`   
and   
`allowUnload` — `true` 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 6 requests | 10 seconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
warehouseIDs |  string Example: warehouseIDs=507,117501 Warehouse IDs.  
By default, data for all warehouses is returned  
---|---  
### Responses
**200 **
Success
**400 **
Incorrect request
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
  * 400
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
  *  { 
    *  "date": "2024-04-11T00:00:00Z", 
 
    *  "coefficient": -1, 
 
    *  "warehouseID": 217081, 
 
    *  "warehouseName": "Сц Брянск 2", 
 
    *  "allowUnload": false, 
 
    *  "boxTypeName": "Суперсейф", 
 
    *  "boxTypeID": 6, 
 
    *  "storageCoef": null, 
 
    *  "deliveryCoef": null, 
 
    *  "deliveryBaseLiter": null, 
 
    *  "deliveryAdditionalLiter": null, 
 
    *  "storageBaseLiter": null, 
 
    *  "storageAdditionalLiter": null, 
 
    *  "isSortingCenter": true 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1acceptance~1options/post)Acceptance options /api/v1/acceptance/options
posthttps://supplies-api.wildberries.ru/api/v1/acceptance/options
https://supplies-api.wildberries.ru/api/v1/acceptance/options
Method description
The method returns information about warehouses and package types available for supply. The warehouses list is determined by product's barcode and quantity
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 6 requests | 10 seconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
warehouseID |  string Example: warehouseID=507 Warehouse ID.   
If the parameter is not specified, data for all warehouses is returned.   
**Maximum is one value**  
---|---  
##### Request Body schema: application/json
required
Array (<= 5000 items)
quantity |  integer [ 1 .. 999999 ] Total quantity of products planned for supply.   
**Maximum 999999**  
---|---  
barcode |  string Barcode from the card of the product  
### Responses
**200 **
Success
**400 **
Incorrect request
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
`[
 
  *  { 
    *  "quantity": 1, 
 
    *  "barcode": "k" 
  },
 
  *  { 
    *  "quantity": 7, 
 
    *  "barcode": "1111111111" 
  } 
 
 ]`
### Response samples
  * 200
  * 400
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "result": [ 
    *  { 
      *  "barcode": "кrrr", 
 
      *  "warehouses": null, 
 
      *  "error": { 
        *  "title": "barcode validation error", 
 
        *  "detail": "barcode кrrr is not found" 
  }, 
 
      *  "isError": true 
  },
 
    *  { 
      *  "barcode": "123456789", 
 
      *  "warehouses": [ 
        *  { 
          *  "warehouseID": 205349, 
 
          *  "canBox": true, 
 
          *  "canMonopallet": false, 
 
          *  "canSupersafe": false 
  },
 
        *  { 
          *  "warehouseID": 211622, 
 
          *  "canBox": false, 
 
          *  "canMonopallet": true, 
 
          *  "canSupersafe": false 
  },
 
        *  { 
          *  "warehouseID": 214951, 
 
          *  "canBox": true, 
 
          *  "canMonopallet": false, 
 
          *  "canSupersafe": false 
  },
 
        *  { 
          *  "warehouseID": 206319, 
 
          *  "canBox": true, 
 
          *  "canMonopallet": false, 
 
          *  "canSupersafe": false 
  } 
  ] 
  } 
  ], 
 
  *  "requestId": "kr53d2bRKYmkK2N6zaNKHs" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1warehouses/get)Warehouses list /api/v1/warehouses
gethttps://supplies-api.wildberries.ru/api/v1/warehouses
https://supplies-api.wildberries.ru/api/v1/warehouses
Method description
The method returns Wildberries warehouses list.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 6 requests | 10 seconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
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
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
  *  { 
    *  "ID": 300461, 
 
    *  "name": "Гомель 2", 
 
    *  "address": "Гомель, Могилёвская улица 1/А", 
 
    *  "workTime": "24/7", 
 
    *  "acceptsQR": false, 
 
    *  "isActive": false, 
 
    *  "isTransitActive": true 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Information-for-forming-supplies/paths/~1api~1v1~1transit-tariffs/get)Transit directions /api/v1/transit-tariffs
gethttps://supplies-api.wildberries.ru/api/v1/transit-tariffs
https://supplies-api.wildberries.ru/api/v1/transit-tariffs
Method description
The method returns information about available transit directions.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 6 requests | 10 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
### Responses
**200 **
Success
**401 **
Unauthorized
**429 **
Too many requests
### Response samples
  * 200
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
 
  *  { 
    *  "transitWarehouseName": "Обухово", 
 
    *  "destinationWarehouseName": "Краснодар", 
 
    *  "activeFrom": "2024-11-03T21:01:00Z", 
 
    *  "boxTariff": null, 
 
    *  "palletTariff": 7500 
  },
 
  *  { 
    *  "transitWarehouseName": "СЦ Гомель 2", 
 
    *  "destinationWarehouseName": "Краснодар (Тихорецкая)", 
 
    *  "activeFrom": "2025-04-08T21:00:48.019Z", 
 
    *  "boxTariff": [ 
      *  { 
        *  "from": 0, 
 
        *  "to": 1500, 
 
        *  "value": 5.3 
  },
 
      *  { 
        *  "from": 1500, 
 
        *  "to": 0, 
 
        *  "value": 3.9 
  } 
  ], 
 
    *  "palletTariff": 6500 
  } 
 
 ]`
#  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information)Supplies Information
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Supplies** category 
Getting information about product supplies for storage in WB warehouses:
  1. [Supplies list](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies/post)
  2. [Supply details](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1%7BID%7D/get)
  3. [Supply products](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1%7BID%7D~1goods/get)
  4. [Supply package](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1%7BID%7D~1package/get)


##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies/post)Supplies list /api/v1/supplies
posthttps://supplies-api.wildberries.ru/api/v1/supplies
https://supplies-api.wildberries.ru/api/v1/supplies
Method description
The method returns a list of supplies, the last 1000 supplies by default.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 30 requests | 2 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limit |  integer [ 1 .. 1000 ] Default: 1000 Number of objects in the response  
---|---  
offset |  integer Default: 0 From which element to start outputting data  
##### Request Body schema: application/json
required
dates |  Array of objects (models.DateFilterRequest)  Filter by dates  
---|---  
statusIDs |  Array of integers (models.HandySupplyStatus)  Items Enum: 1 2 3 4 5 6 7 Filter the supply by statuses. Possible values:
  * `1` — Not planned
  * `2` — Planned
  * `3` — Unloading allowed
  * `4` — Accepting
  * `5` — Accepted
  * `6` — Unloaded at the gate

  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "dates": [
    *  { 
      *  "from": "2024-03-04", 
 
      *  "till": "2025-03-24", 
 
      *  "type": "factDate" 
  } 
 ], 
 
  *  "statusIDs": [ 
    *  5,
 
    * 6
  ] 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
 
  *  { 
    *  "phone": "+7 916 *** 44 44", 
 
    *  "supplyID": null, 
 
    *  "preorderID": 34597755, 
 
    *  "createDate": "2024-12-29T16:58:26+03:00", 
 
    *  "supplyDate": null, 
 
    *  "factDate": null, 
 
    *  "updatedDate": null, 
 
    *  "statusName": "Не запланировано" 
  },
 
  *  { 
    *  "phone": "+7 916 *** 33 33", 
 
    *  "supplyID": 26596368, 
 
    *  "preorderID": 34601223, 
 
    *  "createDate": "2024-12-29T16:57:59+03:00", 
 
    *  "supplyDate": "2024-12-29T00:00:00+03:00", 
 
    *  "factDate": null, 
 
    *  "updatedDate": null, 
 
    *  "statusName": "Запланировано" 
  },
 
  *  { 
    *  "phone": "+7 000 *** 36 76", 
 
    *  "supplyID": 22677736, 
 
    *  "preorderID": 27363170, 
 
    *  "createDate": "2024-08-22T18:10:59+03:00", 
 
    *  "supplyDate": "2024-08-22T00:00:00+03:00", 
 
    *  "factDate": "2024-08-22T12:24:14+03:00", 
 
    *  "updatedDate": "2024-08-22T18:33:45+03:00", 
 
    *  "statusName": "Отгружено на воротах" 
  } 
 
 ]`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1{ID}/get)Supply details /api/v1/supplies/{ID}
gethttps://supplies-api.wildberries.ru/api/v1/supplies/{ID}
https://supplies-api.wildberries.ru/api/v1/supplies/{ID}
Method description
The method returns supply details by ID.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 30 requests | 2 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
IDrequired |  integer ID of the supply or the order  
---|---  
##### query Parameters
isPreorderID |  boolean Default: false Search by:
  * `true` — order ID, if you pass the order ID in `ID`
  * `false` — supply ID, if you pass the supply ID in `ID`

  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**404 **
Not found
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 404
  * 429


Content type
application/json
Copy
`{
 
  *  "phone": "+7 903 *** 98 62", 
 
  *  "statusName": "Принято", 
 
  *  "boxTypeID": 5, 
 
  *  "boxTypeName": "Монопаллеты", 
 
  *  "createDate": "2025-07-15T17:17:45+03:00", 
 
  *  "supplyDate": "2025-07-15T00:00:00+03:00", 
 
  *  "factDate": "2025-07-18T11:37:32+03:00", 
 
  *  "updatedDate": "2025-07-18T12:59:53+03:00", 
 
  *  "warehouseID": 507, 
 
  *  "warehouseName": "Коледино", 
 
  *  "actualWarehouseID": 507, 
 
  *  "actualWarehouseName": "Коледино", 
 
  *  "transitWarehouseID": null, 
 
  *  "transitWarehouseName": "", 
 
  *  "acceptanceCost": 5000, 
 
  *  "paidAcceptanceCoefficient": 10, 
 
  *  "rejectReason": null, 
 
  *  "supplierAssignName": "Магазн", 
 
  *  "storageCoef": "215", 
 
  *  "deliveryCoef": "200", 
 
  *  "quantity": 10, 
 
  *  "readyForSaleQuantity": 0, 
 
  *  "acceptedQuantity": 10, 
 
  *  "unloadingQuantity": 10, 
 
  *  "depersonalizedQuantity": 0 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1{ID}~1goods/get)Supply products /api/v1/supplies/{ID}/goods
gethttps://supplies-api.wildberries.ru/api/v1/supplies/{ID}/goods
https://supplies-api.wildberries.ru/api/v1/supplies/{ID}/goods
Method description
The method returns information about the products in the supply.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 30 requests | 2 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
IDrequired |  integer ID of the supply or the order  
---|---  
##### query Parameters
limit |  integer [ 1 .. 1000 ] Default: 100 Number of objects in the response  
---|---  
offset |  integer Default: 0 From which element to start outputting data  
isPreorderID |  boolean Default: false Search by:
  * `true` — order ID, if you pass the order ID in `ID`
  * `false` — supply ID, if you pass the supply ID in `ID`

  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
  *  { 
    *  "barcode": "1234567891234", 
 
    *  "vendorCode": "wb4sewt0vg", 
 
    *  "nmID": 987456654, 
 
    *  "needKiz": true, 
 
    *  "tnved": "6204430000", 
 
    *  "techSize": "C", 
 
    *  "color": "красный", 
 
    *  "supplierBoxAmount": 10, 
 
    *  "quantity": 10, 
 
    *  "readyForSaleQuantity": 0, 
 
    *  "unloadingQuantity": 0, 
 
    *  "acceptedQuantity": 0 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/Supplies-Information/paths/~1api~1v1~1supplies~1{ID}~1package/get)Supply package /api/v1/supplies/{ID}/package
gethttps://supplies-api.wildberries.ru/api/v1/supplies/{ID}/package
https://supplies-api.wildberries.ru/api/v1/supplies/{ID}/package
Method description
The method returns information about the package of the supply.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 30 requests | 2 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
IDrequired |  integer Supply ID  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`[
  *  { 
    *  "packageCode": "WB_689", 
 
    *  "quantity": 1, 
 
    *  "barcodes": [
      *  { 
        *  "barcode": "1234567891234", 
 
        *  "quantity": 1 
  } 
 ] 
  } 

 ]`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
