---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/work-with-products
crawled_at: 2025-10-01T11:30:47.265984
---

  * General
  * Product Management
    * Categories, Subjects, and Characteristics
    * Creating Product Cards
    * Product Cards
    * Media Files
    * Tags
    * Prices and Discounts
    * Seller Warehouses
    * Inventory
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
  * Documents and Accounting
  * Wildberries Digital


  * Product Management
  * Categories, Subjects, and Characteristics
    * getProducts parent categories/content/v2/object/parent/all
    * getSubjects list/content/v2/object/all
    * getSubject characteristics/content/v2/object/charcs/{subjectId}
    * getColor/content/v2/directory/colors
    * getGender/content/v2/directory/kinds
    * getCountry of origin/content/v2/directory/countries
    * getSeason/content/v2/directory/seasons
    * getVAT rate/content/v2/directory/vat
    * getHS-codes/content/v2/directory/tnved
  * Creating Product Cards
    * getLimits for the product cards/content/v2/cards/limits
    * postGeneration of barcodes/content/v2/barcodes
    * postCreate product cards/content/v2/cards/upload
    * postCreate product cards with merge/content/v2/cards/upload/add
  * Product Cards
    * postProduct cards list/content/v2/get/cards/list
    * postList of failed product cards with errors/content/v2/cards/error/list
    * getList of failed product cards with errors/content/v2/cards/error/list
    * postUpdate product cards/content/v2/cards/update
    * postMerging or separating of product cards/content/v2/cards/moveNm
    * postTransfer product card to trash/content/v2/cards/delete/trash
    * postRecover product card from trash/content/v2/cards/recover
    * postProduct cards in trash list/content/v2/get/cards/trash
  * Media Files
    * postUpload media file/content/v3/media/file
    * postUpload media files via links/content/v3/media/save
  * Tags
    * getTags list/content/v2/tags
    * postCreate a tag/content/v2/tag
    * patchUpdate the tag/content/v2/tag/{id}
    * delDelete the tag/content/v2/tag/{id}
    * postTag management in the product card/content/v2/tag/nomenclature/link
  * Prices and Discounts
    * postSet prices and discounts/api/v2/upload/task
    * postSets size prices/api/v2/upload/task/size
    * postSet WB Club discounts/api/v2/upload/task/club-discount
    * getProcessed upload state/api/v2/history/tasks
    * getProcessed upload details/api/v2/history/goods/task
    * getUnprocessed upload state/api/v2/buffer/tasks
    * getUnprocessed upload details/api/v2/buffer/goods/task
    * getGet products with prices/api/v2/list/goods/filter
    * postGet products with prices by articles/api/v2/list/goods/filter
    * getGet product sizes with prices/api/v2/list/goods/size/nm
    * getGet products in quarantine/api/v2/quarantine/goods
  * Seller Warehouses
    * getGet offices/api/v3/offices
    * getGet warehouses/api/v3/warehouses
    * postCreate warehouse/api/v3/warehouses
    * putUpdate warehouse/api/v3/warehouses/{warehouseId}
    * delDelete warehouse/api/v3/warehouses/{warehouseId}
    * getContacts list/api/v3/dbw/warehouses/{warehouseId}/contacts
    * putUpdate contacts list/api/v3/dbw/warehouses/{warehouseId}/contacts
  * Inventory
    * putUpdate inventory/api/v3/stocks/{warehouseId}
    * delDelete inventory/api/v3/stocks/{warehouseId}
    * postGet inventory/api/v3/stocks/{warehouseId}


# Product Management (products)
Manage content, prices and inventory
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Management)Product Management
Manage content, prices and inventory
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics)Categories, Subjects, and Characteristics
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Content** category 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1parent~1all/get)Products parent categories /content/v2/object/parent/all
gethttps://content-api.wildberries.ru/content/v2/object/parent/all
https://content-api.wildberries.ru/content/v2/object/parent/all
Method description
Returns the list of all products parent categories
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `name` field:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
      *  "name": "Электроника", 
 
      *  "id": 479, 
 
      *  "isVisible": true 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1all/get)Subjects list /content/v2/object/all
gethttps://content-api.wildberries.ru/content/v2/object/all
https://content-api.wildberries.ru/content/v2/object/all
Method description
Returns the list of all available subjects, subjects parent categories and their IDs
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `name` field:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
---|---  
name |  string Example: name=Socks Search by item name (Socks), the search works by substring and can be conducted in any of the supported languages  
limit |  integer Default: 30 Example: limit=1000 Number of search results, maximum 1,000  
offset |  integer Default: 0 Example: offset=5000 How many results to skip. For example, with value `10`, the response will start with the 11 element  
parentID |  integer Example: parentID=1000 Subject parent category ID  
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
    *  { 
      *  "subjectID": 2560, 
 
      *  "parentID": 479, 
 
      *  "subjectName": "3D очки", 
 
      *  "parentName": "Электроника" 
  },
 
    *  { 
      *  "subjectID": 1152, 
 
      *  "parentID": 858, 
 
      *  "subjectName": "3D-принтеры", 
 
      *  "parentName": "Оргтехника" 
  } 
  ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1charcs~1{subjectId}/get)Subject characteristics /content/v2/object/charcs/{subjectId}
gethttps://content-api.wildberries.ru/content/v2/object/charcs/{subjectId}
https://content-api.wildberries.ru/content/v2/object/charcs/{subjectId}
Method description
Returns list of the subject characteristics by its ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### path Parameters
subjectIdrequired |  integer Example: 105 Subject ID  
---|---  
##### query Parameters
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
      *  "charcID": 54337, 
 
      *  "subjectName": "Кроссовки", 
 
      *  "subjectID": 105, 
 
      *  "name": "Размер", 
 
      *  "required": false, 
 
      *  "unitName": "см", 
 
      *  "maxCount": 0, 
 
      *  "popular": false, 
 
      *  "charcType": 4 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1colors/get)Color /content/v2/directory/colors
gethttps://content-api.wildberries.ru/content/v2/directory/colors
https://content-api.wildberries.ru/content/v2/directory/colors
Method description
Provides values of color characteristic.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
      *  "name": "персиковый мелок", 
 
      *  "parentName": "оранжевый" 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1kinds/get)Gender /content/v2/directory/kinds
gethttps://content-api.wildberries.ru/content/v2/directory/kinds
https://content-api.wildberries.ru/content/v2/directory/kinds
Method description
Provides values of gender characteristic.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
    * "Мужской"
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1countries/get)Country of origin /content/v2/directory/countries
gethttps://content-api.wildberries.ru/content/v2/directory/countries
https://content-api.wildberries.ru/content/v2/directory/countries
Method description
Provides value of characteristic country of origin.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
      *  "name": "Китай", 
 
      *  "fullName": "Китайская Народная Республика" 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1seasons/get)Season /content/v2/directory/seasons
gethttps://content-api.wildberries.ru/content/v2/directory/seasons
https://content-api.wildberries.ru/content/v2/directory/seasons
Method description
Provide values of season characteristic
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
    * "демисезон"
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1vat/get)VAT rate /content/v2/directory/vat
gethttps://content-api.wildberries.ru/content/v2/directory/vat
https://content-api.wildberries.ru/content/v2/directory/vat
Method description
Returns a list of values for the **VAT rate** characteristic
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=ru Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
    *  "0",
 
    *  "10",
 
    *  "20",
 
    *  "Без НДС",
 
    * "13"
  ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1directory~1tnved/get)HS-codes /content/v2/directory/tnved
