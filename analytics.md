---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/analytics
crawled_at: 2025-10-01T11:30:57.094629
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
    * Sales Funnel
    * Search Queries
    * Stocks Report
    * Seller Analytics CSV
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * Analytics and Data
  * Sales Funnel
    * postRetrieving product card (PC) statistics for a selected period, based on nmID/items/brands/labels/api/v2/nm-report/detail
    * postProduct Cards Statistics by Days/api/v2/nm-report/detail/history
    * postProduct Cards Group Statistics by Days/api/v2/nm-report/grouped/history
  * Search Queries
    * postMain Page/api/v2/search-report/report
    * postPagination by Groups/api/v2/search-report/table/groups
    * postPagination by Products Within a Group/api/v2/search-report/table/details
    * postSearch Texts by Product/api/v2/search-report/product/search-texts
    * postOrders and Positions by Product Search Texts/api/v2/search-report/product/orders
  * Stocks Report
    * postGroup data/api/v2/stocks-report/products/groups
    * postProduct data/api/v2/stocks-report/products/products
    * postSize data/api/v2/stocks-report/products/sizes
    * postWarehouse data/api/v2/stocks-report/offices
  * Seller Analytics CSV
    * postCreate the report/api/v2/nm-report/downloads
    * getGet the reports list/api/v2/nm-report/downloads
    * postRegenerate the report/api/v2/nm-report/downloads/retry
    * getGet the report/api/v2/nm-report/downloads/file/{downloadId}


# Analytics and Data (analytics)
Data on seller analytics.
#  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Analytics-and-Data)Analytics and Data
Data on seller analytics.
#  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel)Sales Funnel
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
These methods can be used to obtain a [report on sales funnel](https://seller.wildberries.ru/content-analytics/interactive-report).
**Time Zones**
IANA format, the current list can be viewed 
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel/paths/~1api~1v2~1nm-report~1detail/post)Retrieving product card (PC) statistics for a selected period, based on nmID/items/brands/labels /api/v2/nm-report/detail
posthttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/detail
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/detail
Method description
Retrieving statistics for product cards (PC) for a selected period, based on nmID/items/brands/labels.  
The fields `brandNames`, `objectIDs`, `tagIDs`, `nmIDs` can be empty, in which case statistics for all product cards from the seller are included in the response.  
When multiple fields are selected, the response includes data for cards that have all the selected fields. Pagination is supported. You can obtain a report for a maximum of one last year (365 days).  
Also, in the data where information about the previous period is provided:
  * In `previousPeriod`, the data is for the same period as in `selectedPeriod`.
  * If the start date of `previousPeriod` is earlier than a year ago from the current date, it will be adjusted as follows: `previousPeriod.start = current date — 365 days.`


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
brandNames |  Array of strings Brands  
---|---  
objectIDs |  Array of integers <int32> [ items <int32 > ] Item Identifiers  
tagIDs |  Array of integers <int32> [ items <int32 > ] Numeric label identifiers  
nmIDs |  Array of integers <int32> [ items <int32 > ] WB articles  
timezone |  string Timezone.  
If not specified, the default is Europe/Moscow  
periodrequired |  object Period  
orderBy |  object Sorting parameters. If not specified, the default is "openCard" with descending order.   
All sorting options `field`:
  * `openCard` — by card opening (transition to the product page)
  * `addToCart` — by additions to the cart
  * `orders` — by the number of orders
  * `avgRubPrice` — by average price in rubles
  * `ordersSumRub` — by the total order amount in rubles
  * `stockMpQty` — by the quantity of marketplace stock (pieces)
  * `stockWbQty` — by the quantity of warehouse stock (pieces)
  * `cancelSumRub` — by the sum of returns in rubles
  * `cancelCount` — by the number of returns
  * `buyoutCount` — by the number of buyouts
  * `buyoutSumRub` — by the total buyout amount in rubles

  
pagerequired |  integer <int32> Page  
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
 
  *  "brandNames": [
    * "Some"
 ], 
 
  *  "objectIDs": [
    * 358
 ], 
 
  *  "tagIDs": [
    * 123
 ], 
 
  *  "nmIDs": [
    * 1234567
 ], 
 
  *  "timezone": "Europe/Moscow", 
 
  *  "period": { 
    *  "begin": "2023-06-01 20:05:32", 
 
    *  "end": "2024-03-01 20:05:32" 
  }, 
 
  *  "orderBy": { 
    *  "field": "ordersSumRub", 
 
    *  "mode": "asc" 
  }, 
 
  *  "page": 1 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Example
