---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting
crawled_at: 2025-10-01T11:31:39.968979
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
  * Documents and Accounting
    * Balance
    * Financial Reports
    * Documents
  * Wildberries Digital


  * Documents and Accounting
  * Balance
    * getGet seller's balance/api/v1/account/balance
  * Financial Reports
    * getRealization sales report/api/v5/supplier/reportDetailByPeriod
  * Documents
    * getDocuments categories/api/v1/documents/categories
    * getDocuments list/api/v1/documents/list
    * getGet document/api/v1/documents/download
    * postGet documents/api/v1/documents/download/all


# Documents and Accounting (finances)
View seller's [documents](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents), [balance](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Balance) and [financial reports](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Financial-Reports)
#  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents-and-Accounting)Documents and Accounting
View seller's [documents](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents), [balance](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Balance) and [financial reports](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Financial-Reports)
#  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Balance)Balance
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Finance** category 
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Balance/paths/~1api~1v1~1account~1balance/get)Get seller's balance /api/v1/account/balance
gethttps://finance-api.wildberries.ru/api/v1/account/balance
https://finance-api.wildberries.ru/api/v1/account/balance
Method description
Balance widget data on [the main page](https://seller.wildberries.ru) of the sellers portal.   
  

[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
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
 
  *  "currency": "RUB", 
 
  *  "current": 10196.21, 
 
  *  "for_withdraw": 6395.8 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Financial-Reports)Financial Reports
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Statistics** category 
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Financial-Reports/paths/~1api~1v5~1supplier~1reportDetailByPeriod/get)Realization sales report /api/v5/supplier/reportDetailByPeriod
gethttps://statistics-api.wildberries.ru/api/v5/supplier/reportDetailByPeriod
https://statistics-api.wildberries.ru/api/v5/supplier/reportDetailByPeriod
Method description
Details to the [weekly realization reports](https://seller.wildberries.ru/suppliers-mutual-settlements).   
  
The report contains data since 29 January 2024.
[Google Sheets](https://dev.wildberries.ru/en/cases/1)
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 1 request | 1 minute | 1 request  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFromrequired |  string <RFC3339> Starting date of the report.  
Date format: RFC3339. You may send date or date with time. Time could be specified in seconds or milliseconds.  
The time stands in Moscow time zone (UTC+3).   
Examples:
  * `2019-06-20`
  * `2019-06-20T23:59:59`
  * `2019-06-20T00:00:00.12345`
  * `2017-03-25T00:00:00`

  
---|---  
limit |  integer Default: 100000 The maximum number of reponse rows returned by the method. Cannot be more than 100000.  
dateTorequired |  string <date> Report end date  
rrdid |  integer The unique ID of the report line. Required to receive the report in parts.   
Report loading must start with `rrdid = 0` and on subsequent API calls, pass the `rrd_id` value in the request from the row line received as a result of the previous call.   
Thus, to load a single report, you may need to call the API until the response returns an empty array `[]`.  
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
    *  "realizationreport_id": 1234567, 
 
    *  "date_from": "2022-10-17", 
 
    *  "date_to": "2022-10-23", 
 
    *  "create_dt": "2022-10-24", 
 
    *  "currency_name": "руб", 
 
    *  "suppliercontract_code": null, 
 
    *  "rrd_id": 1232610467, 
 
    *  "gi_id": 123456, 
 
    *  "dlv_prc": 1.8, 
 
    *  "fix_tariff_date_from": "2024-10-23", 
 
    *  "fix_tariff_date_to": "2024-11-18", 
 
    *  "subject_name": "Mini ovens", 
 
    *  "nm_id": 1234567, 
 
    *  "brand_name": "BlahBlah", 
 
    *  "sa_name": "MAB123", 
 
    *  "ts_name": "0", 
 
    *  "barcode": "1231312352310", 
 
    *  "doc_type_name": "Продажа", 
 
    *  "quantity": 1, 
 
    *  "retail_price": 1249, 
 
    *  "retail_amount": 367, 
 
    *  "sale_percent": 0, 
 
    *  "commission_percent": 24, 
 
    *  "office_name": "Коледино", 
 
    *  "supplier_oper_name": "Продажа", 
 
    *  "order_dt": "2022-10-13T00:00:00Z", 
 
    *  "sale_dt": "2022-10-20T00:00:00Z", 
 
    *  "rr_dt": "2022-10-20", 
 
    *  "shk_id": 1239159661, 
 
    *  "retail_price_withdisc_rub": 399.68, 
 
    *  "delivery_amount": 0, 
 
    *  "return_amount": 0, 
 
    *  "delivery_rub": 0, 
 
    *  "gi_box_type_name": "Монопаллета", 
 
    *  "product_discount_for_report": 0, 
 
    *  "supplier_promo": 0, 
 
    *  "ppvz_spp_prc": 25.31, 
 
    *  "ppvz_kvw_prc_base": 24.15, 
 
    *  "ppvz_kvw_prc": 1.81, 
 
    *  "sup_rating_prc_up": 0, 
 
    *  "is_kgvp_v2": 0, 
 
    *  "ppvz_sales_commission": 23.74, 
 
    *  "ppvz_for_pay": 376.99, 
 
    *  "ppvz_reward": 0, 
 
    *  "acquiring_fee": 14.89, 
 
    *  "acquiring_percent": 4.06, 
 
    *  "payment_processing": "Комиссия за организацию платежа с НДС", 
 
    *  "acquiring_bank": "Тинькофф", 
 
    *  "ppvz_vw": 22.25, 
 
    *  "ppvz_vw_nds": 4.45, 
 
    *  "ppvz_office_name": "Пункт самовывоза (ПВЗ)", 
 
    *  "ppvz_office_id": 105383, 
 
    *  "ppvz_supplier_id": 186465, 
 
    *  "ppvz_supplier_name": "ИП Жасмин", 
 
    *  "ppvz_inn": "010101010101", 
 
    *  "declaration_number": "", 
 
    *  "bonus_type_name": "Штраф МП. Невыполненный заказ (отмена клиентом после недовоза)", 
 
    *  "sticker_id": "1964038895", 
 
    *  "site_country": "RU", 
 
    *  "srv_dbs": true, 
 
    *  "penalty": 231.35, 
 
    *  "additional_payment": 0, 
 
    *  "rebill_logistic_cost": 1.349, 
 
    *  "rebill_logistic_org": "ИП Иванов Иван Иванович(123456789012)", 
 
    *  "storage_fee": 12647.29, 
 
    *  "deduction": 6354, 
 
    *  "acceptance": 865, 
 
    *  "assembly_id": 2816993144, 
 
    *  "kiz": "0102900000376311210G2CIS?ehge)S\u001d91002A\u001d92F9Qof4FDo/31Icm14kmtuVYQzLypxm3HWkC1vQ/+pVVjm1dNAth1laFMoAGn7yEMWlTjxIe7lQnJqZ7TRZhlHQ==", 
 
    *  "srid": "0f1c3999172603062979867564654dac5b702849", 
 
    *  "report_type": 1, 
 
    *  "is_legal_entity": false, 
 
    *  "trbx_id": "WB-TRBX-1234567", 
 
    *  "installment_cofinancing_amount": 0, 
 
    *  "wibes_wb_discount_percent": 1, 
 
    *  "cashback_amount": 0, 
 
    *  "cashback_discount": 0, 
 
    *  "order_uid": "id375f16c4bec295d9995393af803ff7b", 
 
    *  "cashback_commission_change": 0 
  } 

 ]`
#  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents)Documents
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Documents** category 
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents/paths/~1api~1v1~1documents~1categories/get)Documents categories /api/v1/documents/categories
gethttps://documents-api.wildberries.ru/api/v1/documents/categories
https://documents-api.wildberries.ru/api/v1/documents/categories
Method description
Returns documents categories
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Default: "en" Example: locale=ru `title` field language:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

  
---|---  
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
  *  "data": {
    *  "categories": [
      *  { 
        *  "name": "redeem-notification", 
 
        *  "title": "Уведомление о выкупе" 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents/paths/~1api~1v1~1documents~1list/get)Documents list /api/v1/documents/list
gethttps://documents-api.wildberries.ru/api/v1/documents/list
https://documents-api.wildberries.ru/api/v1/documents/list
Method description
Returns seller's documents list
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
locale |  string Default: "en" Example: locale=ru `category` field language:
  * `ru` — Russian
  * `en` — English
  * `zh` — Chinese

  
---|---  
beginTime |  string <date> Example: beginTime=2024-07-09 Period start. Only with `endTime`  
endTime |  string <date> Example: endTime=2024-07-15 Period end. Only with `beginTime`  
sort |  string Default: "date" Enum: "date" "category" Example: sort=category Sorting:
  * `date` — by the document creation date
  * `category` — by category (only when `locale=ru`)

Only with `order`  
order |  string Default: "desc" Enum: "desc" "asc" Example: order=asc Data order:
  * `desc` — descending
  * `asc` — ascending

Only with `sort`  
category |  string Example: category=redeem-notification [Document category](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents/paths/~1api~1v1~1documents~1categories/get) ID from the `name` field  
serviceName |  string Example: serviceName=redeem-notification-44841941 Unique document ID  
limit |  integer <= 50 Default: 50 Example: limit=10 The maximum number of response rows  
offset |  integer Default: 0 Example: offset=90 From which row to start outputting data  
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
    *  "documents": [
      *  { 
        *  "serviceName": "redeem-notification-44841941", 
 
        *  "name": "redeem-notification", 
 
        *  "category": "Уведомление о выкупе", 
 
        *  "extensions": [
          * "zip"
 ], 
 
        *  "creationTime": "2023-10-03T00:18:06.879Z", 
 
        *  "viewed": false 
  } 
 ] 
 } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents/paths/~1api~1v1~1documents~1download/get)Get document /api/v1/documents/download
gethttps://documents-api.wildberries.ru/api/v1/documents/download
https://documents-api.wildberries.ru/api/v1/documents/download
Method description
Returns one document
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 1 request | 10 seconds | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
serviceNamerequired |  string Example: serviceName=redeem-notification-44841941 Unique document ID  
---|---  
extensionrequired |  string Example: extension=zip Document format  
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
    *  "fileName": "Notice of redemption 44841941.zip", 
 
    *  "extension": "zip", 
 
    *  "document": "UEsDBBQACAgIAAAAAAAAAAAAAAAAAAAAAABHAAAA0KPQstC10LTQvtC80LvQtdC90LjQtSDQviDQstGL0LrRg9C/0LUg4oSWNDQ4NDE5NDEg0L7RgiAyNS4wOS4yMDIzLnhsc3jsnQk0lP3f/0dEUiRkNwmVECI7o0WS7EklxprdkH2bKVkqISRkGSlkaxRlN2TPnmzJvu/Gzmz/Uz33fY/L8/Q8zrn/x/07565zcjrn9f1cn/V6f69v53zTVCWnYATtA+0DAX/Rg0AgM5ip5l2Yg5OwKeyu+Wl3O1vbcA3YV5FDVfPej2vXKptOK1V9LjycmPDG72uW4vcG9xdsOI1V2wj86sk6+4nHJeZ92NFgC/He3gmDlccFXSyumXYUGSKK4hLLsqu5aBTspu5lqlcGB/JNlQVn1Eumj6o8ZEWPRotEVGkH9/kf457totEKj2N2P4dSZWAIaC0ajy5J+VL5fen1YOhcGMxvvUw+XOKFOHL...LSL/tC77s0GzTi2iBuHorbMpcOaw0Hmsc/gpk7ty3/cdDYRmhkRUPAIC37P94CA8oiP/fIvpPK8n9l43YARWRgH/tI6E3ntD/nfOfPyj9jxxDwn+b8/8dZqBDQPjPNSAACJgBAAD21P9s/y8AAP//UEsHCFHrudyQEwAASxQAAFBLAQIUABQACAgIAAAAAACH4v2BaSgAAGNjAABHAAAAAAAAAAAAAAAAAAAAAADQo9Cy0LXQtNC+0LzQu9C10L3QuNC1INC+INCy0YvQutGD0L/QtSDihJY0NDg0MTk0MSDQvtGCIDI1LjA5LjIwMjMueGxzeFBLAQIUABQACAgIAAAAAADTmLxwRQcAAGAPAABLAAAAAAAAAAAAAAAAAN4oAADQo9Cy0LXQtNC+0LzQu9C10L3QuNC1INC+INCy0YvQutGD0L/QtSDihJY0NDg0MTk0MSDQvtGCIDI1LjA5LjIwMjMueGxzeC5zaWdQSwECFAAUAAgACAAAAAAAUeu53JATAABLFAAACAAAAAAAAAAAAAAAAACcMAAAbWNoZC56aXBQSwUGAAAAAAMAAwAkAQAAYkQAAAAA" 
  } 

 }`
