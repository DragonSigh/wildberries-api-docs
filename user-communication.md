---
title: Documentation — WB API
url: https://dev.wildberries.ru/en/openapi/user-communication
crawled_at: 2025-10-01T11:31:49.250625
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
    * Questions
    * Feedbacks
    * Response Templates
    * Buyers Chat
    * Buyers Returns
  * Pricing Plans
  * Analytics and Data
  * Reports
  * Documents and Accounting
  * Wildberries Digital


  * Customer Communication
  * Questions
    * getUnseen feedbacks and questions/api/v1/new-feedbacks-questions
    * getUnanswered questions/api/v1/questions/count-unanswered
    * getNumber of questions/api/v1/questions/count
    * getQuestion list/api/v1/questions
    * patchWorking with questions/api/v1/questions
    * getGet the question by ID/api/v1/question
  * Feedbacks
    * getUnanswered feedbacks/api/v1/feedbacks/count-unanswered
    * getNumber of feedbacks/api/v1/feedbacks/count
    * getFeedbacks list/api/v1/feedbacks
    * getGet lists of reasons for complaints about the feedback and product issues/api/v1/supplier-valuations
    * postFile a complaint about the feedback, report a product issue/api/v1/feedbacks/actions
    * postReply to feedback/api/v1/feedbacks/answer
    * patchEdit response to feedback/api/v1/feedbacks/answer
    * postReturn product by feedback ID/api/v1/feedbacks/order/return
    * getGet the feedback by ID/api/v1/feedback
    * getList of archived feedbacks/api/v1/feedbacks/archive
  * Response Templates
    * getGet response templates/api/v1/templates
    * postCreate a template/api/v1/templates
    * patchEdit template/api/v1/templates
    * delDelete the template/api/v1/templates
  * Buyers Chat
    * getChat list/api/v1/seller/chats
    * getChat events/api/v1/seller/events
    * postSend message/api/v1/seller/message
    * getGet file from the message/api/v1/seller/download/{id}
  * Buyers Returns
    * getBuyers return applications/api/v1/claims
    * patchAnswer buyers application/api/v1/claim


# Customer Communication (communication)
Management of customer inquiries and feedbacks, response templates, chats, and returns processing
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Customer-Communication)Customer Communication
Management of customer inquiries and feedbacks, response templates, chats, and returns processing
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions)Questions
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Feedbacks and Questions** category 
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1new-feedbacks-questions/get)Unseen feedbacks and questions /api/v1/new-feedbacks-questions
gethttps://feedbacks-api.wildberries.ru/api/v1/new-feedbacks-questions
https://feedbacks-api.wildberries.ru/api/v1/new-feedbacks-questions
Method description
The method displays information about the seller's unseen feedbacks and questions
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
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
    *  "hasNewQuestions": true, 
 
    *  "hasNewFeedbacks": false 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1questions~1count-unanswered/get)Unanswered questions /api/v1/questions/count-unanswered
gethttps://feedbacks-api.wildberries.ru/api/v1/questions/count-unanswered
https://feedbacks-api.wildberries.ru/api/v1/questions/count-unanswered
Method description
The method allows you to get the number of unanswered questions for today and for all time
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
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
    *  "countUnanswered": 24, 
 
    *  "countUnansweredToday": 0 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1questions~1count/get)Number of questions /api/v1/questions/count
gethttps://feedbacks-api.wildberries.ru/api/v1/questions/count
https://feedbacks-api.wildberries.ru/api/v1/questions/count
Method description
The method allows to get the number of questions for requested period
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFrom |  integer Example: dateFrom=1688465092 The start date of the period in Unix timestamp format  
---|---  
dateTo |  integer Example: dateTo=1688465092 The end date of the period in Unix timestamp format  
isAnswered |  boolean Example: isAnswered=false If the question was answered:
  * `true` — yes, by default
  * `false` — no

  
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
 
  *  "data": 77, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1questions/get)Question list /api/v1/questions
gethttps://feedbacks-api.wildberries.ru/api/v1/questions
https://feedbacks-api.wildberries.ru/api/v1/questions
Method description
The method allows you to get a list of questions by the specified parameters with pagination and sorting.  
It is possible to get a maximum of 10,000 questions per query
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
isAnsweredrequired |  boolean The question is answered:
  * `true` — yes, by default
  * `false` — no

  
---|---  
nmId |  integer WB article  
takerequired |  integer Number of requested questions (the maximum possible value for the parameter is 10,000, and the total amount of `take` and `skip` parameters must not exceed 10,000)  
skiprequired |  integer Number of questions to skip (maximum possible value for the parameter is 10,000, and the total amount of `take` and `skip` parameters must not exceed 10,000)  
order |  string Sorting questions by date (`dateAsc`/`dateDesc`)  
dateFrom |  integer Example: dateFrom=1688465092 The start date of the period in Unix timestamp format  
dateTo |  integer Example: dateTo=1688465092 The end date of the period in Unix timestamp format  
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
    *  "countUnanswered": 24, 
 
    *  "countArchive": 508, 
 
    *  "questions": [
      *  { 
        *  "id": "2ncBtX4B9I0UHoornoqG", 
 
        *  "text": "Question text", 
 
        *  "createdDate": "2022-02-01T11:18:08.769513469Z", 
 
        *  "state": "suppliersPortalSynch", 
 
        *  "answer": null, 
 
        *  "productDetails": { 
          *  "imtId": 11157265, 
 
          *  "nmId": 14917842, 
 
          *  "productName": "Coffee", 
 
          *  "supplierArticle": "123401", 
 
          *  "supplierName": " ГП Реклама и услуги", 
 
          *  "brandName": "Nescafe" 
  }, 
 
        *  "wasViewed": false, 
 
        *  "isWarned": false 
  } 
 ] 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1questions/patch)Working with questions /api/v1/questions