NmReportDetailResponse NmReportDetailResponseEmptyNmReportDetailResponse
Copy
ExpandCollapse
`{
 
  *  "data": { 
    *  "page": 1, 
 
    *  "isNextPage": true, 
 
    *  "cards": [
      *  { 
        *  "nmID": 1234567, 
 
        *  "vendorCode": "supplierVendor", 
 
        *  "brandName": "Some", 
 
        *  "tags": [
          *  { 
            *  "id": 123, 
 
            *  "name": "Sale" 
  } 
 ], 
 
        *  "object": { 
          *  "id": 447, 
 
          *  "name": "Кондиционеры для волос" 
  }, 
 
        *  "statistics": { 
          *  "selectedPeriod": { 
            *  "begin": "2023-06-01 20:05:32", 
 
            *  "end": "2024-03-01 20:05:32", 
 
            *  "openCardCount": 0, 
 
            *  "addToCartCount": 0, 
 
            *  "ordersCount": 0, 
 
            *  "ordersSumRub": 0, 
 
            *  "buyoutsCount": 0, 
 
            *  "buyoutsSumRub": 0, 
 
            *  "cancelCount": 0, 
 
            *  "cancelSumRub": 0, 
 
            *  "avgPriceRub": 0, 
 
            *  "avgOrdersCountPerDay": 0, 
 
            *  "conversions": { 
              *  "addToCartPercent": 0, 
 
              *  "cartToOrderPercent": 0, 
 
              *  "buyoutsPercent": 0 
  } 
  }, 
 
          *  "previousPeriod": { 
            *  "begin": "2023-05-07 20:05:31", 
 
            *  "end": "2023-06-01 20:05:31", 
 
            *  "openCardCount": 0, 
 
            *  "addToCartCount": 0, 
 
            *  "ordersCount": 1, 
 
            *  "ordersSumRub": 1262, 
 
            *  "buyoutsCount": 1, 
 
            *  "buyoutsSumRub": 1262, 
 
            *  "cancelCount": 0, 
 
            *  "cancelSumRub": 0, 
 
            *  "avgPriceRub": 1262, 
 
            *  "avgOrdersCountPerDay": 0.04, 
 
            *  "conversions": { 
              *  "addToCartPercent": 0, 
 
              *  "cartToOrderPercent": 0, 
 
              *  "buyoutsPercent": 100 
  } 
  }, 
 
          *  "periodComparison": { 
            *  "openCardDynamics": 0, 
 
            *  "addToCartDynamics": 0, 
 
            *  "ordersCountDynamics": -100, 
 
            *  "ordersSumRubDynamics": -100, 
 
            *  "buyoutsCountDynamics": -100, 
 
            *  "buyoutsSumRubDynamics": -100, 
 
            *  "cancelCountDynamics": 0, 
 
            *  "cancelSumRubDynamics": 0, 
 
            *  "avgOrdersCountPerDayDynamics": 0, 
 
            *  "avgPriceRubDynamics": -100, 
 
            *  "conversions": { 
              *  "addToCartPercent": 0, 
 
              *  "cartToOrderPercent": 0, 
 
              *  "buyoutsPercent": -100 
  } 
  } 
  }, 
 
        *  "stocks": { 
          *  "stocksMp": 0, 
 
          *  "stocksWb": 0 
  } 
  } 
 ] 
  }, 
 
  *  "error": true, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": [
    *  { 
      *  "field": "string", 
 
      *  "description": "string" 
  } 
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel/paths/~1api~1v2~1nm-report~1detail~1history/post)Product Cards Statistics by Days /api/v2/nm-report/detail/history
posthttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/detail/history
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/detail/history
Method description
Retrieving product card statistics by days for selected `nmID`(s). You can obtain a report for a maximum of one last week. To obtain reports for a period of up to one year, subscribe to [Jam extended analytics](https://seller.wildberries.ru/monetization/jam).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDsrequired |  Array of integers <int32> [ items <int32 > ] WB article (maximum 20)  
---|---  
periodrequired |  object Period  
timezone |  string Timezone.  
If not specified, the default is Europe/Moscow  
aggregationLevel |  string Aggregation Type. If not specified, the default is aggregation by days.   
Available aggregation levels: `day`, `week`, `month`  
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
 
  *  "nmIDs": [
    * 1234567
 ], 
 
  *  "period": { 
    *  "begin": "2023-06-20", 
 
    *  "end": "2023-06-22" 
  }, 
 
  *  "timezone": "Europe/Moscow", 
 
  *  "aggregationLevel": "day" 
 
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
 
  *  "data": [
    *  { 
      *  "nmID": 1234567, 
 
      *  "imtName": "Product Name", 
 
      *  "vendorCode": "supplierVendor", 
 
      *  "history": [
        *  { 
          *  "dt": "2023-06-20", 
 
          *  "openCardCount": 26, 
 
          *  "addToCartCount": 1, 
 
          *  "ordersCount": 0, 
 
          *  "ordersSumRub": 0, 
 
          *  "buyoutsCount": 0, 
 
          *  "buyoutsSumRub": 0, 
 
          *  "buyoutPercent": 0, 
 
          *  "addToCartConversion": 3.8, 
 
          *  "cartToOrderConversion": 0 
  } 
 ] 
  } 
 ], 
 
  *  "error": true, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": [
    *  { 
      *  "field": "string", 
 
      *  "description": "string" 
  } 
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel/paths/~1api~1v2~1nm-report~1grouped~1history/post)Product Cards Group Statistics by Days /api/v2/nm-report/grouped/history
posthttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/grouped/history
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/grouped/history
Method description
Retrieving product card statistics by days for a period, grouped by items, brands, and labels.  
The fields `brandNames`, `objectIDs`, `tagIDs` can be left empty, in which case grouping is done for all seller's product cards.  
In the request, the product, brand, and label count should not exceed 16. You can obtain a report for a maximum of one last week. To obtain reports for a period of up to one year, subscribe to [Jam extended analytics](https://seller.wildberries.ru/monetization/jam).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
objectIDs |  Array of integers <int32> [ items <int32 > ] Item Identifiers  
---|---  
brandNames |  Array of strings Brands  
tagIDs |  Array of integers <int32> [ items <int32 > ] Numeric label identifiers  
periodrequired |  object Period  
timezone |  string Timezone.  
If not specified, the default is Europe/Moscow  
aggregationLevel |  string Aggregation Type. If not specified, the default is aggregation  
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
 
  *  "objectIDs": [
    * 358
 ], 
 
  *  "brandNames": [
    * "Some"
 ], 
 
  *  "tagIDs": [
    * 123
 ], 
 
  *  "period": { 
    *  "begin": "2023-06-21", 
 
    *  "end": "2023-06-23" 
  }, 
 
  *  "timezone": "Europe/Moscow", 
 
  *  "aggregationLevel": "day" 
 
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
 
  *  "data": [
    *  { 
      *  "object": { 
        *  "id": 358, 
 
        *  "name": "Shampoos" 
  }, 
 
      *  "brandName": "Some", 
 
      *  "tag": { 
        *  "id": 123, 
 
        *  "name": "Sale" 
  }, 
 
      *  "history": [
        *  { 
          *  "dt": "2023-06-21", 
 
          *  "openCardCount": 0, 
 
          *  "addToCartCount": 0, 
 
          *  "ordersCount": 0, 
 
          *  "ordersSumRub": 0, 
 
          *  "buyoutsCount": 0, 
 
          *  "buyoutsSumRub": 0, 
 
          *  "buyoutPercent": 0, 
 
          *  "addToCartConversion": 0, 
 
          *  "cartToOrderConversion": 0 
  } 
 ] 
  } 
 ], 
 
  *  "error": true, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": [
    *  { 
      *  "field": "string", 
 
      *  "description": "string" 
  } 
 ] 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries)Search Queries
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
These methods can be used to obtain a [report on search queries](https://seller.wildberries.ru/content-analytics/search-phrase).
You can use these methods only with [Jam](https://seller.wildberries.ru/monetization/jam) subscription
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1report/post)Main Page /api/v2/search-report/report
posthttps://seller-analytics-api.wildberries.ru/api/v2/search-report/report
https://seller-analytics-api.wildberries.ru/api/v2/search-report/report
Method description
Forms a dataset for the main report page with:
  * General information
  * Product positions
  * Data on visibility and transitions to the product card
  * Data for the table by groups


To obtain additional data in the table, use a separate request for:
  * Pagination by groups
  * Retrieval of products within a group


Additional parameters for selecting the list of products in the table:
  * `positionCluster` — average position in search


The parameters `includeSubstitutedSKUs` and `includeSearchTexts` cannot both be set to `false`
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
currentPeriodrequired |  object (Period)  Current period  
---|---  
pastPeriod |  object (pastPeriod)  Previous period for comparison. Number of days — less than or equal to `currentPeriod`  
nmIds |  Array of integers <int32> [ items <int32 > ] List of WB article numbers for filtering  
subjectIds |  Array of integers <int32> [ items <int32 > ] List of subject IDs for filtering  
brandNames |  Array of strings List of brands for filtering  
tagIds |  Array of integers <int64> [ items <int64 > ] List of label IDs for filtering  
positionClusterrequired |  string (PositionCluster)  Enum: "all" "firstHundred" "secondHundred" "below" Which average search position of products to display in the report:
  * `all` — all
  * `firstHundred` — from 1 to 100
  * `secondHundred` — from 101 to 200
  * `below` — from 201 and below

  
orderByrequired |  object (OrderBy)  Sorting parameters  
includeSubstitutedSKUs |  boolean Default: true Show data for direct queries with [promo items](https://seller.wildberries.ru/help-center/article/A-524)  
includeSearchTexts |  boolean Default: true Show data for search queries without promo items  
limitrequired |  integer <uint32> <= 1000 Number of product groups in the response  
offsetrequired |  integer <uint32> From which element to start outputting data  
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
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "pastPeriod": { 
    *  "start": "2024-02-08", 
 
    *  "end": "2024-02-08" 
  }, 
 
  *  "nmIds": [ 
    *  162579635,
 
    * 166699779
  ], 
 
  *  "subjectIds": [ 
    *  32,
 
    * 64
  ], 
 
  *  "brandNames": [ 
    *  "Adidas",
 
    * "Nike"
  ], 
 
  *  "tagIds": [ 
    *  3,
 
    *  5,
 
    * 6
  ], 
 
  *  "positionCluster": "all", 
 
  *  "orderBy": { 
    *  "field": "avgPosition", 
 
    *  "mode": "asc" 
  }, 
 
  *  "includeSubstitutedSKUs": true, 
 
  *  "includeSearchTexts": false, 
 
  *  "limit": 130, 
 
  *  "offset": 50 
 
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
  *  "data": { 
    *  "commonInfo": { 
      *  "supplierRating": { 
        *  "current": 5.3, 
 
        *  "dynamics": 5.4 
  }, 
 
      *  "advertisedProducts": { 
        *  "current": 5, 
 
        *  "dynamics": 50 
  }, 
 
      *  "totalProducts": 150 
  }, 
 
    *  "positionInfo": { 
      *  "average": { 
        *  "current": 5, 
 
        *  "dynamics": 50 
  }, 
 
      *  "median": { 
        *  "current": 5, 
 
        *  "dynamics": 50 
  }, 
 
      *  "chartItems": [
        *  { 
          *  "dt": "2024-10-19", 
 
          *  "average": 1, 
 
          *  "median": 1 
  } 
 ], 
 
      *  "clusters": { 
        *  "firstHundred": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "secondHundred": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "below": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  } 
  } 
  }, 
 
    *  "visibilityInfo": { 
      *  "visibility": { 
        *  "current": 5, 
 
        *  "dynamics": 50 
  }, 
 
      *  "openCard": { 
        *  "current": 5, 
 
        *  "dynamics": 50 
  }, 
 
      *  "byDay": [
        *  { 
          *  "dt": "2024-02-10", 
 
          *  "visibility": 100, 
 
          *  "open": 124 
  } 
 ], 
 
      *  "byWeek": [
        *  { 
          *  "dt": "2024-02-10", 
 
          *  "visibility": 100, 
 
          *  "open": 124 
  } 
 ], 
 
      *  "byMonth": [
        *  { 
          *  "dt": "2024-02-10", 
 
          *  "visibility": 100, 
 
          *  "open": 124 
  } 
 ] 
  }, 
 
    *  "groups": [
      *  { 
        *  "subjectName": "Phones", 
 
        *  "subjectId": 50, 
 
        *  "brandName": "Apple", 
 
        *  "tagName": "phones", 
 
        *  "tagId": 65, 
 
        *  "metrics": { 
          *  "avgPosition": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "openCard": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "addToCart": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "openToCart": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "orders": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "cartToOrder": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "visibility": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  } 
  }, 
 
        *  "items": [
          *  { 
            *  "nmId": 268913787, 
 
            *  "name": "iPhone 13 256 ГБ Серебристый", 
 
            *  "vendorCode": "wb3ha2668w", 
 
            *  "subjectName": "Смартфоны", 
 
            *  "brandName": "Apple", 
 
            *  "mainPhoto": "", 
 
            *  "isAdvertised": false, 
 
            *  "isSubstitutedSKU": true, 
 
            *  "isCardRated": true, 
 
            *  "rating": 6, 
 
            *  "feedbackRating": 1, 
 
            *  "price": { 
              *  "minPrice": 150, 
 
              *  "maxPrice": 300 
  }, 
 
            *  "avgPosition": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "openCard": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "addToCart": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "openToCart": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "orders": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "cartToOrder": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "visibility": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  } 
  } 
 ] 
  } 
 ] 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1table~1groups/post)Pagination by Groups /api/v2/search-report/table/groups
posthttps://seller-analytics-api.wildberries.ru/api/v2/search-report/table/groups
https://seller-analytics-api.wildberries.ru/api/v2/search-report/table/groups
Method description
Pagination by groups in the report. It is possible only if there is a filter by brand, subject, or tag.
Additional parameters for selecting the list of products in the table:
  * `positionCluster` — average position in search


The parameters `includeSubstitutedSKUs` and `includeSearchTexts` cannot both be set to `false`
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
currentPeriodrequired |  object (Period)  Current period  
---|---  
pastPeriod |  object (pastPeriod)  Previous period for comparison. Number of days — less than or equal to `currentPeriod`  
nmIds |  Array of integers <int32> [ items <int32 > ] List of WB article numbers for filtering  
subjectIds |  Array of integers <int32> [ items <int32 > ] List of subject IDs for filtering  
brandNames |  Array of strings List of brands for filtering  
tagIds |  Array of integers <int64> [ items <int64 > ] List of label IDs for filtering  
orderByrequired |  object (OrderByGrTe)  Sorting parameters  
positionClusterrequired |  string (PositionCluster)  Enum: "all" "firstHundred" "secondHundred" "below" Which average search position of products to display in the report:
  * `all` — all
  * `firstHundred` — from 1 to 100
  * `secondHundred` — from 101 to 200
  * `below` — from 201 and below

  
includeSubstitutedSKUs |  boolean Default: true Show data for direct queries with [promo items](https://seller.wildberries.ru/help-center/article/A-524)  
includeSearchTexts |  boolean Default: true Show data for search queries without promo items  
limitrequired |  integer <uint32> <= 1000 Number of product groups in the response  
offsetrequired |  integer <uint32> From which element to start outputting data  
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
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "pastPeriod": { 
    *  "start": "2024-02-08", 
 
    *  "end": "2024-02-08" 
  }, 
 
  *  "nmIds": [ 
    *  162579635,
 
    * 166699779
  ], 
 
  *  "subjectIds": [ 
    *  64,
 
    * 334
  ], 
 
  *  "brandNames": [ 
    *  "nille",
 
    * "aikas"
  ], 
 
  *  "tagIds": [ 
    *  32,
 
    * 53
  ], 
 
  *  "orderBy": { 
    *  "field": "avgPosition", 
 
    *  "mode": "asc" 
  }, 
 
  *  "positionCluster": "all", 
 
  *  "includeSubstitutedSKUs": true, 
 
  *  "includeSearchTexts": false, 
 
  *  "limit": 130, 
 
  *  "offset": 50 
 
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
  *  "data": {
    *  "groups": [
      *  { 
        *  "subjectName": "Phones", 
 
        *  "subjectId": 50, 
 
        *  "brandName": "Apple", 
 
        *  "tagName": "phones", 
 
        *  "tagId": 65, 
 
        *  "metrics": { 
          *  "avgPosition": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "openCard": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "addToCart": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "openToCart": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "orders": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "cartToOrder": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  }, 
 
          *  "visibility": { 
            *  "current": 5, 
 
            *  "dynamics": 50 
  } 
  }, 
 
        *  "items": [
          *  { 
            *  "nmId": 268913787, 
 
            *  "name": "iPhone 13 256 ГБ Серебристый", 
 
            *  "vendorCode": "wb3ha2668w", 
 
            *  "subjectName": "Смартфоны", 
 
            *  "brandName": "Apple", 
 
            *  "mainPhoto": "", 
 
            *  "isAdvertised": false, 
 
            *  "isSubstitutedSKU": true, 
 
            *  "isCardRated": true, 
 
            *  "rating": 6, 
 
            *  "feedbackRating": 1, 
 
            *  "price": { 
              *  "minPrice": 150, 
 
              *  "maxPrice": 300 
  }, 
 
            *  "avgPosition": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "openCard": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "addToCart": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "openToCart": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "orders": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "cartToOrder": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  }, 
 
            *  "visibility": { 
              *  "current": 5, 
 
              *  "dynamics": 50 
  } 
  } 
 ] 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1table~1details/post)Pagination by Products Within a Group /api/v2/search-report/table/details
posthttps://seller-analytics-api.wildberries.ru/api/v2/search-report/table/details
https://seller-analytics-api.wildberries.ru/api/v2/search-report/table/details
Method description
Pagination by products within a group. It is possible regardless of the presence of filters.
Filters for pagination by products within a group or without filters:
  * tuple `subjectId`, `brandName`, `tagId` — filter for the group
  * `nmIds` — filter by nomenclature


Additional parameters for selecting the list of products in the table:
  * `positionCluster` — average position in search


The parameters `includeSubstitutedSKUs` and `includeSearchTexts` cannot both be set to `false`
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
currentPeriodrequired |  object (Period)  Current period  
---|---  
pastPeriod |  object (pastPeriod)  Previous period for comparison. Number of days — less than or equal to `currentPeriod`  
subjectId |  integer <int32> Subject ID  
brandName |  string Product name  
tagId |  integer <int64> Label ID  
nmIds |  Array of integers <uint64> <= 50 items [ items <uint64 > ] WB article numbers list  
orderByrequired |  object (OrderBy)  Sorting parameters  
positionClusterrequired |  string Enum: "all" "firstHundred" "secondHundred" "below" Which average search position of products to display in the report:
  * `all` — all
  * `firstHundred` — from 1 to 100
  * `secondHundred` — from 101 to 200
  * `below` — from 201 and below

  
includeSubstitutedSKUs |  boolean Default: true Show data for direct queries with [promo items](https://seller.wildberries.ru/help-center/article/A-524)  
includeSearchTexts |  boolean Default: true Show data for search queries without promo items  
limitrequired |  integer <uint32> <= 1000 Number of products in the response  
offsetrequired |  integer <uint32> From which element to start outputting data  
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
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "pastPeriod": { 
    *  "start": "2024-02-08", 
 
    *  "end": "2024-02-08" 
  }, 
 
  *  "subjectId": 123, 
 
  *  "brandName": "Apple", 
 
  *  "tagId": 45, 
 
  *  "nmIds": [ 
    *  162579635,
 
    * 166699779
  ], 
 
  *  "orderBy": { 
    *  "field": "avgPosition", 
 
    *  "mode": "asc" 
  }, 
 
  *  "positionCluster": "all", 
 
  *  "includeSubstitutedSKUs": true, 
 
  *  "includeSearchTexts": false, 
 
  *  "limit": 150, 
 
  *  "offset": 100 
 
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
  *  "data": {
    *  "products": [
      *  { 
        *  "nmId": 268913787, 
 
        *  "name": "iPhone 13 256 ГБ Серебристый", 
 
        *  "vendorCode": "wb3ha2668w", 
 
        *  "subjectName": "Смартфоны", 
 
        *  "brandName": "Apple", 
 
        *  "mainPhoto": "", 
 
        *  "isAdvertised": false, 
 
        *  "isSubstitutedSKU": true, 
 
        *  "isCardRated": true, 
 
        *  "rating": 6, 
 
        *  "feedbackRating": 1, 
 
        *  "price": { 
          *  "minPrice": 150, 
 
          *  "maxPrice": 300 
  }, 
 
        *  "avgPosition": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "openCard": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "addToCart": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "openToCart": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "orders": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "cartToOrder": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "visibility": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  } 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1product~1search-texts/post)Search Texts by Product /api/v2/search-report/product/search-texts
posthttps://seller-analytics-api.wildberries.ru/api/v2/search-report/product/search-texts
https://seller-analytics-api.wildberries.ru/api/v2/search-report/product/search-texts
Method description
Forms the top search texts by product.
Search text selection parameters:
  * `limit` — number of queries, maximum 30 (for the [Advanced](https://seller.wildberries.ru/monetization/tariffs) tariff, the maximum is 100)
  * `topOrderBy` — method for selecting the top queries


The parameters `includeSubstitutedSKUs` and `includeSearchTexts` cannot both be set to `false`
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
currentPeriodrequired |  object (Period)  Current period  
---|---  
pastPeriod |  object (pastPeriod)  Previous period for comparison. Number of days — less than or equal to `currentPeriod`  
nmIdsrequired |  Array of integers <uint64> <= 50 items [ items <uint64 > ] WB article numbers list  
topOrderByrequired |  string Enum: "openCard" "addToCart" "openToCart" "orders" "cartToOrder" Filtering by the search queries that brought the most:
  * `openCard` — transitions to the product card
  * `addToCart` — adding items to the cart
  * `openToCart` — conversion to cart
  * `orders` — ordered products
  * `cartToOrder` — conversion to order

  
includeSubstitutedSKUs |  boolean Default: true Show data for direct queries with [promo items](https://seller.wildberries.ru/help-center/article/A-524)  
includeSearchTexts |  boolean Default: true Show data for search queries without promo items  
orderByrequired |  object (OrderByGrTe)  Sorting parameters  
limitrequired |  integer <uint64> (TextLimit)  [ 1 .. 30 ] Number of search texts for the product. For the [Advanced](https://seller.wildberries.ru/monetization/tariffs) tariff, the maximum is 100  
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
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "pastPeriod": { 
    *  "start": "2024-02-08", 
 
    *  "end": "2024-02-08" 
  }, 
 
  *  "nmIds": [ 
    *  162579635,
 
    * 166699779
  ], 
 
  *  "topOrderBy": "openToCart", 
 
  *  "includeSubstitutedSKUs": true, 
 
  *  "includeSearchTexts": false, 
 
  *  "orderBy": { 
    *  "field": "avgPosition", 
 
    *  "mode": "asc" 
  }, 
 
  *  "limit": 20 
 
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
  *  "data": {
    *  "items": [
      *  { 
        *  "text": "костюм", 
 
        *  "nmId": 211131895, 
 
        *  "subjectName": "Phones", 
 
        *  "brandName": "Apple", 
 
        *  "vendorCode": "wb3ha2668w", 
 
        *  "name": "iPhone 13 256 ГБ Серебристый", 
 
        *  "isCardRated": true, 
 
        *  "rating": 6, 
 
        *  "feedbackRating": 1, 
 
        *  "price": { 
          *  "minPrice": 150, 
 
          *  "maxPrice": 300 
  }, 
 
        *  "frequency": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "weekFrequency": 140, 
 
        *  "medianPosition": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "avgPosition": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  }, 
 
        *  "openCard": { 
          *  "current": 5, 
 
          *  "dynamics": 50, 
 
          *  "percentile": 50 
  }, 
 
        *  "addToCart": { 
          *  "current": 5, 
 
          *  "dynamics": 50, 
 
          *  "percentile": 50 
  }, 
 
        *  "openToCart": { 
          *  "current": 5, 
 
          *  "dynamics": 50, 
 
          *  "percentile": 50 
  }, 
 
        *  "orders": { 
          *  "current": 5, 
 
          *  "dynamics": 50, 
 
          *  "percentile": 50 
  }, 
 
        *  "cartToOrder": { 
          *  "current": 5, 
 
          *  "dynamics": 50, 
 
          *  "percentile": 50 
  }, 
 
        *  "visibility": { 
          *  "current": 5, 
 
          *  "dynamics": 50 
  } 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1product~1orders/post)Orders and Positions by Product Search Texts /api/v2/search-report/product/orders
posthttps://seller-analytics-api.wildberries.ru/api/v2/search-report/product/orders
https://seller-analytics-api.wildberries.ru/api/v2/search-report/product/orders
Method description
Forms data for a table on the number of orders and positions by queries. The data is specified within a period for a specific product
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
periodrequired |  object (PeriodOrdersRequest)  Current period. Maximum of 7 days  
---|---  
nmIdrequired |  integer <uint64> WB article  
searchTextsrequired |  Array of strings [ 1 .. 30 ] items Search texts. For the [Advanced](https://seller.wildberries.ru/monetization/tariffs) tariff, the maximum is 100  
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
 
  *  "period": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "nmId": 211131895, 
 
  *  "searchTexts": [ 
    *  "костюм",
 
    * "пиджак"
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
  *  "data": { 
    *  "total": [
      *  { 
        *  "dt": "2024-02-10", 
 
        *  "avgPosition": 10, 
 
        *  "orders": 20 
  } 
 ], 
 
    *  "items": [
      *  { 
        *  "text": "string", 
 
        *  "frequency": 0, 
 
        *  "dateItems": [
          *  { 
            *  "dt": "2024-02-10", 
 
            *  "avgPosition": 10, 
 
            *  "orders": 20 
  } 
 ] 
  } 
 ] 
  } 

 }`