gethttps://content-api.wildberries.ru/content/v2/directory/tnved
https://content-api.wildberries.ru/content/v2/directory/tnved
Method description
The method provides list of HS-codes by category name and filter by HS-code.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
subjectIDrequired |  integer Example: subjectID=105 Subject ID  
---|---  
search |  integer Example: search=6106903000 Search by HS-code. Works only with the subjectID parameter  
locale |  string Example: locale=en Language for response of the `subjectName` and `name` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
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
      *  "tnved": "6106903000", 
 
      *  "isKiz": true 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards)Creating Product Cards
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Content** category 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1limits/get)Limits for the product cards /content/v2/cards/limits
gethttps://content-api.wildberries.ru/content/v2/cards/limits
https://content-api.wildberries.ru/content/v2/cards/limits
Method description
The method allows to get separately free and paid vendor limits for creating product cards.  
To calculate the number of cards that can be created, use the formula: (freeLimits + paidLimits) - Number of cards created.  
All cards that can be obtained using the [product cards list](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1list/post) and [list of product cards that are in the trash](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1trash/post) methods are considered created.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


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
 
  *  "data": { 
    *  "freeLimits": 1500, 
 
    *  "paidLimits": 10 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1barcodes/post)Generation of barcodes /content/v2/barcodes
posthttps://content-api.wildberries.ru/content/v2/barcodes
https://content-api.wildberries.ru/content/v2/barcodes
Method description
Generates array of unique barcodes to create size of the product card
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
count |  integer Number of barcodes to be generated, maximum 5,000  
---|---  
### Responses
**200 **
Success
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
  *  "count": 100 

 }`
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
 
  *  "data": [
    * "5032781145187"
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)Create product cards /content/v2/cards/upload
posthttps://content-api.wildberries.ru/content/v2/cards/upload
https://content-api.wildberries.ru/content/v2/cards/upload
Method description
Creates products cards. You can specify product description and characteristics.  

How to create a card:
  1. Get [parent categories list](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1parent~1all/get)
  2. Get [the category and get all subjects](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1all/get)
  3. Choose [the subject and get all available characteristics](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics/paths/~1content~1v2~1object~1charcs~1%7BsubjectId%7D/get). For `Color`, `Gender`, `Country of origin`, `Season`, `VAT rate`, `HS-code` characteristics use values from [category](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics).
  4. Send the request. If the response is Success (`200`) but the card was not created, check errors using [list of failed product card with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post).


The dimensions of the products can only be specified in `centimeters`, and the weight of packed products must be specified in `kilograms`.  

With one request you can create maximum 100 merged product cards (`imtID`), 30 product cards (`nmID`) in each. Maximum request size is 10 Mb.  

Creating a card is asynchronous, after sending the request is put in a queue for processing.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 10 requests | 6 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
Array 
subjectIDrequired |  integer Subject ID  
---|---  
variantsrequired |  Array of objects Product variants, maximum 30 in one merged card  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**413 **
The request body size exceeds the given limit
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Example
creatingOneCard creatingMergedCards creatingGroupOfIndividualCardscreatingOneCard
Copy
ExpandCollapse
`[
  *  { 
    *  "subjectID": 105, 
 
    *  "variants": [
      *  { 
        *  "vendorCode": "АртикулПродавца", 
 
        *  "wholesale": { 
          *  "enabled": true, 
 
          *  "quantum": 211 
  }, 
 
        *  "title": "Наименование товара", 
 
        *  "description": "Описание товара", 
 
        *  "brand": "Бренд", 
 
        *  "dimensions": { 
          *  "length": 12, 
 
          *  "width": 7, 
 
          *  "height": 5, 
 
          *  "weightBrutto": 1.242 
  }, 
 
        *  "characteristics": [ 
          *  { 
            *  "id": 12, 
 
            *  "value": [
              * "Turkish flag"
 ] 
  },
 
          *  { 
            *  "id": 25471, 
 
            *  "value": 1200 
  },
 
          *  { 
            *  "id": 14177449, 
 
            *  "value": [
              * "red"
 ] 
  } 
  ], 
 
        *  "sizes": [
          *  { 
            *  "techSize": "S", 
 
            *  "wbSize": "42", 
 
            *  "price": 5000, 
 
            *  "skus": [
              * "88005553535"
 ] 
  } 
 ] 
  } 
 ] 
  } 

 ]`
### Response samples
  * 200
  * 400
  * 401
  * 413
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)Create product cards with merge /content/v2/cards/upload/add
posthttps://content-api.wildberries.ru/content/v2/cards/upload/add
https://content-api.wildberries.ru/content/v2/cards/upload/add
Method description
The method creates new product cards by merging them with existing ones.   
  
The dimensions of the products can only be specified in `centimeters`, and the weight of packed products must be specified in `kilograms`. Creating a card is asynchronous, after sending the request is put in a queue for processing. Maximum request size is 10 Mb.  
If this method response is Success (`200`) but product card was not updated, check errors using [list of failed nomenclature with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 10 requests | 6 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
imtID |  integer `imtID` of product card, to which the product card added  
---|---  
cardsToAdd |  Array of objects The structure of the added product card  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**413 **
The request body size exceeds the given limit
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "imtID": 987654321, 
 
  *  "cardsToAdd": [ 
    *  { 
      *  "vendorCode": "myVariant1", 
 
      *  "wholesale": { 
        *  "enabled": true, 
 
        *  "quantum": 243 
  }, 
 
      *  "title": "Наименование товара", 
 
      *  "description": "Описание товара", 
 
      *  "brand": "Бренд", 
 
      *  "dimensions": { 
        *  "length": 9, 
 
        *  "width": 6, 
 
        *  "height": 3, 
 
        *  "weightBrutto": 0.893 
  }, 
 
      *  "characteristics": [ 
        *  { 
          *  "id": 12, 
 
          *  "value": [
            * "Russian flag"
 ] 
  },
 
        *  { 
          *  "id": 25471, 
 
          *  "value": 1300 
  },
 
        *  { 
          *  "id": 14177449, 
 
          *  "value": [
            * "blue"
 ] 
  } 
  ], 
 
      *  "sizes": [
        *  {
          *  "skus": [
            * "12345678"
 ] 
 } 
 ] 
  },
 
    *  { 
      *  "vendorCode": "myVariant2", 
 
      *  "title": "Наименование товара", 
 
      *  "description": "Описание товаров", 
 
      *  "brand": "Бренд", 
 
      *  "dimensions": { 
        *  "length": 8, 
 
        *  "width": 8, 
 
        *  "height": 8, 
 
        *  "weightBrutto": 1.04 
  }, 
 
      *  "characteristics": [ 
        *  { 
          *  "id": 12, 
 
          *  "value": [
            * "Russian flag"
 ] 
  },
 
        *  { 
          *  "id": 25471, 
 
          *  "value": 1300 
  },
 
        *  { 
          *  "id": 14177449, 
 
          *  "value": [
            * "blue"
 ] 
  } 
  ], 
 
      *  "sizes": [
        *  {
          *  "skus": [
            * "222222222222"
 ] 
 } 
 ] 
  } 
  ] 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 413
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards)Product Cards
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Content** category 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1list/post)Product cards list /content/v2/get/cards/list
posthttps://content-api.wildberries.ru/content/v2/get/cards/list
https://content-api.wildberries.ru/content/v2/get/cards/list
Method description
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) of the **Promotion** category 
Returns the list of created product cards.  

To get **more than 100** product cards, use pagination:
  1. Make first request (all listed params are required): ```
   {
     "settings": {
       "cursor": {
         "limit": 100
       },
       "filter": {
         "withPhoto": -1
       }
     }
   }