patchhttps://feedbacks-api.wildberries.ru/api/v1/questions
https://feedbacks-api.wildberries.ru/api/v1/questions
Method description
Depending on the request body, you can:
  * View question.
  * Reject question.
  * Answer question or edit the answer.


It is possible to edit a response to a question within 2 months (60 days), after the response has been submitted and only once.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
One of
objectobject
idrequired |  string Question ID  
---|---  
wasViewedrequired |  boolean If the question was viewed  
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
Example
ViewQuestion RejectQuestion AnswerQuestionOrEditAnswerViewQuestion
View question
Copy
`{
 
  *  "id": "n5um6IUBQOOSTxXoo0gV", 
 
  *  "wasViewed": true 
 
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
`{
 
  *  "data": null, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Questions/paths/~1api~1v1~1question/get)Get the question by ID /api/v1/question
gethttps://feedbacks-api.wildberries.ru/api/v1/question
https://feedbacks-api.wildberries.ru/api/v1/question
Method description
The method allows you to get a question by its ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
idrequired |  string Example: id=ljAVapEBL38RyMdRln61 Question ID  
---|---  
### Responses
**200 **
Success
**401 **
Unauthorized
**403 **
Access denied
**422 **
Error processing request parameters
**429 **
Too many requests
### Response samples
  * 200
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
    *  "id": "TfWOp5QBfEYrrd0AMJau", 
 
    *  "text": "Хороший карандаш? Когда еще поставите?", 
 
    *  "createdDate": "2025-01-27T11:38:21.202143857Z", 
 
    *  "state": "wbRu", 
 
    *  "answer": { 
      *  "text": "На следующей неделе", 
 
      *  "editable": true, 
 
      *  "createDate": "2025-07-28T08:24:37.187113704Z" 
  }, 
 
    *  "productDetails": { 
      *  "imtId": 202306781, 
 
      *  "nmId": 224747484, 
 
      *  "productName": "Карандаш с ластиком", 
 
      *  "supplierArticle": "12113156uw", 
 
      *  "supplierName": "", 
 
      *  "brandName": "Maped", 
 
      *  "size": "" 
  }, 
 
    *  "wasViewed": true, 
 
    *  "isWarned": false 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks)Feedbacks
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Feedbacks and Questions** category 
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1count-unanswered/get)Unanswered feedbacks /api/v1/feedbacks/count-unanswered
gethttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/count-unanswered
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/count-unanswered
Method description
The method allows you to get the number of unanswered feedbacks for today, for all time and get an estimate of all feedbacks
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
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
    *  "countUnanswered": 1, 
 
    *  "countUnansweredToday": 0, 
 
    *  "valuation": "4.7" 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1count/get)Number of feedbacks /api/v1/feedbacks/count
gethttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/count
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/count
Method description
The method allows to get the number of feedbacks
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
dateFrom |  integer Example: dateFrom=1688465092 The start date of the period in Unix timestamp format  
---|---  
dateTo |  integer Example: dateTo=1688465092 The end date of the period in Unix timestamp format  
isAnswered |  boolean Example: isAnswered=false If the feedback was answered:
  * `true` — yes, by default
  * `false` — no

  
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
 
  *  "data": 724583, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks/get)Feedbacks list /api/v1/feedbacks
gethttps://feedbacks-api.wildberries.ru/api/v1/feedbacks
https://feedbacks-api.wildberries.ru/api/v1/feedbacks
Method description
The method allows you to get a list of feedbacks by the specified parameters with pagination and sorting
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
isAnsweredrequired |  boolean Example: isAnswered=false If the feedback was answered:
  * `true` — yes, by default
  * `false` — no

  
---|---  
nmId |  integer Example: nmId=5870243 WB article  
takerequired |  integer Example: take=1 Number of feedbacks (max. 5 000)  
skiprequired |  integer Example: skip=0 Number of feedbacks for skip (max. 199990)  
order |  string Enum: "dateAsc" "dateDesc" Sorting of feedbacks by date (dateAsc/dateDesc)  
dateFrom |  integer Example: dateFrom=1688465092 The start date of the period in Unix timestamp format  
dateTo |  integer Example: dateTo=1688465092 The end date of the period in Unix timestamp format  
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
    *  "countUnanswered": 52, 
 
    *  "countArchive": 1000, 
 
    *  "feedbacks": [
      *  { 
        *  "id": "YX52RZEBhH9mrcYdEJuD", 
 
        *  "text": "Спасибо, всё подошло", 
 
        *  "pros": "Удобный", 
 
        *  "cons": "Нет", 
 
        *  "productValuation": 5, 
 
        *  "createdDate": "2024-09-26T10:20:48+03:00", 
 
        *  "answer": { 
          *  "text": "Пожалуйста. Ждём вас снова!", 
 
          *  "state": "wbRu", 
 
          *  "editable": false 
  }, 
 
        *  "state": "wbRu", 
 
        *  "productDetails": { 
          *  "imtId": 123456789, 
 
          *  "nmId": 987654321, 
 
          *  "productName": "ВАЗ", 
 
          *  "supplierArticle": "DP02/черный", 
 
          *  "supplierName": "ГП Реклама и услуги", 
 
          *  "brandName": "Бест Трикотаж", 
 
          *  "size": "0" 
  }, 
 
        *  "video": { 
          *  "previewImage": "", 
 
          *  "link": "", 
 
          *  "durationSec": 10 
  }, 
 
        *  "wasViewed": true, 
 
        *  "photoLinks": [ 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  },
 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  },
 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  } 
  ], 
 
        *  "userName": "Николай", 
 
        *  "matchingSize": "ok", 
 
        *  "isAbleSupplierFeedbackValuation": false, 
 
        *  "supplierFeedbackValuation": 1, 
 
        *  "isAbleSupplierProductValuation": false, 
 
        *  "supplierProductValuation": 2, 
 
        *  "isAbleReturnProductOrders": false, 
 
        *  "returnProductOrdersDate": "2024-08-20T16:39:49Z", 
 
        *  "bables": [
          * "цена"
 ], 
 
        *  "lastOrderShkId": 123456789, 
 
        *  "lastOrderCreatedAt": "2024-08-12T10:20:48+03:00", 
 
        *  "color": "colorless", 
 
        *  "subjectId": 219, 
 
        *  "subjectName": "Футболки-поло", 
 
        *  "parentFeedbackId": null, 
 
        *  "childFeedbackId": "bIjTCZDvJni7NGnLbUlf" 
  } 
 ] 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1supplier-valuations/get)Get lists of reasons for complaints about the feedback and product issues /api/v1/supplier-valuations
