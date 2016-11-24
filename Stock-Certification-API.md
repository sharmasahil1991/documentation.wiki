## Stock Certification API

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
stockId  |        int   |       Unique Id of the stock i.e.CarTrade stock id. |Required. Greater than 0. Stock should be available at carwale.
pdfLink  |        string   |    Pdf link of the certification report. |Optional. Should end with pdf extension. Length >= 5 and <= 200 if sent.
isActive    |     bool   |      Define if certification is currently active or not.| Required. Should be either true/false
summary      |    jsonObject Array |  Contains conditions of all parts of the car. | Required. Size >= 7. Refer the table below "Car Item Description" for all 7 types. Should have all carItemId from 1 to MAX(carItemId) (No repetition allowed).
carItemId      |    int|  Car item Id for which the condition is defined. Refer the table below "Car Item Description". | Required. Should be >= 1.
score      |      float   | Score given to car item and its parts. |Required. Value >= 0 and Value <= 5
condition |     string    |  Condition of stock i.e. Good, Fair, Excellent. |Required. Length >= 1 and Length <= 50.
scoreColor| string| Hex Code of the Color that would be used to display numeric score text on CarWale side.|Required. Length = 3 or 6 (excluding #). Should start with #.


### Car Item Description
Id   |   DisplayText
---   |  ----------
1    |    Overall Condition
2    | Engine
3|Suspension
4|Transmission
5|A/C
6|Exterior
7|Tyres


### Create/Edit StockCertification:
POST request assumption: If certification already exists for a stock(active or inactive certification), API will give validation error "Certification already exists for this stock. Please use PUT Api if update intended". If stock do not exist on Carwale, API will give validation error "Stock do not exist on carwale. Please PUSH the stock before adding certification"

PUT request assumption: If certification do not exist for a stock, API will give validation error "Certification do not exist for this stock. Please use POST Api if create intended". If stock do not exist on Carwale, API will give validation error "Stock do not exist on carwale. Please PUSH the stock before adding certification"


Request Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/   [POST/PUT]

Request Url Sample: https://stg3.carwale.com/api/stocks/123/certification/   [POST/PUT]

Request Body Sample 
```json
{
  "pdfLink" : "www.cartrade.com/certification/carid500.pdf",
  "isActive" : true,
  "summary": [
    {
      "carItemId" : 1,
      "score": 5,
      "condition": "Excellent",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 2,
      "score": 3.4,
      "condition": "Good",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 3,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 4,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 5,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 6,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 7,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    }
  ]
}
```

## Response Sample:
Http Response Code |   Response Body
--------   |  ----------------------------------------------------------
200    |    [Int value] Unique Id of Stock-Certification Mapping created on Carwale
400 |     "Message": "The request is invalid.",  "ModelState": {   "stockCertification.Summary[0].Condition":    "'Condition' should not be empty."],"stockCertification.Summary[2].ScoreColor": ["'Score Color' should not be empty."],"stockCertification.Summary[3].CarItemId": ["'Car Item Id' should not be empty."],"stockCertification.Summary[4].Score": ["'Score' must not be empty."],"stockCertification.IsActive": ["'Is Active' must not be empty."],"stockCertification.Summary": ["'Summary' is not in the correct format. Should have all Car Items starting with CarItemId 1 till Max Car ItemId in sequence."]}
500 | Internal Server Error.


### Edit Status of StockCertification (Activate or Deactivate)

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give validation error.

Request Type: PUT

Request Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/status  [PUT]

Request Url Sample: https://stg3.carwale.com/api/stocks/123/certification/status  [PUT]

Request Body Sample 
```json
{
  "isActive" : false
}
```

## Response Sample:
Http Response Code |   Response Body
--------   |  ----------------------------------------------------------
200 | Empty
400 | 
500 | Internal Server Error.

### Get StockCertification

Prerequisite: StockCertification should exist on carwale end before hitting this API endpoint otherwise it would give error "Certification do not exist for this stock."

Request Type: GET

Url format: https://stg3.carwale.com/api/stocks/{stockId}/certification/   [GET]

Url Sample: https://stg3.carwale.com/api/stocks/123/certification/   [GET]

Response Sample 
```json
{
  "pdfLink" : "www.cartrade.com/certification/carid500.pdf",
  "isActive" : true,
  "summary": [
    {
      "carItemId" : 1,
      "score": 5,
      "condition": "Excellent",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 2,
      "score": 3.4,
      "condition": "Good",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 3,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 4,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 5,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 6,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    },
    {
      "carItemId" : 7,
      "score": 0,
      "condition": "Poor",
      "scoreColor": "#05b249"
    }
  ]
}
```