```

  2. From last part of response list, copy 2 strings from `cursor` field response:
     * `"updatedAt": "***"`
     * `"nmID": ***`
  3. Paste the copied strings to the request `cursor`, repeat the request.
  4. Repeat 2 and 3, until `total` will be less than `limit` in response. This will mean you got all cards.


[different method](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1trash/post). 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=ru Language for response of the `name`, `value` and `object` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
---|---  
##### Request Body schema: application/json
required
settings |  object Settings  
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
  *  "settings": { 
    *  "sort": {
      *  "ascending": false 
 }, 
 
    *  "filter": { 
      *  "textSearch": "4603743187500888", 
 
      *  "allowedCategoriesOnly": true, 
 
      *  "tagIDs": [ 
        *  345,
 
        * 415
  ], 
 
      *  "objectIDs": [ 
        *  235,
 
        * 67
  ], 
 
      *  "brands": [ 
        *  "уллу",
 
        * "EkkE"
  ], 
 
      *  "imtID": 328632, 
 
      *  "withPhoto": -1 
  }, 
 
    *  "cursor": { 
      *  "updatedAt": "2023-12-06T11:17:00.96577Z", 
 
      *  "nmID": 370870300, 
 
      *  "limit": 11 
  } 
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
ExpandCollapse
`{
 
  *  "cards": [
    *  { 
      *  "nmID": 12345678, 
 
      *  "imtID": 123654789, 
 
      *  "nmUUID": "01bda0b1-5c0b-736c-b2be-d0a6543e9be", 
 
      *  "subjectID": 7771, 
 
      *  "subjectName": "AKF системы", 
 
      *  "vendorCode": "wb7f6mumjr1", 
 
      *  "brand": "Тест", 
 
      *  "title": "Тест-система", 
 
      *  "description": "Тестовое описание", 
 
      *  "needKiz": false, 
 
      *  "photos": [
        *  { 
          *  "big": "", 
 
          *  "c246x328": "", 
 
          *  "c516x688": "", 
 
          *  "square": "", 
 
          *  "tm": "" 
  } 
 ], 
 
      *  "video": "", 
 
      *  "wholesale": { 
        *  "enabled": true, 
 
        *  "quantum": 112 
  }, 
 
      *  "dimensions": { 
        *  "length": 55, 
 
        *  "width": 40, 
 
        *  "height": 15, 
 
        *  "weightBrutto": 6.24, 
 
        *  "isValid": false 
  }, 
 
      *  "characteristics": [
        *  { 
          *  "id": 14177449, 
 
          *  "name": "Цвет", 
 
          *  "value": [
            * "красно-сиреневый"
 ] 
  } 
 ], 
 
      *  "sizes": [
        *  { 
          *  "chrtID": 316399238, 
 
          *  "techSize": "0", 
 
          *  "skus": [
            * "987456321654"
 ] 
  } 
 ], 
 
      *  "tags": [
        *  { 
          *  "id": 592569, 
 
          *  "name": "Популярный", 
 
          *  "color": "D1CFD7" 
  } 
 ], 
 
      *  "createdAt": "2023-12-06T11:17:00.96577Z", 
 
      *  "updatedAt": "2023-12-06T11:17:00.96577Z" 
  } 
 ], 
 
  *  "cursor": { 
    *  "updatedAt": "2023-12-06T11:17:00.96577Z", 
 
    *  "nmID": 123654123, 
 
    *  "total": 1 
  } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)List of failed product cards with errors /content/v2/cards/error/list