gethttps://feedbacks-api.wildberries.ru/api/v1/supplier-valuations
https://feedbacks-api.wildberries.ru/api/v1/supplier-valuations
Method description
Returns lists of reasons for [complaints and product issues](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1actions/post)
The lists of complaint reasons on the [seller portal](https://seller.wildberries.ru/feedbacks/feedbacks-tab/not-answered) and in the API are different. It is not possible to submit a complaint via the API using a reason from the seller portal.   


If a complaint is submitted via the seller portal (for example, `13` — Spam in the text), the reason specified on the portal (`13` — Spam in the text) will be displayed in the responses of the methods for [getting the feedback by ID](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedback/get), [feedbacks list](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks/get) and [the list of archived feedbacks](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1archive/get). If a complaint is submitted via the API (for example, with reason `3` — Spam), the reason passed via the API will be displayed in the responses of the same methods, while the corresponding reason from the seller portal list (`13` — Spam in the text) will be displayed on the seller portal.
Comparing of complaint reasons in the API and on the seller portal:
Reasons in the API | Reasons on the seller portal | Description  
---|---|---  
`1` | `11` | Feedback does not apply to product  
`2` | `12` | Feedback written by competitors  
`3` | `13` | • **API** — Spam   
• **Seller portal** — Spam advertisement in the text  
`4` | `15` | • **API** — Obscene content in photos  
• **Seller portal** — Inappropriate content in photo or video  
`5` | `16` | Obscene text  
`6` | `17` | • **API** — The photo has nothing to do with the product   
• **Seller portal** — Photo or video is not related to the product  
`7` | `18` | Feedback with political context  
No equivalent in the API | `14` | Spam advertisement in photo or video  
No equivalent in the API | `19` | Other  
No equivalent in the API | `20` | Threats, insults  
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### header Parameters
X-Locale |  string Example: ru Choose the language for the response fields values (`ru` - Russian, `en` - English, `zh` - Chinese)  
---|---  
### Responses
**200 **
Lists of reasons for complaints and product issues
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
    *  "feedbackValuations": { 
      *  "1": "Отзыв не относится к товару", 
 
      *  "2": "Отзыв оставили конкуренты", 
 
      *  "3": "Спам", 
 
      *  "4": "Нецензурное содержимое в фото", 
 
      *  "5": "Нецензурная лексика", 
 
      *  "6": "Фото не имеет отношения к товару", 
 
      *  "7": "Отзыв с политическим контекстом", 
 
      *  "11": "Отзыв не относится к товару", 
 
      *  "12": "Отзыв оставили конкуренты", 
 
      *  "13": "Спам-реклама в тексте", 
 
      *  "14": "Спам-реклама на фото или видео", 
 
      *  "15": "Нецензурное содержимое в фото или видео", 
 
      *  "16": "Нецензурная лексика", 
 
      *  "17": "Фото или видео не имеет отношения к товару", 
 
      *  "18": "Отзыв с политическим контекстом", 
 
      *  "19": "Другое", 
 
      *  "20": "Угрозы, оскорбления" 
  }, 
 
    *  "productValuations": { 
      *  "1": "Повредили при доставке", 
 
      *  "2": "Товар подменили", 
 
      *  "3": "Случайно отправил не тот товар и хочу его вернуть", 
 
      *  "4": "Товар вернули после эксплуатации" 
  } 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1actions/post)File a complaint about the feedback, report a product issue /api/v1/feedbacks/actions
posthttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/actions
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/actions
Method description
Allows submitting a complaint about the feedback and/or reporting a product issue from the feedback.   
There is no validation by `feedback ID`: if an incorrect value is provided in the request, you will not receive an error.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
idrequired |  string [Feedback](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks/get) ID  
---|---  
supplierFeedbackValuation |  integer Reason for feedback complaint   
Available reasons are listed in the table mapping the reasons for complaints in the API and on the seller portal, in the column **Reasons in the API**. You can find the table in the description of the method for [getting lists of reasons for complaints and product issues](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1supplier-valuations/get).  
supplierProductValuation |  integer Description of the product problem   
Can be obtained from the `productValuations` field, a method for [getting lists of product issues and reasons for complaint about the feedback](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1supplier-valuations/get)  
### Responses
**204 **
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
`{
 
  *  "id": "J2FMRjUj6hwvwCElqssz", 
 
  *  "supplierFeedbackValuation": 1, 
 
  *  "supplierProductValuation": 1 
 
 }`
