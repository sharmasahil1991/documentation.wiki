## Stock Certification API

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
stockId  |        int   |       Unique Id of the stock i.e.CarTrade stock id. |Required. Greater than 0. Stock should be available at carwale.
pdfLink  |        string   |    Pdf link of the certification report. |Optional. Should end with pdf extension and lengh < 200 if sent.
isActive    |     bool   |      Define if certification is currently active or not.| Required. Should be either true/false
summary      |    jsonObject Array |  Contains conditions of all parts of the car. | Required. Should not be empty.
carItem      |    string |  Car item for which the condition is defined i.e. Engine, tyre etc. | Required. Should not be empty. Length < 50.
score      |      float   | Score given to car item and its parts. |Required. Value >= 0 and Value <= 5
condition |     string    |  Condition of stock i.e. Good, Fair, Excellent. |Required. Should not be empty. Length < 50.




### Create/Edit StockCertification:
POST request assumption: If certification already exists for a stock(active or inactive certification), API will give validation error "Certification already exists for this stock. Please use PUT Api if update intended".

PUT request assumption: If certification do not exist for a stock, API will give validation error "Certification do not exist for this stock. Please use POST Api if create intended".    

Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/   [POST/PUT]

Url Sample: https://stg3.carwale.com/api/stocks/123/certification/   [POST/PUT]

Body Sample 
```json
{
  "pdfLink" : "www.cartrade.com/certification/carid500.pdf",
  "isActive" : true,
  "summary": [
    {
      "carItem" : "Engine",
      "score": 5,
      "condition": "Excellent"
    },
    {
      "carItem" : "Suspension",
      "score": 3.4,
      "condition": "Good"
    },
    {
      "carItem" : "Transmission",
      "score": 0,
      "condition": "Poor"
    }
  ]
}
```



### Edit Status of StockCertification (Activate or Deactivate)

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give validation error.

Request Type: PUT

Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/status  [PUT]

Url Sample: https://stg3.carwale.com/api/stocks/123/certification/status  [PUT]

Body Sample 
```json
{
  "isActive" : false
}
```



### Get StockCertification

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give error "Certification do not exist for this stock."

Request Type: GET

Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/   [GET]

Url Sample: https://stg3.carwale.com/api/stocks/123/certification/   [GET]

Response Sample 
```json
{
  "stockId": 1,
  "pdfLink": "www.cartrade.com/certification/carid=500.pdf",
  "isActive": true,
  "summary": [
    {
      "carItem" : "Engine",
      "score": 5,
      "condition": "Excellent"
    },
    {
      "carItem" : "Suspension",
      "score": 3.4,
      "condition": "Good"
    }
  ]
}
```