posthttps://content-api.wildberries.ru/content/v2/cards/error/list
https://content-api.wildberries.ru/content/v2/cards/error/list
Method description
Returns the list of product cards ([drafts](https://seller.wildberries.ru/new-goods/error-cards)) and the list of errors encountered during product card creation or editing.   
  
The data is returned in batches. One batch contains:
  * all errors for one merged product card `imtID` in one request during product cards [creation](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * all errors in one request during product cards [creation with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post) or [editing](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post).   
  
To get more than 100 batches, use pagination:


  1. Make first request:   
```
   {
     "cursor": {
       "limit": 100
     },
     "order": {
       "ascending": true
     }
   }
```

  2. Copy `"updatedAt": "***","batchUUID": "***"` from the response `cursor` and paste into the request `cursor`.
  3. Repeat the request.
  4. Repeat 2 and 3, until you receive in the response `"next": false`. This will mean that you have received all the batches.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 10 requests | 6 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language of subject names:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

  
---|---  
##### Request Body schema: application/json
required
cursor |  object (swagger.PublicErrorsCursorInput)  Paginator  
---|---  
order |  object (swagger.PublicErrorsOrderV2)  The order of return of batches  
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
 
  *  "cursor": { 
    *  "limit": 31, 
 
    *  "updatedAt": "2025-08-05T17:54:40+08:00", 
 
    *  "batchUUID": "bca3744c-1c8b-4588-b345-62af3b2899ae" 
  }, 
 
  *  "order": {
    *  "ascending": true 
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
ExpandCollapse
`{
 
  *  "data": { 
    *  "items": [ 
      *  { 
        *  "batchUUID": "b15fecaf-57fd-4b63-ab6f-18d630b8793e", 
 
        *  "subjects": { 
          *  "wb15j2kjk9": { 
            *  "id": 8827, 
 
            *  "name": "Автомобили с пробегом" 
  }, 
 
          *  "wb3g6advyh": { 
            *  "id": 8827, 
 
            *  "name": "Автомобили с пробегом" 
  }, 
 
          *  "wb3g7xx8g9": { 
            *  "id": 8827, 
 
            *  "name": "Автомобили с пробегом" 
  }, 
 
          *  "wb4uphjn61": { 
            *  "id": 8827, 
 
            *  "name": "Автомобили с пробегом" 
  }, 
 
          *  "wb64nayozt": { 
            *  "id": 8827, 
 
            *  "name": "Автомобили с пробегом" 
  } 
  }, 
 
        *  "brands": { }, 
 
        *  "vendorCodes": [ 
          *  "wb64nayozt",
 
          *  "wb15j2kjk9",
 
          *  "wb3g7xx8g9",
 
          *  "wb3g6advyh",
 
          * "wb4uphjn61"
  ], 
 
        *  "errors": { 
          *  "wb15j2kjk9": [
            * "Поле Наименование не должно содержать запрещенные символы: 😈 😊 🤨"
 ], 
 
          *  "wb3g6advyh": [
            * "Поле Наименование не должно содержать запрещенные символы: 😊 🤨 😈"
 ], 
 
          *  "wb3g7xx8g9": [
            * "Поле Наименование не должно содержать запрещенные символы: 🤯"
 ], 
 
          *  "wb4uphjn61": [
            * "Поле Наименование не должно содержать запрещенные символы: 😊 🤨 😈"
 ], 
 
          *  "wb64nayozt": [
            * "Поле Наименование не должно содержать запрещенные символы: 😈 😊 🤨"
 ] 
  } 
  },
 
      *  { 
        *  "batchUUID": "30aa42ec-fb49-45ec-86d5-ddf9911e7e3f", 
 
        *  "subjects": {
          *  "test_pasha1": { 
            *  "id": 184, 
 
            *  "name": "Рубашки" 
  } 
 }, 
 
        *  "brands": { }, 
 
        *  "vendorCodes": [
          * "test_pasha1"
 ], 
 
        *  "errors": {
          *  "test_pasha1": [ 
            *  "Запрещено использовать E-Mail в поле Наименование",
 
            * "Запрещено использовать E-Mail в поле Описание"
  ] 
 } 
  } 
  ], 
 
    *  "cursor": { 
      *  "next": true, 
 
      *  "updatedAt": "2025-08-25T10:05:21Z", 
 
      *  "batchUUID": "1cd79751-de1f-46c8-a444-a941d35dde56" 
  } 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/get)List of failed product cards with errors Deprecated /content/v2/cards/error/list
gethttps://content-api.wildberries.ru/content/v2/cards/error/list
https://content-api.wildberries.ru/content/v2/cards/error/list
Method description
The method will be disabled on September 30. Use [the current method](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Example: locale=en Language of multi-language parameters (for which the multi-language option is provided). Is not used in the sandbox  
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
      *  "object": "Блузки", 
 
      *  "vendorCode": "6000000001", 
 
      *  "updateAt": "2022-06-15T14:37:13Z", 
 
      *  "errors": [
        * "Поля Рос. размер, Размер обязательны для заполнения"
 ], 
 
      *  "objectID": 1234 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)Update product cards /content/v2/cards/update
posthttps://content-api.wildberries.ru/content/v2/cards/update
https://content-api.wildberries.ru/content/v2/cards/update
Method description
Edits product cards. If you need some product data, get it using [product cards list](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1list/post).
**all** parameters of the product card in the request, including those you do not intend to update. 
The dimensions of the products can only be specified in `centimeters`, and the weight of packed products must be specified in `kilograms`.
You can not edit or delete barcodes but you can add new ones. You have not to send `photos`, `video` and `tags` and can not edit them.
If this method response is Success (`200`) but product card was not updated, check errors using [list of failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post).
With one request you can edit maximum 3000 product cards (`nmID`). Maximum request size is 10 Mb.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 10 requests | 6 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
Array 
nmIDrequired |  integer WB article  
---|---  
vendorCoderequired |  string Seller's article  
brand |  string Brand  
title |  string <= 60 characters Product title  
description |  string Product description  
The maximum number of characters depends on the product category  
Standard - 2000, minimum - 1000, maximum - 5000  
More details about description rules in **Product card filling rules** in [Instructions](https://seller.wildberries.ru/help-center/article/A-113#%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5) category of sellers portal  
dimensions |  object Dimensions and weight of the product `with packaging`.   
Specify in `centimeters` and `kilogramms` for any product  
characteristics |  Array of objects Product characteristics  
sizesrequired |  Array of objects Product sizes  
If product has no sizes, send only barcodes  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**413 **
The request body size exceeds the given limit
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
    *  "nmID": 11111111, 
 
    *  "vendorCode": "wbiz72wmro", 
 
    *  "brand": "", 
 
    *  "title": "Свитер женский оверсайз с горлом", 
 
    *  "description": "12345", 
 
    *  "dimensions": { 
      *  "length": 55, 
 
      *  "width": 40, 
 
      *  "height": 15, 
 
      *  "weightBrutto": 3 
  }, 
 
    *  "characteristics": [ 
      *  { 
        *  "id": 14177450, 
 
        *  "value": [
          * "хлопок 50% акрил 50%"
 ] 
  },
 
      *  { 
        *  "id": 50, 
 
        *  "value": [
          * "свободный крой"
 ] 
  } 
  ], 
 
    *  "sizes": [
      *  { 
        *  "chrtID": 12345678, 
 
        *  "techSize": "ONE SIZE", 
 
        *  "wbSize": "78-90", 
 
        *  "skus": [
          * "123487653460134"
 ] 
  } 
 ] 
  } 

 ]`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 413
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1moveNm/post)Merging or separating of product cards /content/v2/cards/moveNm
posthttps://content-api.wildberries.ru/content/v2/cards/moveNm
https://content-api.wildberries.ru/content/v2/cards/moveNm
Method description
The method merges and separates product cards. Product cards are considered merged if they have the same `imtID`.  
  

To merge product cards, make a request **specifying** the `imtID`. You can merge up to 30 product cards at a time.  

To separate product cards, make a request **without specifying** the `imtID`. New `imtID`s will be generated for the separated cards.  
  

If you separate multiple product cards simultaneously, these cards will merge into one and receive a new `imtID`.  

To assign a unique `imtID` to each product card, you need to send one product card per request.  
  

The maximum request size is 10 MB.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
One of
requestMoveNmsImtConnrequestMoveNmsImtDisconn
targetIMTrequired |  integer Seller's existing `imtID`, in which product cards have to be merged  
---|---  
nmIDsrequired |  Array of integers `nmID` to be merged, maximum 30  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**413 **
The request body size exceeds the given limit
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Example
requestMoveNmsImtConn requestMoveNmsImtDisconnrequestMoveNmsImtConn
Copy
ExpandCollapse
`{
 
  *  "targetIMT": 123, 
 
  *  "nmIDs": [ 
    *  837459235,
 
    * 828572090
  ] 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 413
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1delete~1trash/post)Transfer product card to trash /content/v2/cards/delete/trash
posthttps://content-api.wildberries.ru/content/v2/cards/delete/trash
https://content-api.wildberries.ru/content/v2/cards/delete/trash
Method description
Transfers the product card to trash. In doing so, the product card would not be deleted.
`imtID`. 
After 30 days in the trash the product card would be deleted automatically. The trash is cleared every night according to Moscow time.  
The product card can be deleted at any time in [personal account](https://seller.wildberries.ru/new-goods/basket-cards).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDs |  Array of integers WB article (max. 1000)  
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
  *  "nmIDs": [ 
    *  123456789,
 
    * 987654321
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
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1recover/post)Recover product card from trash /content/v2/cards/recover
posthttps://content-api.wildberries.ru/content/v2/cards/recover
https://content-api.wildberries.ru/content/v2/cards/recover
Method description
Returns the product card from trash
`imtID` doesn't remain the same as it was for the product card in the trash. 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmIDs |  Array of integers WB article (max. 1000)  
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
  *  "nmIDs": [ 
    *  123456789,
 
    * 987654321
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
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": { } 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1get~1cards~1trash/post)Product cards in trash list /content/v2/get/cards/trash
posthttps://content-api.wildberries.ru/content/v2/get/cards/trash
https://content-api.wildberries.ru/content/v2/get/cards/trash
Method description
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) of the **Promotion** category 
Returns list of product cards in trash.
To get full list of product cards, if their number **exceed 100** , user need to use pagination.
  1. Make the first request:   
```
   {
     "settings": {
       "cursor": {
         "limit": 100
       }
     }
   }
```

  2. From last part of response list copy 2 strings from `cursor` field response:
     * `"trashedAt": "***"`
     * `"nmID": ***`
  3. Paste copied strings in `cursor` request parameter, repeat the method request.
  4. Repeat 2 and 3, until `total` will be less than `limit` in response. This will mean you got all cards.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Enum: "ru" "en" "zh" Language for response of the `name`, `value` and `object` fields:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

Not used in the sandbox  
---|---  
##### Request Body schema: application/json
required
settings |  object Settings  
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
  *  "settings": { 
    *  "sort": {
      *  "ascending": false 
 }, 
 
    *  "filter": {
      *  "textSearch": "4603743187500888" 
 }, 
 
    *  "cursor": { 
      *  "trashedAt": "2023-12-06T11:17:00.96577Z", 
 
      *  "nmID": 370870300, 
 
      *  "limit": 11 
  } 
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
ExpandCollapse
`{
 
  *  "cards": [
    *  { 
      *  "nmID": 1234567, 
 
      *  "vendorCode": "wb5xsy5ftj", 
 
      *  "subjectID": 1436, 
 
      *  "subjectName": "Ведра хозяйственные", 
 
      *  "photos": [
        *  { 
          *  "big": "", 
 
          *  "c246x328": "", 
 
          *  "c516x688": "", 
 
          *  "square": "", 
 
          *  "tm": "" 
  } 
 ], 
 
      *  "video": "", 
 
      *  "wholesale": { 
        *  "enabled": true, 
 
        *  "quantum": 114 
  }, 
 
      *  "sizes": [
        *  { 
          *  "chrtID": 111111111, 
 
          *  "techSize": "0", 
 
          *  "skus": [
            * "xxxxxxxxxxxx"
 ] 
  } 
 ], 
 
      *  "dimensions": { 
        *  "length": 35, 
 
        *  "width": 40, 
 
        *  "height": 15, 
 
        *  "weightBrutto": 2.9, 
 
        *  "isValid": false 
  }, 
 
      *  "createdAt": "2023-12-05T14:55:09.323462Z", 
 
      *  "trashedAt": "2023-12-06T10:57:42.193028Z" 
  } 
 ], 
 
  *  "cursor": { 
    *  "trashedAt": "2023-12-06T10:57:42.193028Z", 
 
    *  "nmID": 194128521, 
 
    *  "total": 1 
  } 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Media-Files)Media Files
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Content** category 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Media-Files/paths/~1content~1v3~1media~1file/post)Upload media file /content/v3/media/file
posthttps://content-api.wildberries.ru/content/v3/media/file
https://content-api.wildberries.ru/content/v3/media/file
Method description
Uploads and adds one media file for the product card.
Requirements for images:
  * maximum images for each product card — 30,
  * minimal resolution – 700 × 900 pixels,
  * maximum size — 32 МB,
  * minimal quality — 65%,
  * formats — JPG, PNG, BMP, GIF (static), WebP.


Requirements for video:
  * maximum one video for each product card
  * maximum size — 50 MB
  * formats — MOV, MP4


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### header Parameters
X-Nm-Idrequired |  string Example: 213864079 Wildberries article  
---|---  
X-Photo-Numberrequired |  integer Example: 2 Number of media file, starting from `1`. To add the video set `1`. To add the image to the uploaded ones, set file the number more then number of uploaded files.  
##### Request Body schema: multipart/form-data
required
uploadfile |  string <binary>  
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
 
  *  "data": { }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Media-Files/paths/~1content~1v3~1media~1save/post)Upload media files via links /content/v3/media/save
posthttps://content-api.wildberries.ru/content/v3/media/save
https://content-api.wildberries.ru/content/v3/media/save
Method description
The method uploads a set of media files to a product card by specifying links in the request.
`data`) replace old ones (`mediaFiles`). To add new files, set links both to new and old files. 
Requirements for links:
  * the link must directly lead to the file. Ensure the link does not lead to a preview or authorization page. If the link leads to TXT or HTML page, it is considered incorrect
  * no authorization is required to access the file via the link