### Response samples
  * 400
  * 401
  * 429


Content type
application/json
Example
contentTypeHeaderNotSpecified incorrectContentTypeHeader incorrectContentTypecontentTypeHeaderNotSpecified
Content-Type header not specified
Copy
`{
 
  *  "title": "bad request", 
 
  *  "requestId": "e6c4100223db8bf5818b2e5f12705891", 
 
  *  "origin": "fbapi", 
 
  *  "detail": "content-type header not specified" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1answer/post)Reply to feedback /api/v1/feedbacks/answer
posthttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/answer
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/answer
Method description
Allows you to respond to the feedback.   
There is no validation by `feedback ID`: if an incorrect value is provided in the request, you will not receive an error.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
idrequired |  string Feedback ID  
---|---  
textrequired |  string [ 2 .. 5000 ] Reply text  
### Responses
**204 **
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
`{
 
  *  "id": "J2FMRjUj6hwvwCElqssz", 
 
  *  "text": "Спасибо за Ваш отзыв!" 
 
 }`
### Response samples
  * 400
  * 401
  * 429


Content type
application/json
Example
contentTypeHeaderNotSpecified incorrectContentTypeHeader incorrectContentType invalidJsonSyntaxcontentTypeHeaderNotSpecified
Content-Type header not specified
Copy
`{
 
  *  "title": "bad request", 
 
  *  "requestId": "e6c4100223db8bf5818b2e5f12705891", 
 
  *  "origin": "fbapi", 
 
  *  "detail": "content-type header not specified" 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1answer/patch)Edit response to feedback /api/v1/feedbacks/answer
patchhttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/answer
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/answer
Method description
Allows you to edit an already sent response to the feedback.   
You can edit the response only once within 60 days.   
There is no validation by `feedback ID`: if an incorrect value is provided in the request, you will not receive an error.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
idrequired |  string Feedback ID  
---|---  
textrequired |  string [ 2 .. 5000 ] Reply text  
### Responses
**204 **
Success
**401 **
Unauthorized
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "id": "J2FMRjUj6hwvwCElqssz", 
 
  *  "text": "Спасибо за Ваш отзыв, он очень важен для нас!" 
 
 }`
### Response samples
  * 401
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
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1order~1return/post)Return product by feedback ID /api/v1/feedbacks/order/return
posthttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/order/return
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/order/return
Method description
The method allows requesting a return for a product for which a feedback has been left.   
Return is available for feedbacks with `"isAbleReturnProductOrders": true`
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
feedbackId |  string Feedback ID  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
**401 **
Unauthorized
**422 **
Error processing request parameters
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "feedbackId": "absdfgerrrfff1234" 

 }`
### Response samples
  * 200
  * 400
  * 401
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { }, 
 
  *  "error": true, 
 
  *  "errorText": "string", 
 
  *  "additionalErrors": [
    * "string"
 ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedback/get)Get the feedback by ID /api/v1/feedback
gethttps://feedbacks-api.wildberries.ru/api/v1/feedback
https://feedbacks-api.wildberries.ru/api/v1/feedback
Method description
The method allows you to get a feedback by its ID
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
idrequired |  string Example: id=G7Y9Y1kBAtKOitoBT_lV Feedback ID  
---|---  
### Responses
**200 **
Success
**401 **
Unauthorized
**422 **
Error processing request parameters
**429 **
Too many requests
### Response samples
  * 200
  * 401
  * 422
  * 429