##  [](https://dev.wildberries.ru/en/openapi/financial-reports-and-accounting#tag/Documents/paths/~1api~1v1~1documents~1download~1all/post)Get documents /api/v1/documents/download/all
posthttps://documents-api.wildberries.ru/api/v1/documents/download/all
https://documents-api.wildberries.ru/api/v1/documents/download/all
Method description
Returns more than one document.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
5 minutes | 1 request | 5 minutes | 5 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
params |  Array of objects [ 1 .. 50 ] items  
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
  *  "params": [ 
    *  { 
      *  "extension": "zip", 
 
      *  "serviceName": "redeem-notification-44841941" 
  },
 
    *  { 
      *  "extension": "xlsx", 
 
      *  "serviceName": "act-income-mp-392460936" 
  } 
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
  *  "data": { 
    *  "fileName": "documents.zip", 
 
    *  "extension": "zip", 
 
    *  "document": "UEsDBBQACAgIAAAAAAAAAAAAAAAAAAAAAABHAAAA0KPQstC10LTQvtC80LvQtdC90LjQtSDQviDQstGL0LrRg9C/0LUg4oSWNDQ4NDE5NDEg0L7RgiAyNS4wOS4yMDIzLnhsc3jsnQk0lP3f/0dEUiRkNwmVECI7o0WS7EklxprdkH2bKVkqISRkGSlkaxRlN2TPnmzJvu/Gzmz/Uz33fY/L8/Q8zrn/x/07565zcjrn9f1cn/V6f69v53zTVCWnYATtA+0DAX/Rg0AgM5ip5l2Yg5OwKeyu+Wl3O1vbcA3YV5FDVfPej2vXKptOK1V9LjycmPDG72uW4vcG9xdsOI1V2wj86sk6+4nHJeZ92NFgC/He3gmDlccFXSyumXYUGSKK4hLLsqu5aBTspu5lqlcGB/JNlQVn1Eumj6o8ZEWPRotEVGkH9/kf457totEKj2N2P4dSZWAIaC0ajy5J+VL5fen1YOhcGMxvvUw+XOKFOHL...LSL/tC77s0GzTi2iBuHorbMpcOaw0Hmsc/gpk7ty3/cdDYRmhkRUPAIC37P94CA8oiP/fIvpPK8n9l43YARWRgH/tI6E3ntD/nfOfPyj9jxxDwn+b8/8dZqBDQPjPNSAACJgBAAD21P9s/y8AAP//UEsHCFHrudyQEwAASxQAAFBLAQIUABQACAgIAAAAAACH4v2BaSgAAGNjAABHAAAAAAAAAAAAAAAAAAAAAADQo9Cy0LXQtNC+0LzQu9C10L3QuNC1INC+INCy0YvQutGD0L/QtSDihJY0NDg0MTk0MSDQvtGCIDI1LjA5LjIwMjMueGxzeFBLAQIUABQACAgIAAAAAADTmLxwRQcAAGAPAABLAAAAAAAAAAAAAAAAAN4oAADQo9Cy0LXQtNC+0LzQu9C10L3QuNC1INC+INCy0YvQutGD0L/QtSDihJY0NDg0MTk0MSDQvtGCIDI1LjA5LjIwMjMueGxzeC5zaWdQSwECFAAUAAgACAAAAAAAUeu53JATAABLFAAACAAAAAAAAAAAAAAAAACcMAAAbWNoZC56aXBQSwUGAAAAAAMAAwAkAQAAYkQAAAAA" 
  } 

 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
