## Stock Certification API

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
stockId  |        int   |       Unique Id of the stock i.e.CarTrade stock id. |[Required. Greater than 0]
pdfLink  |        string   |    Pdf link of the certification report. |[Required. Url link. Should end with pdf extension]
maxScore  |       int    |      Maximum score that can be given to stock condition. |[Required. Greater than 0]
isActive    |     bool   |      Define if certification is currently active or not.| [Required. Should be either 0/1]
overall      |    jsonObject |  Determines the overall condition of the stock. | [Required]
engine      |     jsonObject  | Determines the condition of stock engine. | [Required]
suspension  |     jsonObject |  Determines the condition of stock suspension. | [Required]
transmission   |  jsonObject |  Determines the condition of stock transmission. | [Required]
ac        |       jsonObject |  Determines the condition of stock ac. | [Required]
exterior  |       jsonObject |  Determines the condition of stock exterior. | [Required]
tyre       |      jsonObject |  Determines the condition of stock tyre. | [Required]
score      |      int    | Score given to condition of stock and its parts. |[Required. Value should be less than or equal to maxScore value in this json]
conditionId |     int    |  Unique identifier of condition of stock that would be mapped to get Condition text i.e. Good, Fair, Excellent. Mapping to be given by consumer of API|[Required. Should be mapped value on Carwale side.]




### Create/Edit StockCertification:

Url format: http://www.carwale.com/api/stocks/{stockId}/certification/   [POST/PUT]

Url Sample: http://www.carwale.com/api/stocks/123/certification/   [POST/PUT]

Body Sample 
```json
{
  "pdfLink" : "www.cartrade.com/certification/carid=500.pdf",
  "maxScore" : 10,
  "isactive" : 1,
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

Url format: http://www.carwale.com/api/stocks/{stockId}/certification/status  [PUT]

Url Sample: http://www.carwale.com/api/stocks/123/certification/status  [PUT]

Body Sample 
```json
{
  "isactive" : 0
}
```