Content type
application/json
Copy
ExpandCollapse
`{
 
  *  "data": { 
    *  "id": "YX52RZEBhH9mrcYdEJuD", 
 
    *  "text": "Спасибо, всё подошло", 
 
    *  "pros": "Удобный", 
 
    *  "cons": "Нет", 
 
    *  "productValuation": 5, 
 
    *  "createdDate": "2024-09-26T10:20:48+03:00", 
 
    *  "answer": { 
      *  "text": "Пожалуйста. Ждём вас снова!", 
 
      *  "state": "wbRu", 
 
      *  "editable": false 
  }, 
 
    *  "state": "wbRu", 
 
    *  "productDetails": { 
      *  "imtId": 123456789, 
 
      *  "nmId": 987654321, 
 
      *  "productName": "ВАЗ", 
 
      *  "supplierArticle": "DP02/черный", 
 
      *  "supplierName": "ГП Реклама и услуги", 
 
      *  "brandName": "Бест Трикотаж", 
 
      *  "size": "0" 
  }, 
 
    *  "video": { 
      *  "previewImage": "", 
 
      *  "link": "", 
 
      *  "durationSec": 10 
  }, 
 
    *  "wasViewed": true, 
 
    *  "photoLinks": [ 
      *  { 
        *  "fullSize": "", 
 
        *  "miniSize": "" 
  },
 
      *  { 
        *  "fullSize": "", 
 
        *  "miniSize": "" 
  },
 
      *  { 
        *  "fullSize": "", 
 
        *  "miniSize": "" 
  } 
  ], 
 
    *  "userName": "Николай", 
 
    *  "matchingSize": "ok", 
 
    *  "isAbleSupplierFeedbackValuation": false, 
 
    *  "supplierFeedbackValuation": 1, 
 
    *  "isAbleSupplierProductValuation": false, 
 
    *  "supplierProductValuation": 2, 
 
    *  "isAbleReturnProductOrders": false, 
 
    *  "returnProductOrdersDate": "2024-08-20T16:39:49Z", 
 
    *  "bables": [
      * "цена"
 ], 
 
    *  "lastOrderShkId": 123456789, 
 
    *  "lastOrderCreatedAt": "2024-08-12T10:20:48+03:00", 
 
    *  "color": "colorless", 
 
    *  "subjectId": 219, 
 
    *  "subjectName": "Футболки-поло", 
 
    *  "parentFeedbackId": null, 
 
    *  "childFeedbackId": "bIjTCZDvJni7NGnLbUlf" 
  }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Feedbacks/paths/~1api~1v1~1feedbacks~1archive/get)List of archived feedbacks /api/v1/feedbacks/archive
gethttps://feedbacks-api.wildberries.ru/api/v1/feedbacks/archive
https://feedbacks-api.wildberries.ru/api/v1/feedbacks/archive
Method description
The method allows you to get a list of archived feedbacks.   
The feedback becomes archived if:
  * A response to the feedback is received.
  * No response to the feedback is received within 30 days.
  * The feedback contains no text or photos.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
nmId |  integer Example: nmId=14917842 WB article  
---|---  
takerequired |  integer Example: take=1 Number of feedbacks (max. 5 000)  
skiprequired |  integer Example: skip=0 Number of feedbacks for skip  
order |  string Enum: "dateAsc" "dateDesc" Sorting of feedbacks by date (dateAsc/dateDesc)  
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
    *  "feedbacks": [
      *  { 
        *  "id": "YX52RZEBhH9mrcYdEJuD", 
 
        *  "text": "Спасибо, всё подошло", 
 
        *  "pros": "Удобный", 
 
        *  "cons": "Нет", 
 
        *  "productValuation": 5, 
 
        *  "createdDate": "2024-09-26T10:20:48+03:00", 
 
        *  "answer": { 
          *  "text": "Пожалуйста. Ждём вас снова!", 
 
          *  "state": "wbRu", 
 
          *  "editable": false 
  }, 
 
        *  "state": "wbRu", 
 
        *  "productDetails": { 
          *  "imtId": 123456789, 
 
          *  "nmId": 987654321, 
 
          *  "productName": "ВАЗ", 
 
          *  "supplierArticle": "DP02/черный", 
 
          *  "supplierName": "ГП Реклама и услуги", 
 
          *  "brandName": "Бест Трикотаж", 
 
          *  "size": "0" 
  }, 
 
        *  "video": { 
          *  "previewImage": "", 
 
          *  "link": "", 
 
          *  "durationSec": 10 
  }, 
 
        *  "wasViewed": true, 
 
        *  "photoLinks": [ 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  },
 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  },
 
          *  { 
            *  "fullSize": "", 
 
            *  "miniSize": "" 
  } 
  ], 
 
        *  "userName": "Николай", 
 
        *  "matchingSize": "ok", 
 
        *  "isAbleSupplierFeedbackValuation": false, 
 
        *  "supplierFeedbackValuation": 1, 
 
        *  "isAbleSupplierProductValuation": false, 
 
        *  "supplierProductValuation": 2, 
 
        *  "isAbleReturnProductOrders": false, 
 
        *  "returnProductOrdersDate": "2024-08-20T16:39:49Z", 
 
        *  "bables": [
          * "цена"
 ], 
 
        *  "lastOrderShkId": 123456789, 
 
        *  "lastOrderCreatedAt": "2024-08-12T10:20:48+03:00", 
 
        *  "color": "colorless", 
 
        *  "subjectId": 219, 
 
        *  "subjectName": "Футболки-поло", 
 
        *  "parentFeedbackId": null, 
 
        *  "childFeedbackId": "bIjTCZDvJni7NGnLbUlf" 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates)Response Templates
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Feedbacks and Questions** category 
This section contains methods that allow to create, receive, edit and delete question and feedback response templates. 
  
For an invalid request, an answer with status code 200 and a description of the error will be returned. 
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates/paths/~1api~1v1~1templates/get)Get response templates /api/v1/templates
gethttps://feedbacks-api.wildberries.ru/api/v1/templates
https://feedbacks-api.wildberries.ru/api/v1/templates
Method description
The method allows to get templates of responses to feedbacks/questions
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
templateTyperequired |  integer Example: templateType=1 `1` - templates for feedbacks  
`2` - templates for questions  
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
Example
Response200 IncorrectTemplateTypeResponse200
Success
Copy
ExpandCollapse
`{
 
  *  "data": {
    *  "templates": [
      *  { 
        *  "id": "id", 
 
        *  "name": "name", 
 
        *  "text": "text" 
  } 
 ] 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates/paths/~1api~1v1~1templates/post)Create a template /api/v1/templates
posthttps://feedbacks-api.wildberries.ru/api/v1/templates
https://feedbacks-api.wildberries.ru/api/v1/templates
Method description
The method allows to create a response template for feedback/question.   
A total of 20 templates can be created, 10 for feedback and 10 for questions.  
Any characters are acceptable
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
namerequired |  string Template name, 1 to 100 characters  
---|---  
templateTyperequired |  integer Templates type   
`1` - templates for feedback  
`2` - templates for questions  
textrequired |  string Template text (from 2 to 1000 characters)  
### Responses
**200 **
Success
**401 **
Unauthorized
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "name": "name", 
 
  *  "templateType": 1, 
 
  *  "text": "text" 
 
 }`
### Response samples
  * 200
  * 401
  * 429


Content type
application/json
Example
PostTemplateOK TemplateLimitExceeded InvalidTemplateNameLen InvalidCommentLenTemplate InvalidRequestPostTemplateOK
Success
Copy
ExpandCollapse
`{
 
  *  "data": {
    *  "id": "1234" 
 }, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates/paths/~1api~1v1~1templates/patch)Edit template /api/v1/templates