Requirements for images:
  * maximum images for each product card — 30
  * minimal resolution – 700 × 900 pixels
  * maximum size — 32 MB
  * minimal quality — 65%
  * formats — JPG, PNG, BMP, GIF (static), WebP


Requirements for video:
  * maximum one video for each product card
  * maximum size — 50 MB
  * formats — MOV, MP4


If one or several images or a video do not meet the requirements, no images and a video will be uploaded even if you have the success response (`200`)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmId |  integer Wildberries article  
---|---  
data |  Array of strings Links to images in the order that they are on the card, and a video at any position of the array  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**409 **
Error saving some of the links
**422 **
The parameter nmId is missing
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "nmId": 213864079, 
 
  *  "data": [ 
    *  "",
 
    *  "" 
  ] 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 409
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags)Tags
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Content** category 
Service for operating with the tags of product cards. Tags are designed to quickly find a product card in your user panel.
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags/paths/~1content~1v2~1tags/get)Tags list /content/v2/tags
gethttps://content-api.wildberries.ru/content/v2/tags
https://content-api.wildberries.ru/content/v2/tags
Method description
Returns seller's tags list
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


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
 
  *  "data": [
    *  { 
      *  "id": 1, 
 
      *  "color": "D1CFD7", 
 
      *  "name": "Sale" 
  } 
 ], 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags/paths/~1content~1v2~1tag/post)Create a tag /content/v2/tag
posthttps://content-api.wildberries.ru/content/v2/tag
https://content-api.wildberries.ru/content/v2/tag
Method description
Creates a tag.
It is possible to create 15 tags.
The maximum length of a tag is 15 characters
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
color |  string Tag color. Available colors:
  * `D1CFD7` — grey
  * `FEE0E0` — red
  * `ECDAFF` — purple
  * `E4EAFF` — blue
  * `DEF1DD` — green
  * `FFECC7` — yellow

  
---|---  
name |  string Tag name  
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
 
  *  "color": "D1CFD7", 
 
  *  "name": "Sale" 
 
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
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags/paths/~1content~1v2~1tag~1{id}/patch)Update the tag /content/v2/tag/{id}
patchhttps://content-api.wildberries.ru/content/v2/tag/{id}
https://content-api.wildberries.ru/content/v2/tag/{id}
Method description
Changes tag data: name and color
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### path Parameters
idrequired |  integer Example: 1 Numeric tag ID  
---|---  
##### Request Body schema: application/json
required
color |  string Tag color  
---|---  
name |  string Tag name  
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
 
  *  "color": "D1CFD7", 
 
  *  "name": "Sale" 
 
 }`
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Success
Copy
`{
 
  *  "data": null, 
 
  *  "error": true, 
 
  *  "errorText": "Bad request", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags/paths/~1content~1v2~1tag~1{id}/delete)Delete the tag /content/v2/tag/{id}