#  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report)Stocks Report
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
These methods can be used to get a [report on inventory history](https://seller.wildberries.ru/content-analytics/history-remains).  
  
This is information from the detailed product table and the region and warehouse detail widget.  
  
The stocks in this version of the methods are for the current day.
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report/paths/~1api~1v2~1stocks-report~1products~1groups/post)Group data /api/v2/stocks-report/products/groups
posthttps://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/groups
https://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/groups
Method description
Forms a dataset for inventory by product group.   
  
The product group is described by a tuple of `subjectID, brandName, tagID`.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDs |  Array of integers <int64> [ items <int64 > ] List of WB article numbers for filtering  
---|---  
subjectIDs |  Array of integers <int32> [ items <int32 > ] List of subject IDs for filtering  
brandNames |  Array of strings List of brands for filtering  
tagIDs |  Array of integers <int64> [ items <int64 > ] List of label IDs for filtering  
currentPeriodrequired |  object (PeriodSt)  Period  
stockTyperequired |  string (StockType)  Enum: "" "wb" "mp" Type of products storage warehouse:
  * `""` — all
  * `wb` — WB warehouses
  * `mp` — seller's warehouses (FBS)

  
skipDeletedNmrequired |  boolean To skip deleted product cards  
availabilityFiltersrequired |  Array of strings (availabilityFilters)  Items Enum: "deficient" "actual" "balanced" "nonActual" "nonLiquid" "invalidData" Доступность товара:
  * `deficient` — Low stock
  * `actual` — Selling well
  * `balanced` — Selling steadily
  * `nonActual` — Selling poorly
  * `nonLiquid` — Struggling
  * `invalidData` — Not calculated

  