patchhttps://feedbacks-api.wildberries.ru/api/v1/templates
https://feedbacks-api.wildberries.ru/api/v1/templates
Method description
The method allows to edit the template.   
Any characters are acceptable.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
namerequired |  string Template name, 1 to 100 characters  
---|---  
templateIDrequired |  string Template ID  
textrequired |  string Template text (from 2 to 1000 characters)  
### Responses
**200 **
Success
**401 **
Unauthorized
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
 
  *  "name": "newname", 
 
  *  "templateID": "1234fhbf34ew2", 
 
  *  "text": "newtext" 
 
 }`
### Response samples
  * 200
  * 401
  * 429


Content type
application/json
Example
PatchDelRespOK EditTemplateError InvalidRequest InvalidTemplateNameLen InvalidCommentLenTemplatePatchDelRespOK
Success
Copy
`{
 
  *  "data": true, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Response-Templates/paths/~1api~1v1~1templates/delete)Delete the template /api/v1/templates
deletehttps://feedbacks-api.wildberries.ru/api/v1/templates
https://feedbacks-api.wildberries.ru/api/v1/templates
Method description
The method allows to delete the template
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account for all methods in the **Feedbacks and Questions** category:  Period | Limit | Interval | Burst  
---|---|---|---  
1 second | 3 requests | 333 milliseconds | 6 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
templateIDrequired |  string Template ID (max. 1)  
---|---  
### Responses
**200 **
Success
**401 **
Unauthorized
**429 **
Too many requests
### Request samples
  * Payload


Content type
application/json
Copy
`{
  *  "templateID": "1234fhbf34ew2" 

 }`
### Response samples
  * 200
  * 401
  * 429


