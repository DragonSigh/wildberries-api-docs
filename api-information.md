---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/api-information
crawled_at: 2025-10-01T11:30:38.015653
---

  * General
    * Introduction
    * Authorization
    * WB API Connection Check
    * News API
    * Seller Information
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
  * Documents and Accounting
  * Wildberries Digital


  * General
  * Introduction
    * How to get started with the API
    * Support
    * HTTP status codes
    * Rate Limits
  * Authorization
    * How to create a token
    * About the token
    * Token decode
  * WB API Connection Check
    * getConnection Check/ping
  * News API
    * getGetting seller portal news/api/communications/v2/news
  * Seller Information
    * getGet seller information/api/v1/seller-info


# General (general)
Description of the API, authorization, rate limits, and errors. Access to seller portal news and seller information. API connectivity check.
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/General)General
Description of the API, authorization, rate limits, and errors. Access to seller portal news and seller information. API connectivity check.
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction)Introduction
The Wildberries API provides sellers with tools to manage their store and obtain real-time and statistical information via the HTTP REST API protocol.  
  

The main advantage of the API is the ability to automate processes through integration with the seller's information systems, such as ERP, WMS, OMS, CRM. With the WB API, sellers can manage their store without manually using the website interface.  
  

Using the API to operate a store on Wildberries is a great way to:
  * automate routine processes
  * access up-to-date information
  * optimize inventory management


The API documentation is provided in the Swagger OpenAPI format and can be used for import into other tools, such as Postman, or for generating client code in various programming languages using Swagger CodeGen.  
  

For manual API testing you can use:
  * For Windows — 
  * For Linux — 


