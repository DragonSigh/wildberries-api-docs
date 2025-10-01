---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/reports
crawled_at: 2025-10-01T11:31:04.301362
---

  * General
  * Product Management
  * FBS Orders
  * DBW Orders
  * DBS Orders
  * In-Store Pickup Orders
  * FBW Supplies
  * Marketing and Promotions
  * Customer Communication
  * Pricing Plans
  * Analytics and Data
  * Reports
    * Main Reports
    * Warehouses Remains Report
    * Report on Products with Mandatory Labeling
    * Retention Reports
    * Paid Reception
    * Paid Storage
    * Sales by Regions
    * Share of Brand in Sales
    * Hidden Products
    * Goods Return Report
  * Documents and Accounting
  * Wildberries Digital


  * Reports
  * Main Reports
    * getSupplies/api/v1/supplier/incomes
    * getWarehouse/api/v1/supplier/stocks
    * getOrders/api/v1/supplier/orders
    * getSales/api/v1/supplier/sales
  * Warehouses Remains Report
    * getCreate the report/api/v1/warehouse_remains
    * getCheck the status/api/v1/warehouse_remains/tasks/{task_id}/status
    * getGet the report/api/v1/warehouse_remains/tasks/{task_id}/download
  * Report on Products with Mandatory Labeling
    * postReport on products with mandatory labeling/api/v1/analytics/excise-report
  * Retention Reports
    * getSelf-purchases/api/v1/analytics/antifraud-details
    * getSubstitutions/api/v1/analytics/incorrect-attachments
    * getProduct labeling/api/v1/analytics/goods-labeling
    * getCharacteristics change/api/v1/analytics/characteristics-change
  * Paid Reception
    * getCreate the report/api/v1/acceptance_report
    * getCheck the status/api/v1/acceptance_report/tasks/{task_id}/status
    * getGet the report/api/v1/acceptance_report/tasks/{task_id}/download
  * Paid Storage
    * getGenerate the report/api/v1/paid_storage
    * getCheck the status/api/v1/paid_storage/tasks/{task_id}/status
    * getGet the report/api/v1/paid_storage/tasks/{task_id}/download
  * Sales by Regions
    * getGet report/api/v1/analytics/region-sale
  * Share of Brand in Sales
    * getSeller brands/api/v1/analytics/brand-share/brands
    * getParent categories of the brand/api/v1/analytics/brand-share/parent-subjects
    * getGet report/api/v1/analytics/brand-share
  * Hidden Products
    * getBlocked product cards/api/v1/analytics/banned-products/blocked
    * getHidden from the catalog/api/v1/analytics/banned-products/shadowed
  * Goods Return Report
    * getGet report/api/v1/analytics/goods-return


# Reports (reports)
Reports on products, retentions, paid reception, and paid storage
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Reports)Reports
Reports on products, retentions, paid reception, and paid storage
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Main-Reports)Main Reports
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Statistics** category 
You can save reports in Excel format
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Main-Reports/paths/~1api~1v1~1supplier~1incomes/get)Supplies /api/v1/supplier/incomes
gethttps://statistics-api.wildberries.ru/api/v1/supplier/incomes
https://statistics-api.wildberries.ru/api/v1/supplier/incomes
Method description
Supplies of goods for storage in Wildberries warehouses.   
The data is updated every 30 minutes.   
  
For a single response, a conditional limit of 100,000 rows is set. Therefore, more than one request may be necessary to retrieve all supplies. In the second and subsequent requests, use the full value of the `lastChangeDate` field of the last row from the response of the previous request in the `dateFrom` parameter.  
If the response returns an empty array `[]`, all supplies have already been retrieved.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <RFC3339> Date and time of last change on the supplie.  
Date format: RFC3339. You may send date or date with time. Time could be specified in seconds or milliseconds.  
The time stands in Moscow time zone (UTC+3).   
Examples:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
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
    *  "incomeId": 12345, 
 
    *  "number": "", 
 
    *  "date": "2022-05-08T00:00:54", 
 
    *  "lastChangeDate": "2022-05-08T00:44:15.5", 
 
    *  "supplierArticle": "ABCDEF", 
 
    *  "techSize": "0", 
 
    *  "barcode": "2000328074123", 
 
    *  "quantity": 3, 
 
    *  "totalPrice": 0, 
 
    *  "dateClose": "2022-05-08T00:00:00", 
 
    *  "warehouseName": "Подольск", 
 
    *  "nmId": 1234567, 
 
    *  "status": "Принято" 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Main-Reports/paths/~1api~1v1~1supplier~1stocks/get)Warehouse /api/v1/supplier/stocks