Content type
application/json
Example
PatchDelRespOK InvalidRequest ErrorDeleteBDPatchDelRespOK
Success
Copy
`{
 
  *  "data": true, 
 
  *  "error": false, 
 
  *  "errorText": "", 
 
  *  "additionalErrors": null 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat)Buyers Chat
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Buyers chat** category 
Buyers chat allows sellers and buyers to communicate directly.   
Buyers can ask questions about products or file complaints. We recommended to respond to the messages in the chat within 10 days.   
The buyer always starts the chat. In one chat you can communicate only with one buyer. 
[the web version of buyers chat](https://seller.wildberries.ru/chat-with-clients). 
  

Chat operations:
  1. [Get a chat list](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1chats/get). Save the chat ID in your database — this will allow you to update the chat information when receiving events.
  2. [Get chat events](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1events/get): messages and refunds. New chats will have the `isNewChat` parameter set to `true`.
  3. [Send messages to the chat](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1message/post)


##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1chats/get)Chat list /api/v1/seller/chats
gethttps://buyer-chat-api.wildberries.ru/api/v1/seller/chats
https://buyer-chat-api.wildberries.ru/api/v1/seller/chats
Method description
Returns a list of all seller's chats.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 10 requests | 1 second | 10 requests  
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
 
  *  "result": [
    *  { 
      *  "chatID": "1:4019cd7d-cca8-4e90-8b11-f78afbea42e3", 
 
      *  "replySign": "1:4019cd7d-cca8-4e90-8b11-f78afbea42e3:54828159:bc3a4c04079f5956cff170b25e73523aa1208b5c0bd7aea1e520a64ae3e212b1ebae6712661f3afd27520fa785fa3042254e8a3100ce00644322054ae7cfcd0e", 
 
      *  "clientID": 123456, 
 
      *  "clientName": "Иван", 
 
      *  "goodCard": { 
        *  "date": "string", 
 
        *  "needRefund": true, 
 
        *  "nmID": 0, 
 
        *  "price": 0, 
 
        *  "priceCurrency": "string", 
 
        *  "rid": "string", 
 
        *  "size": "string", 
 
        *  "statusID": 0 
  } 
  } 
 ], 
 
  *  "errors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1events/get)Chat events /api/v1/seller/events
gethttps://buyer-chat-api.wildberries.ru/api/v1/seller/events
https://buyer-chat-api.wildberries.ru/api/v1/seller/events
Method description
Returns an event list for all chats.
To retrieve all events:
  1. Make the first request without a `next` parameter.
  2. Repeat the request with the `next` parameter value from the previous response until `totalEvents` becomes `0`. This will indicate that you have received all events.


[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 10 requests | 1 second | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
next |  integer Paginator. Retrieve the next data packet starting from this moment.   
Format: Unix timestamp **with milliseconds**  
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
`{
 
  *  "result": { 
    *  "next": 1698045576000, 
 
    *  "newestEventTime": "2023-10-23T07:19:36Z", 
 
    *  "oldestEventTime": "2023-10-23T05:02:20Z", 
 
    *  "totalEvents": 4, 
 
    *  "events": [ 
      *  { 
        *  "chatID": "1:1e265a58-a120-b178-008c-60af2460207c", 
 
        *  "eventID": "55adee45-11f0-33b6-a847-6ccc7c78b2ec", 
 
        *  "eventType": "message", 
 
        *  "isNewChat": true, 
 
        *  "message": { 
          *  "attachments": { 
            *  "goodCard": { 
              *  "date": "2023-10-18T11:46:01.528526Z", 
 
              *  "needRefund": false, 
 
              *  "nmID": 12345678, 
 
              *  "price": 500, 
 
              *  "priceCurrency": "RUB", 
 
              *  "rid": "2fb52cd9e25e52538a5f05994e688ae5", 
 
              *  "size": "0", 
 
              *  "statusID": 11 
  }, 
 
            *  "files": [
              *  { 
                *  "contentType": "application/pdf", 
 
                *  "date": "2023-10-23T08:02:19.594Z", 
 
                *  "downloadID": "ecaeb056-a4ee-45b4-ae45-666811755d38", 
 
                *  "name": "Чек.pdf", 
 
                *  "url": "", 
 
                *  "size": 1046143 
  } 
 ], 
 
            *  "images": [
              *  { 
                *  "date": "2023-10-23T08:02:20.717Z", 
 
                *  "downloadID": "fd6be4e3-5447-41d7-a1e6-b2d3e06c3b05", 
 
                *  "url": "" 
  } 
 ] 
  }, 
 
          *  "text": "Здравствуйте! У меня вопрос по товару \"Альбом, бренд Эконом, артикул 13480414, товар получен 18.10.2023\"" 
  }, 
 
        *  "source": "rusite", 
 
        *  "addTimestamp": 1698037340000, 
 
        *  "addTime": "2023-10-23T05:02:20Z", 
 
        *  "replySign": "1:1e265a58-a120-b178-008c-60af2460207c:66f136e919a8207e136757754f253189bfb9ae1ad9da9170c9d5c478626663908888c370216525bef51c0ca8d77952e05c9c17f9b63ab00374c5555b42efc07d", 
 
        *  "sender": "client", 
 
        *  "clientID": "186132", 
 
        *  "clientName": "Алёна" 
  },
 
      *  { 
        *  "chatID": "1:1e265a58-a120-b178-008c-60af2460207c", 
 
        *  "eventID": "cef95d3c-0345-4dc9-b6df-4c8c57a176a9", 
 
        *  "eventType": "message", 
 
        *  "message": {
          *  "text": "Здравствуйте! Пришёл не тот цвет. Можно вернуть и заказать другой товар?" 
 }, 
 
        *  "source": "rusite", 
 
        *  "addTimestamp": 1698037387000, 
 
        *  "addTime": "2023-10-23T05:03:07Z", 
 
        *  "sender": "client", 
 
        *  "clientID": "186132", 
 
        *  "clientName": "Алёна" 
  },
 
      *  { 
        *  "chatID": "1:1e265a58-a120-b178-008c-60af2460207c", 
 
        *  "eventID": "fd22e5bf-64fd-43f7-b3a0-ad29uu027f97", 
 
        *  "eventType": "message", 
 
        *  "message": {
          *  "text": "Здравствуйте. Да, сейчас оформим возврат." 
 }, 
 
        *  "source": "seller-public-api", 
 
        *  "addTimestamp": 1698038124000, 
 
        *  "addTime": "2023-10-23T05:15:24Z", 
 
        *  "sender": "seller" 
  },
 
      *  { 
        *  "chatID": "1:1e265a58-a120-b178-008c-60af2460207c", 
 
        *  "eventID": "cef95d3c-0345-4dc9-b6df-4c8c75a176a7", 
 
        *  "eventType": "message", 
 
        *  "addTimestamp": 1698045576000, 
 
        *  "addTime": "2023-10-23T07:19:36Z", 
 
        *  "sender": "seller" 
  } 
  ] 
  }, 
 
  *  "errors": null 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1message/post)Send message /api/v1/seller/message
posthttps://buyer-chat-api.wildberries.ru/api/v1/seller/message
https://buyer-chat-api.wildberries.ru/api/v1/seller/message
Method description
Sends message to the buyer.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 10 requests | 1 second | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: multipart/form-data
required
replySignrequired |  string <= 255 characters Chat signature. Can be obtained from [chat information](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1chats/get) or [event data](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1events/get) if the event contains the `"isNewChat": true` field.  
---|---  
message |  string <= 1000 characters Message text. Maximum of 1000 symbols.  
file |  Array of strings <binary> [ items <binary > ] Files, in JPEG, PDF, or PNG format, maximum size — 5 MB each. Maximum of total file size — 30 MB.  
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
 
  *  "result": { 
    *  "addTime": 1712848270018, 
 
    *  "chatID": "1:641b623c-5c0e-295b-db03-3d5b4d484c32" 
  }, 
 
  *  "errors": [ ] 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1download~1{id}/get)Get file from the message /api/v1/seller/download/{id}
gethttps://buyer-chat-api.wildberries.ru/api/v1/seller/download/{id}
https://buyer-chat-api.wildberries.ru/api/v1/seller/download/{id}
Method description
The method provides a file or image from the message by its ID.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
10 seconds | 10 requests | 1 second | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### path Parameters
idrequired |  string File ID from the `downloadID` field in the [chat events](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Chat/paths/~1api~1v1~1seller~1events/get) method  
---|---  
### Responses
**200 **
Success
**400 **
Bad request
### Response samples
  * 400