deletehttps://content-api.wildberries.ru/content/v2/tag/{id}
https://content-api.wildberries.ru/content/v2/tag/{id}
Method description
Deletes the tag
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### path Parameters
idrequired |  integer Example: 1 Numeric tag ID  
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
`{
 
  *  "data": null, 
 
  *  "error": true, 
 
  *  "errorText": "Such a tag does not exist", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags/paths/~1content~1v2~1tag~1nomenclature~1link/post)Tag management in the product card /content/v2/tag/nomenclature/link
posthttps://content-api.wildberries.ru/content/v2/tag/nomenclature/link
https://content-api.wildberries.ru/content/v2/tag/nomenclature/link
Method description
The method allows to add tags to the product card and remove tags from the product card.  
When removing a tag from a product card, the tag itself is not removed.  
It is possible to add 15 tags to a product card.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Content** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 100 requests | 600 milliseconds | 5 requests  
Exceptions are the methods:
  * [creating product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload/post)
  * [creating product cards with merge](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards/paths/~1content~1v2~1cards~1upload~1add/post)
  * [editing product cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1update/post)
  * [getting failed product cards with errors](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards/paths/~1content~1v2~1cards~1error~1list/post)


##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmID |  integer WB article  
---|---  
tagsIDs |  Array of integers An array of numeric tag IDs.  
When removing a tag from a product card, the tag itself is not removed.  
To add tags to existing ones in the product card, you need to specify in the request the new tags and the tags that are already exist in the product card.  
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
 
  *  "nmID": 179891389, 
 
  *  "tagsIDs": [
    * 123456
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
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts)Prices and Discounts
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Prices and Discounts** category 
Methods to set prices and discounts.   
  
When you update price or discounts, some product data may be not updated. For example, if you set incorrect price or discount. Check the upload status with the [processed upload state](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1tasks/get) methods.   
  
Upload statuses:
  * `3` — processed, no errors in products, prices and discounts were updated
  * `4` — canceled
  * `5` — processed, but some products have errors. Prices and Discounts for the other products were updated. You can get errors with the [processed upload details](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1goods~1task/get) method.
  * `6` — processed, but all products have errors. You can get errors with the [processed upload details](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1goods~1task/get) method too.


If you set discounts with [promo calendar](https://dev.wildberries.ru/en/openapi/promotion#tag/Promotions-Calendar), uploads are processing. Discount will be set at promo start. This upload has status `1`, and you can get upload state and details with the [unprocessed upload state](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1buffer~1tasks/get) and [unprocessed upload details](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1buffer~1goods~1task/get) methods.
`2`. 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1upload~1task/post)Set prices and discounts /api/v2/upload/task
posthttps://discounts-prices-api.wildberries.ru/api/v2/upload/task
https://discounts-prices-api.wildberries.ru/api/v2/upload/task
Method description
Sets prices and discounts.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
datarequired |  Array of objects (Goods)  Products, prices and discounts. Maximum 1,000 products. Both price and discount can not be empty   
  
If the new price with discount is at least 3 times less than the previous one, the price will go into [price quarantine](https://seller.wildberries.ru/discount-and-prices/quarantine) and will not change. You will get the error in the response of the upload states methods.   
  
You can edit price/discount using API or remove the price out of quarantine in [your account](https://seller.wildberries.ru/discount-and-prices/quarantine)  
---|---  
### Responses
**200 **
Success
**208 **
Upload already exists
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**422 **
Unexpected result
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "data": [
    *  { 
      *  "nmID": 123, 
 
      *  "price": 999, 
 
      *  "discount": 30 
  } 
 ] 

 }`
### Response samples
  * 200
  * 208
  * 400
  * 401
  * 403
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { 
    *  "id": 0, 
 
    *  "alreadyExists": false 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1upload~1task~1size/post)Sets size prices /api/v2/upload/task/size
posthttps://discounts-prices-api.wildberries.ru/api/v2/upload/task/size
https://discounts-prices-api.wildberries.ru/api/v2/upload/task/size
Method description
Sets different prices for different sizes.
Only for products from categories where size price setting is available. For these products `"editableSizePrice":true` in [Get product sizes with prices](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1size~1nm/get) response.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
datarequired |  Array of objects (SizeGoodsBody)  Sizes and prices. Maximum 1,000 sizes   
  
For products with [size-based pricing](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1upload~1task~1size/post), [quarantine](https://seller.wildberries.ru/discount-and-prices/quarantine) does not apply.  
---|---  
### Responses
**200 **
Success
**208 **
Upload already exists
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**422 **
Unexpected result
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "data": [
    *  { 
      *  "nmID": 123, 
 
      *  "sizeID": 98989887, 
 
      *  "price": 999 
  } 
 ] 

 }`
### Response samples
  * 200
  * 208
  * 400
  * 401
  * 403
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { 
    *  "id": 0, 
 
    *  "alreadyExists": false 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1upload~1task~1club-discount/post)Set WB Club discounts /api/v2/upload/task/club-discount
posthttps://discounts-prices-api.wildberries.ru/api/v2/upload/task/club-discount
https://discounts-prices-api.wildberries.ru/api/v2/upload/task/club-discount
Method description
Sets WB Club subscription discounts.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
datarequired |  Array of objects (ClubDisc)  Products and WB Club discounts. Maximum 1,000 products.  
---|---  
### Responses
**200 **
Success
**208 **
Upload already exists
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**422 **
Unexpected result
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "data": [
    *  { 
      *  "nmID": 123, 
 
      *  "clubDiscount": 5 
  } 
 ] 

 }`
### Response samples
  * 200
  * 208
  * 400
  * 401
  * 403
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { 
    *  "id": 0, 
 
    *  "alreadyExists": false 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1tasks/get)Processed upload state /api/v2/history/tasks
gethttps://discounts-prices-api.wildberries.ru/api/v2/history/tasks
https://discounts-prices-api.wildberries.ru/api/v2/history/tasks
Method description
Returns the processed upload data.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
uploadIDrequired |  integer Example: uploadID=146567 Download ID  
---|---  
### Responses
**200 **
Success
**400 **
Неправильный запрос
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
 
  *  "data": { 
    *  "uploadID": 395643565, 
 
    *  "status": 3, 
 
    *  "uploadDate": "2022-08-21T22:00:13+02:00", 
 
    *  "activationDate": "2022-08-21T22:00:13+02:00", 
 
    *  "overAllGoodsNumber": 0, 
 
    *  "successGoodsNumber": 0 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1goods~1task/get)Processed upload details /api/v2/history/goods/task
gethttps://discounts-prices-api.wildberries.ru/api/v2/history/goods/task
https://discounts-prices-api.wildberries.ru/api/v2/history/goods/task
Method description
Returns products in processed upload including product errors.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer <uint> <= 1000 Example: limit=10 Number of elements per page (pagination)  
---|---  
offset |  integer <uint> >= 0 Example: offset=0 How many results to skip. For example, with value `10`, the response will start with the 11 element  
uploadIDrequired |  integer Example: uploadID=146567 Download ID  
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
  *  "data": { 
    *  "uploadID": 3235236546, 
 
    *  "historyGoods": [
      *  { 
        *  "nmID": 544833232, 
 
        *  "vendorCode": "34552332", 
 
        *  "sizeID": 54483342, 
 
        *  "techSizeName": "42", 
 
        *  "price": 1500, 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "discount": 25, 
 
        *  "clubDiscount": 5, 
 
        *  "status": 1, 
 
        *  "errorText": "You can't change the item price. Item was added to the Sale due to high inventory" 
  } 
 ] 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1buffer~1tasks/get)Unprocessed upload state /api/v2/buffer/tasks
gethttps://discounts-prices-api.wildberries.ru/api/v2/buffer/tasks
https://discounts-prices-api.wildberries.ru/api/v2/buffer/tasks
Method description
Returns the processing upload data.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
uploadIDrequired |  integer Example: uploadID=146567 Download ID  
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
 
  *  "data": { 
    *  "uploadID": 395643565, 
 
    *  "status": 1, 
 
    *  "uploadDate": "2022-08-21T22:00:13+02:00", 
 
    *  "activationDate": "2022-08-21T22:00:13+02:00", 
 
    *  "overAllGoodsNumber": 100, 
 
    *  "successGoodsNumber": 0 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1buffer~1goods~1task/get)Unprocessed upload details /api/v2/buffer/goods/task