gethttps://statistics-api.wildberries.ru/api/v1/supplier/stocks
https://statistics-api.wildberries.ru/api/v1/supplier/stocks
Method description
WB product stock.   
The data is updated every 30 minutes.   
The statistics service does not keep a history of the product stock, so you can only retrieve data about them in real time mode.   
  
For a single response, a conditional limit of 60,000 rows is set. Therefore, more than one request may be necessary to retrieve all leftovers. In the second and subsequent requests, use the full value of the `lastChangeDate` field of the last row from the response of the previous request in the `dateFrom` parameter.  
If the response returns an empty array `[]`, all stocks have already been retrieved.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <RFC3339> Date and time of last change on the product.  
The earliest possible value should be entered to get the total leftover, e.g. `2019-06-20`. Date format: RFC3339. You may send date or date with time. Time could be specified in seconds or milliseconds.  
The time stands in Moscow time zone (UTC+3).   
Examples:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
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
    *  "lastChangeDate": "2023-07-05T11:13:35", 
 
    *  "warehouseName": "Краснодар", 
 
    *  "supplierArticle": "443284", 
 
    *  "nmId": 1439871458, 
 
    *  "barcode": "2037401340280", 
 
    *  "quantity": 33, 
 
    *  "inWayToClient": 1, 
 
    *  "inWayFromClient": 0, 
 
    *  "quantityFull": 34, 
 
    *  "category": "Посуда и инвентарь", 
 
    *  "subject": "Формы для запекания", 
 
    *  "brand": "X", 
 
    *  "techSize": "0", 
 
    *  "Price": 185, 
 
    *  "Discount": 0, 
 
    *  "isSupply": true, 
 
    *  "isRealization": false, 
 
    *  "SCCode": "Tech" 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Main-Reports/paths/~1api~1v1~1supplier~1orders/get)Orders /api/v1/supplier/orders
gethttps://statistics-api.wildberries.ru/api/v1/supplier/orders
https://statistics-api.wildberries.ru/api/v1/supplier/orders
Method description
Orders.   
Data storage is guaranteed for no more than 90 days from the date of sale.   
The data updated every 30 minutes.   
The `srid` field should be used to identify the order.   
1 line means 1 order and means 1 item.   
  