#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/How-to-get-started-with-the-API)How to get started with the API
  1. Register in the [seller's personal account](https://seller.wildberries.ru/).
  2. Go to the store settings and [create an API token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token). The token will allow you to access the WB API. The token system lets you control who interacts with your data through the API and how.
  3. Develop an integration with the API using your own developers or outsource specialists. You can also connect partner services from our [business solutions catalog](https://seller.wildberries.ru/auth-services).


[connection test method](https://dev.wildberries.ru/en/openapi/api-information#tag/WB-API-Connection-Check) to find out if requests are successfully reaching the API and if the API token is configured correctly. 
Practical tips:
  * **Use the documentation**.  
[Official WB API documentation](https://dev.wildberries.ru/en/openapi/api-information) will help you understand the functionality and capabilities of the API. It includes examples of possible requests and responses, a list of potential errors, rate limits, security rules, and more.
  * **Regularly check the integration**.  
Ensure that you are transmitting data correctly and note the responses you receive to timely update the integration. Remember the restrictions and take into account the request limits.
  * **Keep the API token secure**.  
Do not share it with third parties unnecessarily. Use only trusted services. If you detect suspicious activity, immediately delete and replace the token.
  * Contact [technical support](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Support) if needed.
  * Stay updated on WB API news and changes in:
    * [release notes](https://dev.wildberries.ru/release-notes)
    * [Wildberries news feed](https://seller.wildberries.ru/news-v2/news-list)


#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Support)Support
Technical support is conducted through dialogues in the [seller's personal account](https://seller.wildberries.ru/). When creating a new support request, use the **API** category.
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/HTTP-status-codes)HTTP status codes
Main response status codes for requests in the WB API:
Code | Description | How to resolve  
---|---|---  
**200** | Success |   
**204** | Deleted/Updated/Confirmed |   
**400** | Bad request | Check the request syntax  
**401** | Unauthorized | Check the authorization token. The token category must match the API category. Additionally, the token may be:  
• expired  
• incorrect  
• missing from the request  
**403** | Access denied | The token must not be generated by a deleted user. Access to the method must not be blocked. If you want to use the [Jam](https://seller.wildberries.ru/monetization/jam) methods, check your subscription in your personal account  
**404** | Not found | Check the request URL  
**409** | Status update error/Error adding label/etc | Check the request data. It must meet the service's requirements and limitations  
**413** | The request body size exceeds the given limit | Reduce the number of objects in the request  
**422** | Error processing request parameters/Unexpected result/etc | Check the request data. The request data must not contradict each other  
**429** | Too many requests | Check the method rate limits and retry the request later  
**5ХХ** | Internal service error | Service is unavailable. Retry the request later or contact WB technical support  
`details` field in `404` and `429` errors — we add useful information there regarding the use of methods 
Example of an error:
```
{
  "title": "path not found",
  "detail": "Please consult the https://dev.wildberries.ru/openapi/api-information",
  ...
  "status": 404,
  "statusText": "Not Found",
  "timestamp": "2025-04-24T07:25:28Z"
}

```

#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits)Rate Limits
The WB API has request rate limits. To evenly distribute the load, the `token bucket` algorithm is used. Limits for specific API methods are specified in the documentation.  
  

For example:
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Marketplace** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 300 requests | 200 milliseconds | 20 requests  
One request with a response code of `409` is counted as 5 requests
  * **Period** — the time interval during which the maximum number of requests according to the limit can be sent.
  * **Limit** — the maximum number of requests per period. In the example, up to 300 requests can be sent in one minute. Requests should be evenly distributed over time.
  * **Interval** — the time gap for pauses between requests. In the example, it should be `60 seconds/300 requests` — `200 milliseconds` or `0.2 seconds`. Use the interval to evenly distribute the sending of requests.
  * **Burst** — the maximum number of requests that can be sent simultaneously, without interval pauses. The allowed burst is also returned in the response header `X-Ratelimit-Remaining`. It appears in all response statuses except for error `429`.


`X-Ratelimit-Remaining` is the number of requests that can currently be sent without pauses. The value of `X-Ratelimit-Remaining` decreases by one after each request. If `X-Ratelimit-Remaining` is `0` and you make the next request without a delay, you will receive a `429` error in response. The value of `X-Ratelimit-Remaining` is restored over time.
[Marketplace](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) category, a request with a `409` error will count as 5 requests with other statuses. In such cases, the value of `X-Ratelimit-Remaining` will decrease by 5 units immediately. 
If you exceed the request rate limit, you will receive a `429` error. In this case, you need to wait a short period before making the next request. To determine how long you need to wait, use the headers from the `429` response:
  * `X-Ratelimit-Retry` — the number of seconds after which you can retry the request. If you attempt it earlier, you will continue to receive a `429` error.
  * `X-Ratelimit-Limit` — the maximum allowable burst of requests, which will be replenished after `X-Ratelimit-Reset` seconds.
  * `X-Ratelimit-Reset` — the number of seconds after which the allowable burst of requests will be restored to the maximum value specified in `X-Ratelimit-Limit`.


Response example:
```
HTTP/1.1 429 Too Many Requests
...
X-Ratelimit-Reset: 29
X-Ratelimit-Retry: 2
...
X-Ratelimit-Limit: 10

```

#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization)Authorization
You need API token to authenticate requests. It is valid for 180 days after creation. Add the token to the `Authorization` request header.
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token)How to create a token
  1. Go to your seller account, click the profile name and select [Settings → API Integrations](https://seller.wildberries.ru/api-integrations).
  2. If necessary, select the option:
     * **Test scope (Sandbox)** : the token can only be used in a test scope (sandbox).
     * **Read only** : You can't change any data using this token, it's only for reading. The token can be used with real data and in the test scope (sandbox).
  3. Choose the API categories for this token.

Category | Methods  
---|---  
Content |  [Categories, Subjects and Characteristics](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Categories-Subjects-and-Characteristics)  
[Creating Product Cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Creating-Product-Cards)  
[Product Cards](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Product-Cards)  
[Media-Files](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Media-Files)  
[Tags](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Tags)  
Analytics |  [Sales Funnel](https://dev.wildberries.ru/en/openapi/analytics#tag/Sales-Funnel)  
[Search Queries](https://dev.wildberries.ru/en/openapi/analytics#tag/Search-Queries)  
[Stocks Report](https://dev.wildberries.ru/en/openapi/analytics#tag/Stocks-Report)  
[Seller Analytics CSV](https://dev.wildberries.ru/en/openapi/analytics#tag/Seller-Analytics-CSV)  
[Warehouses Remains Report](https://dev.wildberries.ru/en/openapi/reports#tag/Warehouses-Remains-Report)  
[Report on Products with Mandatory Labeling](https://dev.wildberries.ru/en/openapi/reports#tag/Report-on-Products-with-Mandatory-Labeling)  
[Retention Reports](https://dev.wildberries.ru/en/openapi/reports#tag/Retention-Reports)  
[Paid Reception](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Reception)  
[Paid Storage](https://dev.wildberries.ru/en/openapi/reports#tag/Paid-Storage)  
[Sales by Regions](https://dev.wildberries.ru/en/openapi/reports#tag/Sales-by-Regions)  
[Share of Brand in Sales](https://dev.wildberries.ru/en/openapi/reports#tag/Share-of-Brand-in-Sales)  
[Hidden Products](https://dev.wildberries.ru/en/openapi/reports#tag/Hidden-Products)  
[Goods Return Report](https://dev.wildberries.ru/en/openapi/reports#tag/Goods-Return-Report)  
Prices and Discounts |  [Prices and Discounts](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Prices-and-Discounts)  
[Promotions Calendar](https://dev.wildberries.ru/en/openapi/promotion#tag/Promotions-Calendar)  
Marketplace |  [FBS Orders](https://dev.wildberries.ru/en/openapi/orders-fbs)  
[Seller Warehouses](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Seller-Warehouses)  
[Inventory](https://dev.wildberries.ru/en/openapi/work-with-products#tag/Inventory)  
[DBS Orders](https://dev.wildberries.ru/en/openapi/orders-dbs)  
[In-Store Pickup](https://dev.wildberries.ru/en/openapi/in-store-pickup)  
Statistics |  [Product Reports](https://dev.wildberries.ru/en/openapi/reports#tag/Product-Reports)  
[Financial Reports](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Financial-Reports)  
Promotion |  [Campaigns](https://dev.wildberries.ru/en/openapi/promotion#tag/Campaigns)  
[Campaigns Creation](https://dev.wildberries.ru/en/openapi/promotion#tag/Campaigns-Creation)  
[Campaigns Management](https://dev.wildberries.ru/en/openapi/promotion#tag/Campaigns-Management)  
[Campaign Parameters](https://dev.wildberries.ru/en/openapi/promotion#tag/Campaign-Parameters)  
[Finance](https://dev.wildberries.ru/en/openapi/promotion#tag/Finance)  
[Media](https://dev.wildberries.ru/en/openapi/promotion#tag/Media)  
[Statistics](https://dev.wildberries.ru/en/openapi/promotion#tag/Statistics)  
Feedbacks and Questions |  [Questions](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions)  
[Feedbacks](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks)  
[Response Templates](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates)  
Buyers Chat | [Buyers Chat](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat)  
Supplies | [FBW Supplies](https://dev.wildberries.ru/en/openapi/orders-fbw#tag/FBW-Supplies)  
Buyers Returns | [Buyers Returns](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Returns)  
Documents | [Documents](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents)  
Finance | [Balance](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Balance)  
  1. Click **Create a token**.
  2. Copy and save the token in some safe place. Later you can't view it in your seller account. If you lost your token, create a new one.


#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/About-the-token)About the token
The token is a JWT according to [decode it](https://dev.wildberries.ru/en/jwt).
**Public token fields**
Fields that are not in the table are service fields and can be deleted.
**Field** | **Type** | **Description**  
---|---|---  
**id** | UUIDv4 | Unique token ID  
**s** | uint | Token properties bitmask  
**sid** | UUIDv4 | Wildberries seller ID  
**exp** | uint | Token lifetime, complies with   
**t** | boolean | Test scope (sandbox)  
**`s`field**
The `s` field is a bitmask, an integer, each bit of which means the presence or absence of some option.
  
  
**Bit values**
**Bit position** | **Property (if bit is 1)**  
---|---  
1 | Access to **Content**  
2 | Access to **Analytics**  
3 | Access to **Prices and discounts**  
4 | Access to **Marketplace**  
5 | Access to **Statistics**  
6 | Access to **Promotion**  
7 | Access to **Feedbacks and Questions**  
9 | Access to **Buyers chat**  
10 | Access to **Supplies**  
11 | Access to **Buyers returns**  
12 | Access to **Documents**  
13 | Access to **Finance**  
30 | Read only token  
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/Token-decode)Token decode
Token decoding will allow to check if the token is valid and which categories of API methods are available. You can decode the token on the [separate page](https://dev.wildberries.ru/en/jwt).
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/WB-API-Connection-Check)WB API Connection Check
##  [](https://dev.wildberries.ru/en/openapi/api-information#tag/WB-API-Connection-Check/paths/~1ping/get)Connection Check /ping
gethttps://common-api.wildberries.ru/ping
https://common-api.wildberries.ru/ping
Method description
Checks:
  1. Whether the request successfully reaches the WB API.
  2. The validity of the authorization token and request URL.
  3. Whether the token category matches the service.


Each service has its own version of the method depending on the domain:
Category | Request URL  
---|---  
Content |  `https://content-api.wildberries.ru/ping`  
`https://content-api-sandbox.wildberries.ru/ping`  
Analytics | `https://seller-analytics-api.wildberries.ru/ping`  
Prices and Discounts |  `https://discounts-prices-api.wildberries.ru/ping`  
`https://discounts-prices-api-sandbox.wildberries.ru/ping`  
Marketplace | `https://marketplace-api.wildberries.ru/ping`  
Statistics |  `https://statistics-api.wildberries.ru/ping`  
`https://statistics-api-sandbox.wildberries.ru/ping`  
Promotion |  `https://advert-api.wildberries.ru/ping`  
`https://advert-api-sandbox.wildberries.ru/ping`  
Feedbacks and Questions |  `https://feedbacks-api.wildberries.ru/ping`  
`https://feedbacks-api-sandbox.wildberries.ru/ping`  
Buyers Chat | `https://buyer-chat-api.wildberries.ru/ping`  
Supplies | `https://supplies-api.wildberries.ru/ping`  
Buyers Returns | `https://returns-api.wildberries.ru/ping`  
Documents | `https://documents-api.wildberries.ru/ping`  
Finance | `https://finance-api.wildberries.ru/ping`  
Tariffs, News, Seller Information | `https://common-api.wildberries.ru/ping`  
[seconds](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits). If you try to use this method programmatically, the method will be temporarily blocked. The rate limit applies individually to each instance of the method on each host 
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
`{
 
  *  "TS": "2024-08-16T11:19:05+03:00", 
 
  *  "Status": "OK" 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/News-API)News API
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) that doesn't have the **Test Scope** option selected. 
##  [](https://dev.wildberries.ru/en/openapi/api-information#tag/News-API/paths/~1api~1communications~1v2~1news/get)Getting seller portal news /api/communications/v2/news
gethttps://common-api.wildberries.ru/api/communications/v2/news
https://common-api.wildberries.ru/api/communications/v2/news
Method description
The method allows getting news from the seller portal.   
To receive a successful response, one of the parameters `from` or `fromID` must be specified.   
You can get up to 100 news items per request.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
from |  string <date> Example: from=2025-02-06 Date from which to get news  
---|---  
fromID |  integer <uint64> Example: fromID=7369 The news ID, starting from which — including it — you need to get the list of news  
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
  * 401
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
  *  "data": [ 
    *  { 
      *  "content": "Теперь в кампаниях ВБ.Медиа вы можете размещать баннеры для пользователей, которые взаимодействовали\nс товарами из определённой категории: покупали, искали, добавляли в корзину и избранное. Также можно\nвыбрать период, за который хотите учитывать эти действия.Например, вы продаёте обувь. Рекламу можно\nпоказать людям, которые добавляли в корзину или избранное товары из этой категории за последние 14\nдней. Возможно, пользователи, которые попадают под этот критерий, уже совершили покупку. Поэтому вы\nможете уточнить настройки показа: добавить параметр «Не покупал товар из категории „Обувь“ в последние\n14 дней». Так вероятность того, что ваш баннер приведёт к покупке, будет выше.Чтобы запустить рекламу,\nсоздайте в кабинете ВБ.Медиа кампанию «По показам» и на шаге 4 включите «Поведенческие параметры».\nЭти параметры можно комбинировать с таргетированием по предполагаемым интересам, полу, возрасту и\nрегиону.Подробнее о том, как настроить таргетинг, — в инструкции «По показам».Запустить рекламу на\nWildberries\n", 
 
      *  "date": "2025-02-05T14:10:35+03:00", 
 
      *  "header": "Новые настройки кампаний в ВБ.Медиа: таргетируйте рекламу в зависимости от того, как аудитория\nиспользует сервисы Wildberries\n", 
 
      *  "id": 7369, 
 
      *  "types": [
        *  { 
          *  "id": 4, 
 
          *  "name": "Маркетинг" 
  } 
 ] 
  },
 
    *  { 
      *  "content": "Добавили получение отчётов по текстам поисковых запросов в формате CSV. В описания методов «Создать\nотчёт» и «Получить отчёт» добавили описания и примеры моделей: • запросов — SearchReportTextReq, •\nуспешных ответов (статус-код 200) — SearchReportTextRes.В ответ метода «Поисковые запросы по товару»\nдобавили 8 полей и структуры price и medianPosition. Узнать больше можно в Журнале изменений.Эти методы\nдоступны только с подпиской «Джем»\n", 
 
      *  "date": "2025-02-06T18:14:58+03:00", 
 
      *  "header": "Изменения в API «Аналитики и данных»", 
 
      *  "id": 7373, 
 
      *  "types": [ 
        *  { 
          *  "id": 8, 
 
          *  "name": "API" 
  },
 
        *  { 
          *  "id": 41, 
 
          *  "name": "Аналитика продавца" 
  } 
  ] 
  } 
  ] 

 }`
#  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Seller-Information)Seller Information
##  [](https://dev.wildberries.ru/en/openapi/api-information#tag/Seller-Information/paths/~1api~1v1~1seller-info/get)Get seller information /api/v1/seller-info
gethttps://common-api.wildberries.ru/api/v1/seller-info
https://common-api.wildberries.ru/api/v1/seller-info
Method description
This method allows you to obtain the seller's name and account ID.   
You can use any token in request, as long as the **Test Environment** option is not selected.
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
`{
 
  *  "name": "ИП Кружинин В. Р.", 
 
  *  "sid": "e8923014-e233-47q8-898e-3cc86d67ea61", 
 
  *  "tradeMark": "Flax Store" 
 
 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