gethttps://discounts-prices-api.wildberries.ru/api/v2/buffer/goods/task
https://discounts-prices-api.wildberries.ru/api/v2/buffer/goods/task
Method description
Returns products in processing upload including product errors.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer <uint> <= 1000 Example: limit=10 Number of elements per page (pagination)  
---|---  
offset |  integer <uint> >= 0 Example: offset=0 How many results to skip. For example, with value `10`, the response will start with the 11 element  
uploadIDrequired |  integer Example: uploadID=146567 Download ID  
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
 
  *  "data": { 
    *  "uploadID": 3235236546, 
 
    *  "bufferGoods": [
      *  { 
        *  "nmID": 544833232, 
 
        *  "vendorCode": "34552332", 
 
        *  "sizeID": 54483342, 
 
        *  "techSizeName": "XXL", 
 
        *  "price": 1500, 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "discount": 25, 
 
        *  "clubDiscount": 5, 
 
        *  "status": 1, 
 
        *  "errorText": null 
  } 
 ] 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1filter/get)Get products with prices /api/v2/list/goods/filter
gethttps://discounts-prices-api.wildberries.ru/api/v2/list/goods/filter
https://discounts-prices-api.wildberries.ru/api/v2/list/goods/filter
Method description
Returns product data.   
  
You can specify only one article in one request.   
  
To get data for all products, do not set the article, set `limit=1000`, and use the `offset` field to set the data offset. The offset should be calculated using the formula: `offset` plus `limit` from the previous request. Repeat the request until you receive a response with an empty array.  
  
