## Stock Certification API

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
stockId  |        int   |       Unique Id of the stock i.e.CarTrade stock id. |[Required. Greater than 0]
pdfLink  |        string   |    Pdf link of the certification report. |[Required. Should end with pdf extension]
maxScore  |       int    |      Maximum score that can be given to stock condition. |[Required. Greater than 0]
isActive    |     bool   |      Define if certification is currently active or not.| [Required. Should be either true/false]
overall      |    jsonObject |  Determines the overall condition of the stock. | [Required]
engine      |     jsonObject  | Determines the condition of stock engine. | [Required]
suspension  |     jsonObject |  Determines the condition of stock suspension. | [Required]
transmission   |  jsonObject |  Determines the condition of stock transmission. | [Required]
ac        |       jsonObject |  Determines the condition of stock ac. | [Required]
exterior  |       jsonObject |  Determines the condition of stock exterior. | [Required]
tyre       |      jsonObject |  Determines the condition of stock tyre. | [Required]
score      |      float/decimal    | Score given to condition of stock and its parts. |[Required. Value >= 0 and Value <= maxScore value in this json]
conditionId |     int    |  Unique identifier of condition of stock that would be mapped to get Condition text i.e. Good, Fair, Excellent. Mapping to be given by consumer of API|[Required. Should be mapped value on Carwale side.]




### Create/Edit StockCertification:
POST request assumption: If certification already exists for a stock(active or inactive certification), API will give validation error "Certification already exists for this stock. Please use PUT Api if update intended".

PUT request assumption: If certification do not exist for a stock, API will give validation error "Certification do not exist for this stock. Please use POST Api if create intended".    

Url format: https://www.carwale.com/api/stocks/{stockId}/certification/   [POST/PUT]

Url Sample: https://www.carwale.com/api/stocks/123/certification/   [POST/PUT]

Body Sample 
```json
{
  "pdfLink" : "www.cartrade.com/certification/carid=500.pdf",
  "maxScore" : 10,
  "isactive" : true,
  "overall": {
    "score": 1,
    "conditionId": 1
  },
  "engine" : {
    "score": 2,
    "conditionId": 2
  },
  "suspension" : {
    "score": 3,
    "conditionId": 3
  },
  "transmission" : {
    "score": 4,
    "conditionId": 4
  },
  "ac" : {
    "score": 5,
    "conditionId": 5
  },
  "exterior" : {
    "score": 6,
    "conditionId": 7
  },
  "tyre" : {
    "score": 8,
    "conditionId": 9
  }
}
```



### Edit Status of StockCertification (Activate or Deactivate)

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give validation error.

Request Type: PUT

Url format: https://www.carwale.com/api/stocks/{stockId}/certification/status  [PUT]

Url Sample: https://www.carwale.com/api/stocks/123/certification/status  [PUT]

Body Sample 
```json
{
  "isactive" : false
}
```



### Get StockCertification

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give error "Certification do not exist for this stock."

Request Type: GET

Url format: https://www.carwale.com/api/stocks/{stockId}/certification/   [GET]

Url Sample: https://www.carwale.com/api/stocks/123/certification/   [GET]

Response Sample 
```json
{
  "StockId": 1,
  "PdfLink": "www.cartrade.com/certification/carid=500.pdf",
  "MaxScore": 10,
  "IsActive": true,
  "Overall": {
    "Score": 1,
    "ConditionId": 1
  },
  "Engine": {
    "Score": 1,
    "ConditionId": 1
  },
  "Suspension": {
    "Score": 1,
    "ConditionId": 1
  },
  "Transmission": {
    "Score": 1,
    "ConditionId": 1
  },
  "Ac": {
    "Score": 1,
    "ConditionId": 1
  },
  "Exterior": {
    "Score": 1,
    "ConditionId": 1
  },
  "Tyre": {
    "Score": 1,
    "ConditionId": 1
  }
}
```