For a single response to a request with `flag=0` or without `flag`, a conditional limit of 80,000 rows is set. Therefore, more than one request may be necessary to retrieve all orders. In the second and subsequent requests, use the full value of the `lastChangeDate` field of the last row from the response of the previous request in the `dateFrom` parameter.  
If the response returns an empty array `[]`, all orders have already been retrieved.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <RFC3339> Date and time of last change on the order.  
Date format: RFC3339. You may send date or date with time. Time could be specified in seconds or milliseconds.  
The time stands in Moscow time zone (UTC+3).   
Examples:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
---|---  
flag |  integer Default: 0 If parameter `flag=0` (or it doesn't exist in requests string), then call of API methods returns data, which value of field `lastChangeDate` (date and time of refreshing info of service) is greater or equal to the given parameter value `dateFrom`. In this case the number of returned rows of data varies from 0 to approximately 100,000.   
If parameter `flag=1`, then information about all orders or sales with the date will be uploaded, that equals to the passed parameter `dateFrom` (in this case the time in the date doesn't matter). Also the number of returned rows of data will be equal to the number of all orders or sales that were made on the specified date, passed in the `dateFrom` parameter.  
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
    *  "date": "2022-03-04T18:08:31", 
 
    *  "lastChangeDate": "2022-03-06T10:11:07", 
 
    *  "warehouseName": "Подольск", 
 
    *  "warehouseType": "Склад продавца", 
 
    *  "countryName": "Россия", 
 
    *  "oblastOkrugName": "Центральный федеральный округ", 
 
    *  "regionName": "Московская", 
 
    *  "supplierArticle": "12345", 
 
    *  "nmId": 1234567, 
 
    *  "barcode": "123453559000", 
 
    *  "category": "Бытовая техника", 
 
    *  "subject": "Мультистайлеры", 
 
    *  "brand": "Тест", 
 
    *  "techSize": "0", 
 
    *  "incomeID": 56735459, 
 
    *  "isSupply": false, 
 
    *  "isRealization": true, 
 
    *  "totalPrice": 1887, 
 
    *  "discountPercent": 18, 
 
    *  "spp": 26, 
 
    *  "finishedPrice": 1145, 
 
    *  "priceWithDisc": 1547, 
 
    *  "isCancel": true, 
 
    *  "cancelDate": "2022-03-09T00:00:00", 
 
    *  "sticker": "926912515", 
 
    *  "gNumber": "34343462218572569531", 
 
    *  "srid": "11.rf9ef11fce1684117b0nhj96222982382.3.0" 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Main-Reports/paths/~1api~1v1~1supplier~1sales/get)Sales /api/v1/supplier/sales
gethttps://statistics-api.wildberries.ru/api/v1/supplier/sales
https://statistics-api.wildberries.ru/api/v1/supplier/sales
Method description
Sales and returns.   
Data storage is guaranteed for no more than 90 days from the date of sale.   
The data updated every 30 minutes.   
The `srid` field should be used to identify the order.   
1 line means 1 sale/return and means 1 item.   
  
For a single response to a request with `flag=0` or without `flag`, a conditional limit of 80,000 rows is set. Therefore, more than one request may be necessary to retrieve all sales and returns. In the second and subsequent requests, use the full value of the `lastChangeDate` field of the last row from the response of the previous request in the `dateFrom` parameter.  
If the response returns an empty array `[]`, all sales and returns have already been retrieved.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <RFC3339> Date and time of last change on the sale/return.  
Date format: RFC3339. You may send date or date with time. Time could be specified in seconds or milliseconds.  
The time stands in Moscow time zone (UTC+3).   
Examples:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
---|---  
flag |  integer Default: 0 If parameter `flag=0` (or it doesn't exist in requests string), then call of API methods returns data, which value of field `lastChangeDate` (date and time of refreshing info of service) is greater or equal to the given parameter value `dateFrom`. In this case the number of returned rows of data varies from 0 to approximately 100,000.   
If parameter `flag=1`, then information about all orders or sales with the date will be uploaded, that equals to the passed parameter `dateFrom` (in this case the time in the date doesn't matter). Also the number of returned rows of data will be equal to the number of all orders or sales that were made on the specified date, passed in the `dateFrom` parameter.  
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
    *  "date": "2022-03-04T18:08:31", 
 
    *  "lastChangeDate": "2022-03-06T10:11:07", 
 
    *  "warehouseName": "Подольск", 
 
    *  "warehouseType": "Склад продавца", 
 
    *  "countryName": "Россия", 
 
    *  "oblastOkrugName": "Центральный федеральный округ", 
 
    *  "regionName": "Московская", 
 
    *  "supplierArticle": "12345", 
 
    *  "nmId": 1234567, 
 
    *  "barcode": "123453559000", 
 
    *  "category": "Бытовая техника", 
 
    *  "subject": "Мультистайлеры", 
 
    *  "brand": "Тест", 
 
    *  "techSize": "0", 
 
    *  "incomeID": 56735459, 
 
    *  "isSupply": false, 
 
    *  "isRealization": true, 
 
    *  "totalPrice": 1887, 
 
    *  "discountPercent": 18, 
 
    *  "spp": 20, 
 
    *  "paymentSaleAmount": 93, 
 
    *  "forPay": 1284.01, 
 
    *  "finishedPrice": 1145, 
 
    *  "priceWithDisc": 1547, 
 
    *  "saleID": "S9993700024", 
 
    *  "sticker": "926912515", 
 
    *  "gNumber": "34343462218572569531", 
 
    *  "srid": "11.rf9ef11fce1684117b0nhj96222982382.3.0" 
  } 

 ]`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report)Warehouses Remains Report
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
To get the report on [WB warehouses remains](https://seller.wildberries.ru/analytics-reports/warehouse-remains):
  1. [Create the report](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains/get).
  2. Wait for the report to be ready. You can [check the status](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains~1tasks~1%7Btask_id%7D~1status/get) of the report readiness. The ready report is stored for 2 hours.
  3. [Get the report](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains~1tasks~1%7Btask_id%7D~1download/get).


##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains/get)Create the report /api/v1/warehouse_remains
gethttps://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains
https://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains
Method description
Creates a task for report generation. The parameters `groupBy` and `filter` can be set in any combination — similar to the [version](https://seller.wildberries.ru/analytics-reports/warehouse-remains) in the personal account.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Default: "ru" Example: locale=ru Language of the `subjectName` and `warehouseName` response fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese. Values of the `warehouseName` are in English

  
---|---  
groupByBrand |  boolean Default: false Example: groupByBrand=true Group by brand  
groupBySubject |  boolean Default: false Example: groupBySubject=true Group by subject  
groupBySa |  boolean Default: false Example: groupBySa=true Group by seller's article  
groupByNm |  boolean Default: false Example: groupByNm=true Group by WB article. If `groupByNm=true`, there will be `volume` field in the response  
groupByBarcode |  boolean Default: false Example: groupByBarcode=true Group by barcode  
groupBySize |  boolean Default: false Example: groupBySize=true Group by size  
filterPics |  integer Default: 0 Example: filterPics=1 Photo filter:
  * `-1` — without photo
  * `0` — do not apply filter
  * `1` — with photo

  
filterVolume |  integer Default: 0 Example: filterVolume=3 Volume filter:
  * `-1` — without dimensions
  * `0` — do not apply filter
  * `3` — over three liters

  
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
`{
  *  "data": {
    *  "taskId": "219eaecf-e532-4bd8-9f15-8036ec1b042d" 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains~1tasks~1{task_id}~1status/get)Check the status /api/v1/warehouse_remains/tasks/{task_id}/status
gethttps://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains/tasks/{task_id}/status
https://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains/tasks/{task_id}/status
Method description
Returns the status of the generation task
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 seconds | 1 request | 5 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Generation task ID  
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
ExpandCollapse
`{
  *  "data": { 
    *  "id": "cad56ec5-91ec-43a2-b5e8-efcf244cf309", 
 
    *  "status": "done" 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report/paths/~1api~1v1~1warehouse_remains~1tasks~1{task_id}~1download/get)Get the report /api/v1/warehouse_remains/tasks/{task_id}/download
gethttps://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains/tasks/{task_id}/download
https://seller-analytics-api.wildberries.ru/api/v1/warehouse_remains/tasks/{task_id}/download
Method description
Returns the report by task ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Generation task ID  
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
ExpandCollapse
`[
  *  { 
    *  "brand": "Wonderful", 
 
    *  "subjectName": "Фотоальбомы", 
 
    *  "vendorCode": "41058/прозрачный", 
 
    *  "nmId": 183804172, 
 
    *  "barcode": "2037031652319", 
 
    *  "techSize": "0", 
 
    *  "volume": 1.33, 
 
    *  "warehouses": [ 
      *  { 
        *  "warehouseName": "В пути до получателей", 
 
        *  "quantity": 14 
  },
 
      *  { 
        *  "warehouseName": "В пути возвраты на склад WB", 
 
        *  "quantity": 4 
  },
 
      *  { 
        *  "warehouseName": "Всего находится на складах", 
 
        *  "quantity": 267 
  },
 
      *  { 
        *  "warehouseName": "Невинномысск", 
 
        *  "quantity": 134 
  },
 
      *  { 
        *  "warehouseName": "Коледино", 
 
        *  "quantity": 133 
  } 
  ] 
  } 

 ]`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Report-on-Products-with-Mandatory-Labeling)Report on Products with Mandatory Labeling
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Report-on-Products-with-Mandatory-Labeling/paths/~1api~1v1~1analytics~1excise-report/post)Report on products with mandatory labeling /api/v1/analytics/excise-report
posthttps://seller-analytics-api.wildberries.ru/api/v1/analytics/excise-report
https://seller-analytics-api.wildberries.ru/api/v1/analytics/excise-report
Method description
Returns operations with labeled products
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 hours | 10 requests | 30 minutes | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
##### Request Body schema: application/json
optional
countries |  Array of strings Items Enum: "AM" "BY" "KG" "KZ" "RU" "UZ" Country code in according with ISO 3166-2. Set the empty parameter to get data without filters by country  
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
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "countries": [ 
    *  "AM",
 
    * "RU"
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
`{
  *  "response": {
    *  "data": [
      *  { 
        *  "name": "Россия", 
 
        *  "price": 100, 
 
        *  "currency_name_short": "AMD", 
 
        *  "excise_short": "0102900254680370215_Re/=lSbNiGD", 
 
        *  "barcode": 2038893425820, 
 
        *  "nm_id": 169085355, 
 
        *  "operation_type_id": 1, 
 
        *  "fiscal_doc_number": 12345678, 
 
        *  "fiscal_dt": "2024-01-01", 
 
        *  "fiscal_drive_number": "string", 
 
        *  "rid": 606217433440, 
 
        *  "srid": "7513432034713632943.1.0" 
  } 
 ] 
 } 

 }`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports)Retention Reports
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports/paths/~1api~1v1~1analytics~1antifraud-details/get)Self-purchases /api/v1/analytics/antifraud-details
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/antifraud-details
https://seller-analytics-api.wildberries.ru/api/v1/analytics/antifraud-details
Method description
Returns report with self-purchase deductions. The report is generated on Wednesdays at 7:00 UTC+4 and contains weekly data. Also you can get all data starting from August 2023.   
  
Self-purchase deduction is 30% of product price. Minimum deduction is 100,000 ₽, if the total product cost delivered to the pick-up point is more than 100,000 ₽ per one week.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
100 minutes | 10 requests | 10 minutes | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
date |  string Example: date=2023-12-01 Date from report period, `YYYY-MM-DD`, for example `2023-12-01`. To get all data from August 2023 do not use this parameter  
---|---  
### Responses
**200 **
Self-purchase deductions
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
`{
  *  "details": [
    *  { 
      *  "nmID": 123456789, 
 
      *  "sum": 3540, 
 
      *  "currency": "RUB", 
 
      *  "dateFrom": "2023-08-23", 
 
      *  "dateTo": "2023-08-29" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports/paths/~1api~1v1~1analytics~1incorrect-attachments/get)Substitutions /api/v1/analytics/incorrect-attachments
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/incorrect-attachments
https://seller-analytics-api.wildberries.ru/api/v1/analytics/incorrect-attachments
Method description
Returns deductions for wrong products, empty boxes and boxes without ordered products but with some other things. Deduction is 100% of order sum.
Maximum of report period is 31 days, data is available starting from June 2023.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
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
`{
  *  "report": [
    *  { 
      *  "amount": 24514.5, 
 
      *  "date": "2023-12-15", 
 
      *  "lostReason": "Подмена. Вместо большой железной дороги поступила маленькая коробка.", 
 
      *  "nmID": 123456789, 
 
      *  "photoUrl": "", 
 
      *  "shkID": 14555724540 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports/paths/~1api~1v1~1analytics~1goods-labeling/get)Product labeling /api/v1/analytics/goods-labeling
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/goods-labeling
https://seller-analytics-api.wildberries.ru/api/v1/analytics/goods-labeling
Method description
Returns a report on deductions for the absence of mandatory product labeling.   
The report contains photos of products where the labeling is absent or cannot be read.   
Data can be obtained for up to 31 days, starting from March 2024
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 minutes | 10 requests | 1 minute | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <date> Example: dateFrom=2024-04-01 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string <date> Example: dateTo=2024-04-30 Report period end, `YYYY-MM-DD`  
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
`{
  *  "report": [
    *  { 
      *  "amount": 1500, 
 
      *  "date": "2024-03-26T01:00:00Z", 
 
      *  "incomeId": 18484008, 
 
      *  "nmID": 49434732, 
 
      *  "photoUrls": [ 
        *  "https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811460999-1.jpg[](https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811460999-1.jpg)",
 
        *  "https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811461000-2.jpg[](https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811461000-2.jpg)",
 
        *  "https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811461001-3.jpg[](https://static-basket-03.wildberries.ru/vol54/photo-fixation-violation-shk-excise/12345678900-1811461001-3.jpg)" 
  ], 
 
      *  "shkID": 17346434621, 
 
      *  "sku": "4630153500834" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports/paths/~1api~1v1~1analytics~1characteristics-change/get)Characteristics change /api/v1/analytics/characteristics-change
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/characteristics-change
https://seller-analytics-api.wildberries.ru/api/v1/analytics/characteristics-change
Method description
Returns a report on deductions for changing product characteristics. If any products do not match the declared colors and sizes after acceptance and are relabeled at the warehouse, a fine is imposed on these products.   
Data can be obtained for up to 31 days, starting from 28 December 2021.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 minutes | 10 requests | 1 minute | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <date> Example: dateFrom=2024-04-01 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string <date> Example: dateTo=2024-04-30 Report period end, `YYYY-MM-DD`  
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
`{
  *  "report": [
    *  { 
      *  "amount": 135890, 
 
      *  "date": "2024-03-01T01:00:00Z", 
 
      *  "newBarcode": "22222222222222", 
 
      *  "newColor": "темно-синий,голубой", 
 
      *  "newSa": "hjt13/темно-синий,голубой", 
 
      *  "newShkID": 44444444444, 
 
      *  "newSize": "80", 
 
      *  "nmID": 123654789, 
 
      *  "oldBarcode": "111111111111111", 
 
      *  "oldColor": "темно-синий,голубой", 
 
      *  "oldSa": "hjt13/темно-синий,голубой", 
 
      *  "oldShkID": 333333333, 
 
      *  "oldSize": "43" 
  } 
 ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception)Paid Reception
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
To get the report on [Paid Reception](https://seller.wildberries.ru/analytics-reports/acceptance-report):
  1. [Create the report](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report/get).
  2. Wait for the report to be ready. You can [check the status](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report~1tasks~1%7Btask_id%7D~1status/get) of the report readiness. The ready report is stored for 2 hours.
  3. [Get the report](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report~1tasks~1%7Btask_id%7D~1download/get).


##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report/get)Create the report /api/v1/acceptance_report
gethttps://seller-analytics-api.wildberries.ru/api/v1/acceptance_report
https://seller-analytics-api.wildberries.ru/api/v1/acceptance_report
Method description
Creates a task for report generation.  
  
Maximum of report period is 31 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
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
`{
  *  "data": {
    *  "taskId": "219eaecf-e532-4bd8-9f15-8036ec1b042d" 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report~1tasks~1{task_id}~1status/get)Check the status /api/v1/acceptance_report/tasks/{task_id}/status
gethttps://seller-analytics-api.wildberries.ru/api/v1/acceptance_report/tasks/{task_id}/status
https://seller-analytics-api.wildberries.ru/api/v1/acceptance_report/tasks/{task_id}/status
Method description
Returns the status of the generation task
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 seconds | 1 request | 5 seconds | 1 request  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Generation task ID  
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
ExpandCollapse
`{
  *  "data": { 
    *  "id": "cad56ec5-91ec-43a2-b5e8-efcf244cf309", 
 
    *  "status": "done" 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception/paths/~1api~1v1~1acceptance_report~1tasks~1{task_id}~1download/get)Get the report /api/v1/acceptance_report/tasks/{task_id}/download
gethttps://seller-analytics-api.wildberries.ru/api/v1/acceptance_report/tasks/{task_id}/download
https://seller-analytics-api.wildberries.ru/api/v1/acceptance_report/tasks/{task_id}/download
Method description
Returns the report by task ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Generation task ID  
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
ExpandCollapse
`[
  *  { 
    *  "count": 40, 
 
    *  "giCreateDate": "2025-03-04", 
 
    *  "incomeId": 11834106, 
 
    *  "nmID": 123456789, 
 
    *  "shkCreateDate": "2025-03-14", 
 
    *  "subjectName": "Добавки пищевые", 
 
    *  "total": 873.04 
  } 

 ]`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage)Paid Storage
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
To get the report:
  1. [Generate the report](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage/get)
  2. Check if the report is generated with [Check the status](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage~1tasks~1%7Btask_id%7D~1status/get) method. Generated report is available during 2 hours.
  3. [Get the report](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage~1tasks~1%7Btask_id%7D~1download/get)


##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage/get)Generate the report /api/v1/paid_storage
gethttps://seller-analytics-api.wildberries.ru/api/v1/paid_storage
https://seller-analytics-api.wildberries.ru/api/v1/paid_storage
Method description
Create a task to generate a report. Maximum of report period — 8 days
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string Example: dateFrom=2022-01-01 Start of the report period, RFC3339 format. Date or date and time, for example:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
---|---  
dateTorequired |  string Example: dateTo=2022-01-09 End of the report period, RFC3339 format. Date or date and time, for example:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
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
`{
  *  "data": {
    *  "taskId": "219eaecf-e532-4bd8-9f15-8036ec1b042d" 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage~1tasks~1{task_id}~1status/get)Check the status /api/v1/paid_storage/tasks/{task_id}/status
gethttps://seller-analytics-api.wildberries.ru/api/v1/paid_storage/tasks/{task_id}/status
https://seller-analytics-api.wildberries.ru/api/v1/paid_storage/tasks/{task_id}/status
Method description
Returns the status of task
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 seconds | 1 request | 5 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Task ID  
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
ExpandCollapse
`{
  *  "data": { 
    *  "id": "cad56ec5-91ec-43a2-b5e8-efcf244cf309", 
 
    *  "status": "done" 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage/paths/~1api~1v1~1paid_storage~1tasks~1{task_id}~1download/get)Get the report /api/v1/paid_storage/tasks/{task_id}/download
gethttps://seller-analytics-api.wildberries.ru/api/v1/paid_storage/tasks/{task_id}/download
https://seller-analytics-api.wildberries.ru/api/v1/paid_storage/tasks/{task_id}/download
Method description
Returns the report by task ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
task_idrequired |  string Example: 06e06887-9d9f-491f-b16a-bb1766fcb8d2 Task ID  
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
ExpandCollapse
`[
  *  { 
    *  "date": "2023-10-01", 
 
    *  "logWarehouseCoef": 1, 
 
    *  "officeId": 507, 
 
    *  "warehouse": "Коледино", 
 
    *  "warehouseCoef": 1.7, 
 
    *  "giId": 123456, 
 
    *  "chrtId": 1234567, 
 
    *  "size": "0", 
 
    *  "barcode": "", 
 
    *  "subject": "Маски одноразовые", 
 
    *  "brand": "1000 Каталог", 
 
    *  "vendorCode": "567383", 
 
    *  "nmId": 1234567, 
 
    *  "volume": 12, 
 
    *  "calcType": "короба: без габаритов", 
 
    *  "warehousePrice": 7.65, 
 
    *  "barcodesCount": 1, 
 
    *  "palletPlaceCode": 0, 
 
    *  "palletCount": 0, 
 
    *  "originalDate": "2023-03-01", 
 
    *  "loyaltyDiscount": 10, 
 
    *  "tariffFixDate": "2023-10-01", 
 
    *  "tariffLowerDate": "2023-11-01" 
  } 

 ]`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Sales-by-Regions)Sales by Regions
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Sales-by-Regions/paths/~1api~1v1~1analytics~1region-sale/get)Get report /api/v1/analytics/region-sale
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/region-sale
https://seller-analytics-api.wildberries.ru/api/v1/analytics/region-sale
Method description
Returns sales data grouped by regions of the countries. You can obtain a report for a maximum of 31 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
---|---  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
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
`{
  *  "report": [
    *  { 
      *  "cityName": "деревня Суханово", 
 
      *  "countryName": "Россия", 
 
      *  "foName": "Центральный федеральный округ", 
 
      *  "nmID": 177974431, 
 
      *  "regionName": "Московская область", 
 
      *  "sa": "112233445566778899", 
 
      *  "saleInvoiceCostPrice": 592.11, 
 
      *  "saleInvoiceCostPricePerc": 43.0547333297454, 
 
      *  "saleItemInvoiceQty": 4 
  } 
 ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales)Share of Brand in Sales
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
[Reports](https://seller.wildberries.ru/analytics-reports/brand-share) on the seller's brand share in sales.
To [obtain a report](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share/get), you will need:
  1. [Brand names](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share~1brands/get).
  2. [ID and names of categories](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share~1parent-subjects/get).


You can get a report for a maximum of one year
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share~1brands/get)Seller brands /api/v1/analytics/brand-share/brands
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share/brands
https://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share/brands
Method description
Returns the list of the seller brands.
You can only get brands that:
  * were sold in the last 90 days
  * are in WB


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 10 requests  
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
`{
  *  "data": [ 
    *  "1000 | Каталог",
 
    *  "1000 Каталог",
 
    *  "AndBerries",
 
    *  "H&M",
 
    *  "Mirtex",
 
    *  "PlayToday",
 
    *  "Test1",
 
    *  "WOW",
 
    *  "[\"Colambetta\"]",
 
    *  "dubs",
 
    *  "test",
 
    *  "Бест Трикотаж",
 
    * "Тест"
  ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share~1parent-subjects/get)Parent categories of the brand /api/v1/analytics/brand-share/parent-subjects
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share/parent-subjects
https://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share/parent-subjects
Method description
Returns parent categories of the brand.
Data can be obtained starting from 1 November 2022, for up to 365 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 seconds | 1 request | 5 seconds | 20 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Default: "ru" Example: locale=ru Language of the response field `parentName`:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

  
---|---  
brandrequired |  string Example: brand=H%26M Brand  
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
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
`{
  *  "data": [ 
    *  { 
      *  "parentId": 3, 
 
      *  "parentName": "Аксессуары" 
  },
 
    *  { 
      *  "parentId": 7, 
 
      *  "parentName": "Игрушки" 
  },
 
    *  { 
      *  "parentId": 1, 
 
      *  "parentName": "Одежда" 
  },
 
    *  { 
      *  "parentId": 239, 
 
      *  "parentName": "Спортивный товар" 
  } 
  ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales/paths/~1api~1v1~1analytics~1brand-share/get)Get report /api/v1/analytics/brand-share
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share
https://seller-analytics-api.wildberries.ru/api/v1/analytics/brand-share
Method description
Returns a report on the brand's share in sales.
Data can be obtained starting from 1 November 2022, for up to 365 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 seconds | 1 request | 5 seconds | 20 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
parentIdrequired |  integer Example: parentId=1 Parent category ID  
---|---  
brandrequired |  string Example: brand=H%26M Brand  
dateFromrequired |  string Example: dateFrom=2025-02-28 Report period start, `YYYY-MM-DD`  
dateTorequired |  string Example: dateTo=2025-03-21 Report period end, `YYYY-MM-DD`  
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
`{
  *  "report": [ 
    *  { 
      *  "applyDate": "2023-10-31", 
 
      *  "brandRating": 5, 
 
      *  "pricePercent": 0.68, 
 
      *  "qtyPercent": 1 
  },
 
    *  { 
      *  "applyDate": "2023-11-01", 
 
      *  "brandRating": 5, 
 
      *  "pricePercent": 0.65, 
 
      *  "qtyPercent": 0.99 
  },
 
    *  { 
      *  "applyDate": "2023-11-02", 
 
      *  "brandRating": 4, 
 
      *  "pricePercent": 0.74, 
 
      *  "qtyPercent": 1.23 
  },
 
    *  { 
      *  "applyDate": "2023-11-03", 
 
      *  "brandRating": 2, 
 
      *  "pricePercent": 0.76, 
 
      *  "qtyPercent": 1.39 
  } 
  ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Hidden-Products)Hidden Products
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Hidden-Products/paths/~1api~1v1~1analytics~1banned-products~1blocked/get)Blocked product cards /api/v1/analytics/banned-products/blocked
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/banned-products/blocked
https://seller-analytics-api.wildberries.ru/api/v1/analytics/banned-products/blocked
Method description
Returns the list of [blocked product cards](https://seller.wildberries.ru/analytics-reports/banned-products)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
sortrequired |  string Enum: "brand" "nmId" "title" "vendorCode" "reason" Example: sort=nmId Sorting
  * `brand` — by brand
  * `nmId` — by WB article
  * `title` — by product title
  * `vendorCode` — by seller's article
  * `reason` — by reason for blocking

  
---|---  
orderrequired |  string Enum: "desc" "asc" Example: order=asc Data order
  * `desc` — from the largest numeric value to the smallest, from the last alphabetical value to the first
  * `asc` — from the smallest numeric value to the largest, from the first alphabetical value to the last

  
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
`{
  *  "report": [
    *  { 
      *  "brand": "Тест22", 
 
      *  "nmId": 82722944, 
 
      *  "title": "Гуминовые кислоты - биоактивный противовирусный комплекс на", 
 
      *  "vendorCode": "пкdeир76", 
 
      *  "reason": "Контактные данные Продавца и ссылки на иные сайты/группы/сообщества на фотографиях Товара" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Hidden-Products/paths/~1api~1v1~1analytics~1banned-products~1shadowed/get)Hidden from the catalog /api/v1/analytics/banned-products/shadowed
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/banned-products/shadowed
https://seller-analytics-api.wildberries.ru/api/v1/analytics/banned-products/shadowed
Method description
Returns the list of products [hidden from the catalog](https://seller.wildberries.ru/analytics-reports/banned-products/shadowed)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
sortrequired |  string Enum: "brand" "nmId" "title" "vendorCode" "nmRating" Example: sort=title Sorting
  * `brand` — by brand
  * `nmId` — by WB article
  * `title` — by product title
  * `vendorCode` — by seller's article
  * `nmRating` — by card rating

  
---|---  
orderrequired |  string Enum: "desc" "asc" Example: order=desc Data order
  * `desc` — from the largest numeric value to the smallest, from the last alphabetical value to the first
  * `asc` — from the smallest numeric value to the largest, from the first alphabetical value to the last

  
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
`{
  *  "report": [
    *  { 
      *  "brand": "Трикотаж", 
 
      *  "nmId": 166658151, 
 
      *  "title": "ВАЗ", 
 
      *  "vendorCode": "DP02/черный", 
 
      *  "nmRating": 3.1 
  } 
 ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/reports#tag/Goods-Return-Report)Goods Return Report
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
##  [](https://dev.wildberries.ru/en/openapi/reports#tag/Goods-Return-Report/paths/~1api~1v1~1analytics~1goods-return/get)Get report /api/v1/analytics/goods-return
gethttps://seller-analytics-api.wildberries.ru/api/v1/analytics/goods-return
https://seller-analytics-api.wildberries.ru/api/v1/analytics/goods-return
Method description
Returns a list of [goods returns to the seller](https://seller.wildberries.ru/analytics-reports/goods-return). With one request, you can obtain a report for a maximum of 31 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <date> Example: dateFrom=2024-08-13 Beginning date of the reporting period  
---|---  
dateTorequired |  string <date> Example: dateTo=2024-08-27 End date of the reporting period  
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
`{
  *  "report": [
    *  { 
      *  "barcode": "1680063403480", 
 
      *  "brand": "dub", 
 
      *  "completedDt": "2025-03-31T11:33:53", 
 
      *  "dstOfficeAddress": "Жуковский Улица Маяковского 19", 
 
      *  "dstOfficeId": 310105, 
 
      *  "expiredDt": "2025-03-31T11:33:53", 
 
      *  "isStatusActive": 0, 
 
      *  "nmId": 12862181, 
 
      *  "orderDt": "2024-08-26", 
 
      *  "orderId": 2034240826, 
 
      *  "readyToReturnDt": "2025-01-31T08:33:50", 
 
      *  "reason": "Цвет", 
 
      *  "returnType": "Возврат заблокированного товара", 
 
      *  "shkId": 23411783472, 
 
      *  "srid": "ad3817664d3046c5a8d55054d8be96d6", 
 
      *  "status": "В пути в пвз", 
 
      *  "stickerId": "33811984302", 
 
      *  "subjectName": "Багажные бирки", 
 
      *  "techSize": "0" 
  } 
 ] 

 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