Use separate methods to get data:
  * for [more than one product by article](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1filter/post)
  * for [the size of the product](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1size~1nm/get)


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer <uint> <= 1000 Example: limit=10 Number of elements per page (pagination)  
---|---  
offset |  integer <uint> >= 0 Example: offset=0 How many results to skip. For example, with value `10`, the response will start with the 11 element  
filterNmID |  integer Example: filterNmID=44589768676 WB article for search  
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
 
  *  "data": {
    *  "listGoods": [
      *  { 
        *  "nmID": 98486, 
 
        *  "vendorCode": "07326060", 
 
        *  "sizes": [
          *  { 
            *  "sizeID": 3123515574, 
 
            *  "price": 500, 
 
            *  "discountedPrice": 350, 
 
            *  "clubDiscountedPrice": 332.5, 
 
            *  "techSizeName": "42" 
  } 
 ], 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "discount": 30, 
 
        *  "clubDiscount": 5, 
 
        *  "editableSizePrice": true 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1filter/post)Get products with prices by articles /api/v2/list/goods/filter
posthttps://discounts-prices-api.wildberries.ru/api/v2/list/goods/filter
https://discounts-prices-api.wildberries.ru/api/v2/list/goods/filter
Method description
Returns product data by its article.   
  
You can specify more than one article in one request.   
  
Use separate methods to get data:
  * for [all products without specifying articles](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1filter/get)
  * for [the size of the product](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1size~1nm/get).


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
nmListrequired |  Array of integers [ 1 .. 1000 ] items WB articles for search  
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
  *  "nmList": [ 
    *  26613989,
 
    * 1348041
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
    *  "listGoods": [
      *  { 
        *  "nmID": 98486, 
 
        *  "vendorCode": "07326060", 
 
        *  "sizes": [
          *  { 
            *  "sizeID": 3123515574, 
 
            *  "price": 500, 
 
            *  "discountedPrice": 350, 
 
            *  "clubDiscountedPrice": 332.5, 
 
            *  "techSizeName": "42" 
  } 
 ], 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "discount": 30, 
 
        *  "clubDiscount": 5, 
 
        *  "editableSizePrice": true 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1list~1goods~1size~1nm/get)Get product sizes with prices /api/v2/list/goods/size/nm
gethttps://discounts-prices-api.wildberries.ru/api/v2/list/goods/size/nm
https://discounts-prices-api.wildberries.ru/api/v2/list/goods/size/nm
Method description
Returns sizes data for the product. Only for products from categories where size price setting is available. For these products `"editableSizePrice":true`.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer <uint> <= 1000 Example: limit=10 Number of elements per page (pagination)  
---|---  
offset |  integer <uint> >= 0 Example: offset=0 How many results to skip. For example, with value `10`, the response will start with the 11 element  
nmIDrequired |  integer Example: nmID=1 WB article  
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
 
  *  "data": {
    *  "listGoods": [
      *  { 
        *  "nmID": 123, 
 
        *  "sizeID": 98989887, 
 
        *  "vendorCode": "34552332", 
 
        *  "price": 1000, 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "discountedPrice": 700, 
 
        *  "clubDiscountedPrice": 665, 
 
        *  "discount": 30, 
 
        *  "clubDiscount": 5, 
 
        *  "techSizeName": "42", 
 
        *  "editableSizePrice": true 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "string" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1quarantine~1goods/get)Get products in quarantine /api/v2/quarantine/goods
gethttps://discounts-prices-api.wildberries.ru/api/v2/quarantine/goods
https://discounts-prices-api.wildberries.ru/api/v2/quarantine/goods
Method description
Returns information about products in quarantine.   
  
If the product new price with discount will be minimum 3 times less than the old price, the product will be placed in [quarantine](https://seller.wildberries.ru/discount-and-prices/quarantine) and will be sold at the old price. An error about this will be in the [upload states](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1history~1tasks/get) method response.   
  
You can change price or discount via API or release product from quarantine in [personal account](https://seller.wildberries.ru/discount-and-prices/quarantine).   
  
For products with [size-based pricing](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts/paths/~1api~1v2~1upload~1task~1size/post), quarantine does not apply.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Prices and Discounts** category:  Period | Limit | Interval | Burst  
---|---|---|---  
6 seconds | 10 requests | 600 milliseconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
limitrequired |  integer <uint> <= 1000 Example: limit=10 Number of elements per page (pagination)  
---|---  
offset |  integer <uint> >= 0 Example: offset=0 How many results to skip. For example, with value `10`, the response will start with the 11 element  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**422 **
Unexpected result
**429 **
Too many requests
### Response samples
  * 200
  * 400
  * 401
  * 403
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": {
    *  "quarantineGoods": [
      *  { 
        *  "nmID": 206025152, 
 
        *  "sizeID": null, 
 
        *  "techSizeName": "", 
 
        *  "currencyIsoCode4217": "RUB", 
 
        *  "newPrice": 134, 
 
        *  "oldPrice": 4000, 
 
        *  "newDiscount": 25, 
 
        *  "oldDiscount": 25, 
 
        *  "priceDiff": -2899.5 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "" 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses)Seller Warehouses
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1offices/get)Get offices /api/v3/offices
gethttps://marketplace-api.wildberries.ru/api/v3/offices
https://marketplace-api.wildberries.ru/api/v3/offices
Method description
Returns a list of all offices to link to seller warehouse.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **seller warehouses** methods:  Period | Limit | Interval | Burst  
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
`[
  *  { 
    *  "address": "ул. Троицкая, Подольск, Московская обл.", 
 
    *  "name": "Коледино", 
 
    *  "city": "Москва", 
 
    *  "id": 15, 
 
    *  "longitude": 55.386871, 
 
    *  "latitude": 37.588898, 
 
    *  "cargoType": 1, 
 
    *  "deliveryType": 1, 
 
    *  "federalDistrict": "Центральный", 
 
    *  "selected": true 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1warehouses/get)Get warehouses /api/v3/warehouses
gethttps://marketplace-api.wildberries.ru/api/v3/warehouses
https://marketplace-api.wildberries.ru/api/v3/warehouses
Method description
Returns a list of all seller's warehouses.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **seller warehouses** methods:  Period | Limit | Interval | Burst  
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
`[
  *  { 
    *  "name": "Kosmonavtov 14", 
 
    *  "officeId": 15, 
 
    *  "id": 1, 
 
    *  "cargoType": 1, 
 
    *  "deliveryType": 1, 
 
    *  "isDeleting": false, 
 
    *  "isProcessing": true 
  } 

 ]`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1warehouses/post)Create warehouse /api/v3/warehouses
posthttps://marketplace-api.wildberries.ru/api/v3/warehouses
https://marketplace-api.wildberries.ru/api/v3/warehouses
Method description
Creates a seller's warehouse. You cannot link an office that is already in use.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **seller warehouses** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
namerequired |  string [ 1 .. 200 ] characters Seller's warehouse name  
---|---  
officeIdrequired |  integer >= 1 Office ID  
### Responses
**201 **
Created
**400 **
Bad request
**401 **
Unauthorized
**403 **
Access denied
**404 **
Not found
**409 **
Error creating a new warehouse
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "name": "Koledino 2", 
 
  *  "officeId": 15 
 
 }`
### Response samples
  * 201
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
  *  "id": 2 

 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1warehouses~1{warehouseId}/put)Update warehouse /api/v3/warehouses/{warehouseId}
puthttps://marketplace-api.wildberries.ru/api/v3/warehouses/{warehouseId}
https://marketplace-api.wildberries.ru/api/v3/warehouses/{warehouseId}
Method description
Updates the seller's warehouse details. Changing the linked office is allowed once per day. You cannot link an office that is already in use.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **seller warehouses** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
---|---  
##### Request Body schema: application/json
required
namerequired |  string [ 1 .. 200 ] characters Seller's warehouse name  
---|---  
officeIdrequired |  integer >= 1 Office ID  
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
Error updating a warehouse
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "name": "Koledino", 
 
  *  "officeId": 15 
 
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
IncorrectRequestBody WarehouseNameInvalidIncorrectRequestBody
Copy
`{
 
  *  "message": "Incorrect request body", 
 
  *  "code": "IncorrectRequestBody" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1warehouses~1{warehouseId}/delete)Delete warehouse /api/v3/warehouses/{warehouseId}
deletehttps://marketplace-api.wildberries.ru/api/v3/warehouses/{warehouseId}
https://marketplace-api.wildberries.ru/api/v3/warehouses/{warehouseId}
Method description
Deletes the seller's warehouse.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **seller warehouses** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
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
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1dbw~1warehouses~1{warehouseId}~1contacts/get)Contacts list /api/v3/dbw/warehouses/{warehouseId}/contacts
gethttps://marketplace-api.wildberries.ru/api/v3/dbw/warehouses/{warehouseId}/contacts
https://marketplace-api.wildberries.ru/api/v3/dbw/warehouses/{warehouseId}/contacts
Method description
Returns a list of contacts linked to the seller's warehouse.   
Only for warehouses with delivery type `3` — Delivery by WB courier (DBW).
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for the methods of **getting** and **updating contacts lists** , **getting** and **deleting DBW metadata** and all **DBW assembly orders methods** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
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
  *  "contacts": [
    *  { 
      *  "comment": "Иванов Иван Иванович. Звонить с 10 до 21 часа.", 
 
      *  "phone": "+79998887766" 
  } 
 ] 

 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses/paths/~1api~1v3~1dbw~1warehouses~1{warehouseId}~1contacts/put)Update contacts list /api/v3/dbw/warehouses/{warehouseId}/contacts
puthttps://marketplace-api.wildberries.ru/api/v3/dbw/warehouses/{warehouseId}/contacts
https://marketplace-api.wildberries.ru/api/v3/dbw/warehouses/{warehouseId}/contacts
Method description
Updates the seller's warehouse contact list.   

**all** contact list parameters in the request, including those you do not intend to update. 
Only for warehouses with delivery type `3` — WB courier (DBW).  

A maximum of 5 contacts can be added to the warehouse. To delete contacts, send an empty `contacts` array.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for the methods of **getting** and **updating contacts lists** , **getting** and **deleting DBW metadata** and all **DBW assembly orders methods** :  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
---|---  
##### Request Body schema: application/json
required
contacts |  Array of objects <= 5 items  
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
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "contacts": [
    *  { 
      *  "comment": "Иванов Иван Иванович. Звонить с 10 до 21 часа.", 
 
      *  "phone": "+79998887766" 
  } 
 ] 

 }`
### Response samples
  * 400
  * 401
  * 403
  * 429


Content type
application/json
Example
IncorrectParameter IncorrectRequestBody UploadDataLimitDbw IncorrectRequestIncorrectParameter
Copy
`{
 
  *  "code": "IncorrectParameter", 
 
  *  "message": "IncorrectParameter" 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Inventory)Inventory
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Marketplace** category 
Inventory in sellers' warehouses
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Inventory/paths/~1api~1v3~1stocks~1{warehouseId}/put)Update inventory /api/v3/stocks/{warehouseId}
puthttps://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
https://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
Method description
Updates product inventory.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **inventory** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
---|---  
##### Request Body schema: application/json
stocksrequired |  Array of objects [ 1 .. 1000 ] items SKU array  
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
**406 **
Update of the inventory is blocked
**409 **
Error updating inventory
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "stocks": [
    *  { 
      *  "sku": "SkuTest123", 
 
      *  "amount": 10 
  } 
 ] 

 }`
### Response samples
  * 400
  * 401
  * 403
  * 404
  * 406
  * 409
  * 429


Content type
application/json
Example
IncorrectRequestBody IncorrectRequest IncorrectParameterIncorrectRequestBody
Copy
`{
 
  *  "message": "Incorrect request body", 
 
  *  "code": "IncorrectRequestBody" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Inventory/paths/~1api~1v3~1stocks~1{warehouseId}/delete)Delete inventory /api/v3/stocks/{warehouseId}
deletehttps://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
https://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
Method description
Deletes product inventory.
**This action is irreversible**. Deleted stock will require re-uploading to continue sales 
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **inventory** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
---|---  
##### Request Body schema: application/json
required
skus |  Array of strings [ 1 .. 1000 ] items SKUs array  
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
**404 **
Not found
**409 **
Error deleting inventory
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
ExpandCollapse
`{
  *  "skus": [
    * "BarcodeTest123"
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
 
  *  "message": "Incorrect request body", 
 
  *  "code": "IncorrectRequestBody" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Inventory/paths/~1api~1v3~1stocks~1{warehouseId}/post)Get inventory /api/v3/stocks/{warehouseId}
posthttps://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
https://marketplace-api.wildberries.ru/api/v3/stocks/{warehouseId}
Method description
Returns product inventory.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all **inventory** methods:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
##### Authorizations:
_HeaderApiKey_
##### path Parameters
warehouseIdrequired |  integer <int64> Example: 2 The seller's warehouse ID  
---|---  
##### Request Body schema: application/json
required
skusrequired |  Array of strings [ 1 .. 1000 ] items SKUs array  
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
  *  "skus": [
    * "BarcodeTest123"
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
  *  "stocks": [
    *  { 
      *  "sku": "SkuTest123", 
 
      *  "amount": 10 
  } 
 ] 

 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