Content type
application/json
Invalid file ID
Copy
`{
 
  *  "status": 400, 
 
  *  "title": "invalid fileID", 
 
  *  "origin": "proxy-chats", 
 
  *  "detail": "invalid fileID", 
 
  *  "requestId": "62f59a4ce21064f20b1bbc28c85f38d8", 
 
  *  "error": "invalid fileID" 
 
 }`
#  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Returns)Buyers Returns
[token](https://dev.wildberries.ru/en/openapi/api-information#tag/Authorization/How-to-create-a-token) for the **Buyers returns** category 
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Returns/paths/~1api~1v1~1claims/get)Buyers return applications /api/v1/claims
gethttps://returns-api.wildberries.ru/api/v1/claims
https://returns-api.wildberries.ru/api/v1/claims
Method description
Returns buyers applications for product returns for the current 14 days.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 20 requests | 3 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### query Parameters
is_archiverequired |  boolean Example: is_archive=true Application status:
  * `false` — under review
  * `true` — in archive

  
---|---  
id |  string <UUID> Example: id=fe3e9337-e9f9-423c-8930-946a8ebef80 Application ID  
limit |  integer <uint> [ 1 .. 200 ] Example: limit=50 Number of applications in the response. `50` by default  
offset |  integer <uint> >= 0 Example: offset=0 From which element to start outputting data. `0` by default  
nm_id |  integer Example: nm_id=196320101 WB article  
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
 
  *  "claims": [
    *  { 
      *  "id": "fe3e9337-e9f9-423c-8930-946a8ebef80", 
 
      *  "claim_type": 1, 
 
      *  "status": 2, 
 
      *  "status_ex": 8, 
 
      *  "nm_id": 196320101, 
 
      *  "user_comment": "Длина провода не соответствует описанию", 
 
      *  "wb_comment": "Продавец одобрил вашу заявку на возврат. В течение 14 дней принесите товар в определённый пункт выдачи — всё зависит от того, как вы получали заказ:\r\n\r\n∙ В пункте выдачи. Тогда нужно будет вернуть в тот же пункт по тому же адресу. \r\n∙ Курьером. Зайдите в раздел «Покупки» на сайте — там будет адрес пункта, в который нужно принести товар.\r\n\r\nВозьмите с собой пакет со штрих-кодом, в котором был товар. Если вы его потеряли или выбросили — ничего страшного, мы всё равно сможем провести возврат. Но в будущем, пожалуйста, сохраняйте этот пакет. \r\n\r\nДеньги придут на вашу карту или счёт в течение 10 дней после возврата товара на склад.\r\n\r\nЕсли у вас крупногабаритный товар, то для его возврата вызовите курьера через раздел «Доставки».", 
 
      *  "dt": "2024-03-26T17:06:12.245611", 
 
      *  "imt_name": "Кабель 0.5 м, 3797", 
 
      *  "order_dt": "2020-10-27T05:18:56", 
 
      *  "dt_update": "2024-05-10T18:01:06.999613", 
 
      *  "photos": [ 
        *  "//photos.wbstatic.net/claim/fe3e9337-e9f9-423c-8930-946a8ebef80/1.webp",
 
        * "//photos.wbstatic.net/claim/fe3e9337-e9f9-423c-8930-946a8ebef80/2.webp"
  ], 
 
      *  "video_paths": [
        * "//video.wbstatic.net/claim/fe3e9337-e9f9-423c-8930-946a8ebef80/1.mp4"
 ], 
 
      *  "actions": [ 
        *  "autorefund1",
 
        * "approve1"
  ], 
 
      *  "price": 157, 
 
      *  "currency_code": "643", 
 
      *  "srid": "v5o_7143225816503318733.0.0" 
  } 
 ], 
 
  *  "total": 31 
 
 }`
##  [](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Returns/paths/~1api~1v1~1claim/patch)Answer buyers application /api/v1/claim
patchhttps://returns-api.wildberries.ru/api/v1/claim
https://returns-api.wildberries.ru/api/v1/claim
Method description
Sends an answer to the buyers application for product return.
[Request limit](https://dev.wildberries.ru/en/openapi/api-information#tag/Introduction/Rate-Limits) per one seller's account:  Period | Limit | Interval | Burst  
---|---|---|---  
1 minute | 20 requests | 3 seconds | 10 requests  
##### Authorizations:
_HeaderApiKey_
##### Request Body schema: application/json
required
Application answer
idrequired |  string <UUID> Application ID  
---|---  
actionrequired |  string Application action.  
Use one of the `actions` array values from the response of the getting [buyers applications](https://dev.wildberries.ru/en/openapi/user-communication#tag/Buyers-Returns/paths/~1api~1v1~1claims/get) method  
comment |  string [ 10 .. 1000 ] characters Comment.  
Only when `"action":"rejectcustom"` or `"action":"approvecc1"`. When `"action":"rejectcustom"` this parameter is required  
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
`{
 
  *  "id": "fe3e9337-e9f9-423c-8930-946a8ebef80", 
 
  *  "action": "rejectcustom", 
 
  *  "comment": "The photo is not related to the product in the application" 
 
 }`
### Response samples
  * 400
  * 401
  * 429


Content type
application/json
Copy
`{
 
  *  "title": "Validation error", 
 
  *  "detail": "Input model is not valid; Details: The Action field is required.", 
 
  *  "requestId": "0HN3PI6JUGFSL:00000004" 
 
 }`
We use [cookies](https://dev.wildberries.ru/privacy) to collect statistics and improve our service
Accept