orderByrequired |  object (TableOrderBy)  Sorting parameters  
limit |  integer <uint32> <= 1000 Default: 100 Number of groups in the response  
offsetrequired |  integer <uint32> From which element to start outputting data  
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
 
  *  "nmIDs": [ 
    *  111222333,
 
    * 444555666
  ], 
 
  *  "subjectIDs": [ 
    *  123,
 
    * 456
  ], 
 
  *  "brandNames": [ 
    *  "Эрк",
 
    * "Дент"
  ], 
 
  *  "tagIDs": [ 
    *  3,
 
    *  4,
 
    * 5
  ], 
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "stockType": "mp", 
 
  *  "skipDeletedNm": true, 
 
  *  "availabilityFilters": [ 
    *  "deficient",
 
    * "balanced"
  ], 
 
  *  "orderBy": { 
    *  "field": "avgOrders", 
 
    *  "mode": "asc" 
  }, 
 
  *  "limit": 150, 
 
  *  "offset": 100 
 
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
  *  "data": {
    *  "groups": [
      *  { 
        *  "subjectID": 123456789, 
 
        *  "subjectName": "Кружка", 
 
        *  "brandName": "Крутая посуда", 
 
        *  "tagID": 12345, 
 
        *  "tagName": "Человек-Паук", 
 
        *  "metrics": { 
          *  "ordersCount": 100, 
 
          *  "ordersSum": 100000, 
 
          *  "avgOrders": 200, 
 
          *  "avgOrdersByMonth": [
            *  { 
              *  "start": "2025-01-01", 
 
              *  "end": "2025-01-31", 
 
              *  "value": 25.55 
  } 
 ], 
 
          *  "buyoutCount": 150, 
 
          *  "buyoutSum": 150000, 
 
          *  "buyoutPercent": 5, 
 
          *  "stockCount": 50, 
 
          *  "stockSum": 50000, 
 
          *  "saleRate": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "avgStockTurnover": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "toClientCount": 20, 
 
          *  "fromClientCount": 30, 
 
          *  "officeMissingTime": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "lostOrdersCount": 1550.52, 
 
          *  "lostOrdersSum": 155000.25, 
 
          *  "lostBuyoutsCount": 123.55, 
 
          *  "lostBuyoutsSum": 225555.15 
  }, 
 
        *  "items": [
          *  { 
            *  "nmID": 123456789, 
 
            *  "isDeleted": false, 
 
            *  "subjectName": "Принтеры", 
 
            *  "name": "Печатник 3000", 
 
            *  "vendorCode": "pechatnik3000", 
 
            *  "brandName": "Компик", 
 
            *  "mainPhoto": "", 
 
            *  "hasSizes": true, 
 
            *  "metrics": { 
              *  "ordersCount": 100, 
 
              *  "ordersSum": 100000, 
 
              *  "avgOrders": 200, 
 
              *  "avgOrdersByMonth": [
                *  { 
                  *  "start": "2025-01-01", 
 
                  *  "end": "2025-01-31", 
 
                  *  "value": 25.55 
  } 
 ], 
 
              *  "buyoutCount": 150, 
 
              *  "buyoutSum": 150000, 
 
              *  "buyoutPercent": 5, 
 
              *  "stockCount": 50, 
 
              *  "stockSum": 50000, 
 
              *  "saleRate": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "avgStockTurnover": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "toClientCount": 20, 
 
              *  "fromClientCount": 30, 
 
              *  "officeMissingTime": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "lostOrdersCount": 1550.52, 
 
              *  "lostOrdersSum": 155000.25, 
 
              *  "lostBuyoutsCount": 123.55, 
 
              *  "lostBuyoutsSum": 225555.15, 
 
              *  "currentPrice": { 
                *  "minPrice": 50, 
 
                *  "maxPrice": 100 
  }, 
 
              *  "availability": "deficient" 
  } 
  } 
 ] 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report/paths/~1api~1v2~1stocks-report~1products~1products/post)Product data /api/v2/stocks-report/products/products
posthttps://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/products
https://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/products
Method description
Forms a dataset for inventory by products.   
  
You can get data for individual products as well as for the entire report if there are no filters in the query: `nmIDs`, `subjectID`, `brandName`, `tagID`.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDs |  Array of integers <int64> [ items <int64 > ] List of WB article numbers for filtering  
---|---  
subjectID |  integer <int32> Subject ID  
brandName |  string Brand  
tagID |  integer <int64> Tag ID  
currentPeriodrequired |  object (PeriodSt)  Period  
stockTyperequired |  string (StockType)  Enum: "" "wb" "mp" Type of products storage warehouse:
  * `""` — all
  * `wb` — WB warehouses
  * `mp` — seller's warehouses (FBS)

  
skipDeletedNmrequired |  boolean To skip deleted product cards  
orderByrequired |  object (TableOrderBy)  Sorting parameters  
availabilityFiltersrequired |  Array of strings (availabilityFilters)  Items Enum: "deficient" "actual" "balanced" "nonActual" "nonLiquid" "invalidData" Доступность товара:
  * `deficient` — Low stock
  * `actual` — Selling well
  * `balanced` — Selling steadily
  * `nonActual` — Selling poorly
  * `nonLiquid` — Struggling
  * `invalidData` — Not calculated

  
limit |  integer <uint32> <= 1000 Default: 100 Number of groups in the response  
offsetrequired |  integer <uint32> From which element to start outputting data  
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
 
  *  "nmIDs": [ 
    *  111222333,
 
    * 444555666
  ], 
 
  *  "subjectID": 123456, 
 
  *  "brandName": "Спортик", 
 
  *  "tagID": 25345, 
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "stockType": "mp", 
 
  *  "skipDeletedNm": true, 
 
  *  "orderBy": { 
    *  "field": "avgOrders", 
 
    *  "mode": "asc" 
  }, 
 
  *  "availabilityFilters": [ 
    *  "deficient",
 
    * "balanced"
  ], 
 
  *  "limit": 150, 
 
  *  "offset": 100 
 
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
  *  "data": {
    *  "items": [
      *  { 
        *  "nmID": 123456789, 
 
        *  "isDeleted": false, 
 
        *  "subjectName": "Принтеры", 
 
        *  "name": "Печатник 3000", 
 
        *  "vendorCode": "pechatnik3000", 
 
        *  "brandName": "Компик", 
 
        *  "mainPhoto": "", 
 
        *  "hasSizes": true, 
 
        *  "metrics": { 
          *  "ordersCount": 100, 
 
          *  "ordersSum": 100000, 
 
          *  "avgOrders": 200, 
 
          *  "avgOrdersByMonth": [
            *  { 
              *  "start": "2025-01-01", 
 
              *  "end": "2025-01-31", 
 
              *  "value": 25.55 
  } 
 ], 
 
          *  "buyoutCount": 150, 
 
          *  "buyoutSum": 150000, 
 
          *  "buyoutPercent": 5, 
 
          *  "stockCount": 50, 
 
          *  "stockSum": 50000, 
 
          *  "saleRate": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "avgStockTurnover": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "toClientCount": 20, 
 
          *  "fromClientCount": 30, 
 
          *  "officeMissingTime": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "lostOrdersCount": 1550.52, 
 
          *  "lostOrdersSum": 155000.25, 
 
          *  "lostBuyoutsCount": 123.55, 
 
          *  "lostBuyoutsSum": 225555.15, 
 
          *  "currentPrice": { 
            *  "minPrice": 50, 
 
            *  "maxPrice": 100 
  }, 
 
          *  "availability": "deficient" 
  } 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report/paths/~1api~1v2~1stocks-report~1products~1sizes/post)Size data /api/v2/stocks-report/products/sizes
posthttps://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/sizes
https://seller-analytics-api.wildberries.ru/api/v2/stocks-report/products/sizes
Method description
Forms a dataset for inventory by the size of the product.   
  
Possible cases:
  1. The product has dimensions and `"includeOffice":true`, then the response body will contain data on the inventory for each of the sizes with nested details by warehouse.
  2. The product has dimensions and `"includeOffice":false`, then the response body will contain data on the inventory for each of the sizes without nested details by warehouse.
  3. The product has no size and `"include Office":true`, then the response body will contain details by warehouse without data on the inventory for each of the sizes.
  4. The product has no size and `"include Office":false`, then the response body will be empty.  
  
`The product has no size` means the size of the product is the same and has `"techSize":"0"`. In responses of the method for obtaining data on [products](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report/paths/~1api~1v2~1stocks-report~1products~1products/post), such products have `hasSizes':false`.   
  
The data on the seller's warehouses (FBS) are in an aggregated form — for all of them together without detailing specific warehouses — and responses contain `"regionName":"Маркетплейс"` and `"officeName":""` in such cases.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDrequired |  integer <int64> WB article  
---|---  
currentPeriodrequired |  object (PeriodSt)  Period  
stockTyperequired |  string (StockType)  Enum: "" "wb" "mp" Type of products storage warehouse:
  * `""` — all
  * `wb` — WB warehouses
  * `mp` — seller's warehouses (FBS)

  
orderByrequired |  object (TableOrderBy)  Sorting parameters  
includeOfficerequired |  boolean Include warehouse details  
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
 
  *  "nmID": 123456789, 
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "stockType": "mp", 
 
  *  "orderBy": { 
    *  "field": "avgOrders", 
 
    *  "mode": "asc" 
  }, 
 
  *  "includeOffice": true 
 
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
  *  "data": { 
    *  "offices": [
      *  { 
        *  "regionName": "Центральный", 
 
        *  "officeID": 123456, 
 
        *  "officeName": "Коледино", 
 
        *  "metrics": { 
          *  "ordersCount": 100, 
 
          *  "ordersSum": 100000, 
 
          *  "avgOrders": 200, 
 
          *  "avgOrdersByMonth": [
            *  { 
              *  "start": "2025-01-01", 
 
              *  "end": "2025-01-31", 
 
              *  "value": 25.55 
  } 
 ], 
 
          *  "buyoutCount": 150, 
 
          *  "buyoutSum": 150000, 
 
          *  "buyoutPercent": 5, 
 
          *  "stockCount": 50, 
 
          *  "stockSum": 50000, 
 
          *  "saleRate": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "avgStockTurnover": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "toClientCount": 20, 
 
          *  "fromClientCount": 30, 
 
          *  "officeMissingTime": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "lostOrdersCount": 1550.52, 
 
          *  "lostOrdersSum": 155000.25, 
 
          *  "lostBuyoutsCount": 123.55, 
 
          *  "lostBuyoutsSum": 225555.15 
  } 
  } 
 ], 
 
    *  "sizes": [
      *  { 
        *  "name": "50", 
 
        *  "chrtID": 123321, 
 
        *  "offices": [
          *  { 
            *  "regionName": "Центральный", 
 
            *  "officeID": 123456, 
 
            *  "officeName": "Коледино", 
 
            *  "metrics": { 
              *  "ordersCount": 100, 
 
              *  "ordersSum": 100000, 
 
              *  "avgOrders": 200, 
 
              *  "avgOrdersByMonth": [
                *  { 
                  *  "start": "2025-01-01", 
 
                  *  "end": "2025-01-31", 
 
                  *  "value": 25.55 
  } 
 ], 
 
              *  "buyoutCount": 150, 
 
              *  "buyoutSum": 150000, 
 
              *  "buyoutPercent": 5, 
 
              *  "stockCount": 50, 
 
              *  "stockSum": 50000, 
 
              *  "saleRate": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "avgStockTurnover": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "toClientCount": 20, 
 
              *  "fromClientCount": 30, 
 
              *  "officeMissingTime": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "lostOrdersCount": 1550.52, 
 
              *  "lostOrdersSum": 155000.25, 
 
              *  "lostBuyoutsCount": 123.55, 
 
              *  "lostBuyoutsSum": 225555.15 
  } 
  } 
 ], 
 
        *  "metrics": { 
          *  "ordersCount": 100, 
 
          *  "ordersSum": 100000, 
 
          *  "avgOrders": 200, 
 
          *  "avgOrdersByMonth": [
            *  { 
              *  "start": "2025-01-01", 
 
              *  "end": "2025-01-31", 
 
              *  "value": 25.55 
  } 
 ], 
 
          *  "buyoutCount": 150, 
 
          *  "buyoutSum": 150000, 
 
          *  "buyoutPercent": 5, 
 
          *  "stockCount": 50, 
 
          *  "stockSum": 50000, 
 
          *  "saleRate": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "avgStockTurnover": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "toClientCount": 20, 
 
          *  "fromClientCount": 30, 
 
          *  "officeMissingTime": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "lostOrdersCount": 1550.52, 
 
          *  "lostOrdersSum": 155000.25, 
 
          *  "lostBuyoutsCount": 123.55, 
 
          *  "lostBuyoutsSum": 225555.15, 
 
          *  "currentPrice": { 
            *  "minPrice": 50, 
 
            *  "maxPrice": 100 
  } 
  } 
  } 
 ] 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report/paths/~1api~1v2~1stocks-report~1offices/post)Warehouse data /api/v2/stocks-report/offices
posthttps://seller-analytics-api.wildberries.ru/api/v2/stocks-report/offices
https://seller-analytics-api.wildberries.ru/api/v2/stocks-report/offices
Method description
Forms a dataset for inventory by warehouses.   
  
The data on the seller's warehouses (FBS) are in an aggregated form — for all of them together without detailing specific warehouses — and responses contain `"regionName":"Маркетплейс"` and `"offices":[]`.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDs |  Array of integers <int64> [ items <int64 > ] List of WB article numbers for filtering  
---|---  
subjectIDs |  Array of integers <int32> [ items <int32 > ] List of subject IDs for filtering  
brandNames |  Array of strings List of brands for filtering  
tagIDs |  Array of integers <int64> [ items <int64 > ] List of label IDs for filtering  
currentPeriodrequired |  object (PeriodSt)  Period  
stockTyperequired |  string (StockType)  Enum: "" "wb" "mp" Type of products storage warehouse:
  * `""` — all
  * `wb` — WB warehouses
  * `mp` — seller's warehouses (FBS)

  
skipDeletedNmrequired |  boolean To skip deleted product cards  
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
 
  *  "nmIDs": [ 
    *  111222333,
 
    * 444555666
  ], 
 
  *  "subjectIDs": [ 
    *  123,
 
    * 456
  ], 
 
  *  "brandNames": [ 
    *  "Эшк",
 
    *  "ЗлатА",
 
    *  "ОТК",
 
    * "арк"
  ], 
 
  *  "tagIDs": [ 
    *  123,
 
    *  456,
 
    * 789
  ], 
 
  *  "currentPeriod": { 
    *  "start": "2024-02-10", 
 
    *  "end": "2024-02-10" 
  }, 
 
  *  "stockType": "mp", 
 
  *  "skipDeletedNm": false 
 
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
  *  "data": {
    *  "regions": [
      *  { 
        *  "regionName": "Центральный", 
 
        *  "metrics": { 
          *  "stockCount": 20, 
 
          *  "stockSum": 20000, 
 
          *  "saleRate": { 
            *  "days": 5, 
 
            *  "hours": 15 
  }, 
 
          *  "toClientCount": 30, 
 
          *  "fromClientCount": 40 
  }, 
 
        *  "offices": [
          *  { 
            *  "officeID": 123456, 
 
            *  "officeName": "Коледино", 
 
            *  "metrics": { 
              *  "stockCount": 20, 
 
              *  "stockSum": 20000, 
 
              *  "saleRate": { 
                *  "days": 5, 
 
                *  "hours": 15 
  }, 
 
              *  "toClientCount": 30, 
 
              *  "fromClientCount": 40 
  } 
  } 
 ] 
  } 
 ] 
 } 

 }`
#  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV)Seller Analytics CSV
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Analytics** category 
You can use these methods — except for stocks report — only with [Jam](https://seller.wildberries.ru/monetization/jam) subscription.
To get a report:
  1. Generate it using the method [Create the report](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/post).
  2. Wait until the report is ready. You can check the status with the method [Get the reports list](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/get). The report is stored for 48 hours after it is ready, and it cannot be retrieved after.  
If you receive a status of FAILED, [regenerate the report](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1retry/post).
  3. [Download the report](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1file~1%7BdownloadId%7D/get).


You can obtain a report for a maximum of one year.
The maximum number of reports that can be generated per day is 20
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/post)Create the report /api/v2/nm-report/downloads
posthttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads
Method description
The method creates a task for generating a report with advanced seller analytics.   
  
You can create a CSV-version of [sales funnel](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel) or [search parameters](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries) report with grouping:
  * by WB articles
  * by categories, brands, and labels


In each of reports on sales funnel, you can group data by days, weeks, or months.   
  
Also you can create a CSV-version of [search texts](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries/paths/~1api~1v2~1search-report~1product~1search-texts/post) or [stocks](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report) report.   
  
The parameters `includeSubstitutedSKUs` and `includeSearchTexts` cannot both be set to `false`   
  
If it was not possible to [obtain report](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1file~1%7BdownloadId%7D/get), you can create a [repeat generation task](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1retry/post). You can also [get a list and check the statuses](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/get) of reports.
[Stocks report](https://seller.wildberries.ru/content-analytics/history-remains) — the `StocksReportReq` model — can be created without [Jam](https://seller.wildberries.ru/monetization/jam) subscription 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
idrequired |  string <uuid> Report ID in UUID format. Generated by the seller independently  
---|---  
reportTyperequired |  string Report type — `DETAIL_HISTORY_REPORT` DETAIL_HISTORY_REPORT GROUPED_HISTORY_REPORT SEARCH_QUERIES_PREMIUM_REPORT_GROUP SEARCH_QUERIES_PREMIUM_REPORT_PRODUCT SEARCH_QUERIES_PREMIUM_REPORT_TEXT STOCK_HISTORY_REPORT_CSVDETAIL_HISTORY_REPORT  
userReportName |  string Report name. If not specified, it will be generated automatically  
paramsrequired |  object Report parameters  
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
Example
SalesFunnelProductReq SalesFunnelGroupReq SearchReportGroupReq SearchReportProductReq SearchReportTextReq StocksReportReqSalesFunnelProductReq
Sales funnel report. By WB articles
Copy
ExpandCollapse
`{
 
  *  "id": "06eae887-9d9f-491f-b16a-bb1766fcb8d2", 
 
  *  "reportType": "DETAIL_HISTORY_REPORT", 
 
  *  "userReportName": "Card report", 
 
  *  "params": { 
    *  "nmIDs": [
      * 1234567
 ], 
 
    *  "subjectIds": [
      * 1234567
 ], 
 
    *  "brandNames": [
      * "Name"
 ], 
 
    *  "tagIds": [
      * 1234567
 ], 
 
    *  "startDate": "2024-06-21", 
 
    *  "endDate": "2024-06-23", 
 
    *  "timezone": "Europe/Moscow", 
 
    *  "aggregationLevel": "day", 
 
    *  "skipDeletedNm": false 
  } 
 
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
`{
  *  "data": "Created" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/get)Get the reports list /api/v2/nm-report/downloads
gethttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads
Method description
The method provides a list of reports with advanced seller analytics. The response contains [report IDs](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/post) and generation statuses.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
filter[downloadIds] |  Array of strings <uuid> [ items <uuid > ] Report ID  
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
  *  "data": [
    *  { 
      *  "id": "06eae887-9d9f-491f-b16a-bb1766fcb8d2", 
 
      *  "createdAt": "2024-06-26 20:05:32", 
 
      *  "status": "SUCCESS", 
 
      *  "name": "Card report", 
 
      *  "size": 123, 
 
      *  "startDate": "2024-06-21", 
 
      *  "endDate": "2023-04-23" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1retry/post)Regenerate the report /api/v2/nm-report/downloads/retry
posthttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads/retry
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads/retry
Method description
The method creates a [repeated generation task](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/post) of report with advanced seller analytics. This is necessary if you [received the status](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/get) `FAILED` when generating the report.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
downloadId |  string <uuid> Report ID  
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
`{
  *  "downloadId": "06eea887-9d9f-491f-b16a-bb1766fcb8d2" 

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
`{
  *  "data": "Retry" 

 }`
##  [](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads~1file~1{downloadId}/get)Get the report /api/v2/nm-report/downloads/file/{downloadId}
gethttps://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads/file/{downloadId}
https://seller-analytics-api.wildberries.ru/api/v2/nm-report/downloads/file/{downloadId}
Method description
The method provides a report with advanced seller analytics by [generation task](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV/paths/~1api~1v2~1nm-report~1downloads/post) ID.   
  
You can get a report that was generated within the last 48 hours.  
The report will be downloaded inside a ZIP archive in CSV format.  

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 3 requests | 20 seconds | 3 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
downloadIdrequired |  string <uuid> Report ID  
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
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/zip
Example
SalesFunnelProductRes SalesFunnelGroupRes SearchReportGroupRes SearchReportProductRes SearchReportTextRes StocksReportResSalesFunnelProductRes
Copy
```
nmID, dt, openCardCount, addToCartCount, ordersCount, ordersSumRub, buyoutsCount, buyoutsSumRub, cancelCount, cancelSumRub, addToCartConversion, cartToOrderConversion, buyoutPercent
70027655,2024-11-21,1,0,0,0,0,0,0,0,0,0,0
...
...
150317666,2024-11-21,2,0,0,0,0,0,0,0,0,0,0

```

We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
