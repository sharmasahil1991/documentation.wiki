## Stock Certification API v3

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
stockId  |        int   |       Unique Id of the stock i.e.CarTrade stock id. |Required. Greater than 0. Stock should be available at carwale.
reportUrl  |        string   |    Pdf link of the certification report. |Optional. Should end with pdf extension. Length >= 5 and <= 200 if sent.
isActive    |     bool   |      Define if certification is currently active or not.| Required. Should be either true/false
overallscore      |      float   | Overall score of the car. | Required. Value >= 0 and Value <= 5
overallScoreColorId | int | Id of the Color that would be used to display overall score of the car. Refer "Score Color Description" table for ids. | Required. 0 < value <= 3.
overallCondition |     string    |  Overall Condition of stock i.e. Good, Fair, Excellent etc. | Required. Length >= 1 and Length <= 50.
carExteriorImageUrl | string | URL of Car Exterior Image. | Required. Should be in jpg/png/gif/jpeg format.
evaluationId | int | CTE EvaluationId displayed in T&C section | Required. value > 0.
description     |    jsonObject Array |  Contains conditions of all parts of the car. | Required. Size >= 6. Refer the table below "Car Item Description" for all types. Should have all carItemId from 1 to MAX(carItemId) (No repetition allowed).
carItemId      |    int|  Car item Id for which the condition is defined. Refer the table below "Car Item Description". | Required. Should be > 0.
score      |      float   | Score given to car item and its parts. |Optional. Value >= 0 and Value <= 5
scoreColorId | int | Id of the Color that would be used to display numeric score text on CarWale side. Refer "Score Color Description" table for ids. | Required if score is available. 0 < value <= 3.
condition |     string    |  Condition of stock i.e. Good, Fair, Working, Proper etc. (It will be in % for Tyre subItems) |Optional for carItems. Required for SubItems. Length >= 1 and Length <= 50.
subItems | jsonObject Array | Contains details of subitems of a part of car | Optional.
name | string | Name of subItems. ex: Silencer, hoses etc. | Required. Length > 0 and Length <= 50.
legendId | int | Id of the legend to be displayed next to condition. Refer "Legend Description" Table. | Required. value > 0 and value <= 7
details | jsonObject Array | Contains details of a certification subItem. | Optional.
text | string | text that describe condition of subItem. | Required. Length >=1 and Length <= 200.


_Data of Legend, Car Item Names, CarExteriorImage Symbols and Terms & Conditions section will be managed via mails._

### Car Item Description
Id | DisplayText
--- | ----------
1 | Engine
2 | Suspension
3 | Transmission
4 | A/C
5 | Exterior
6 | Tyres
7 | Brakes
8 | Electrical
9 | Interior
10 | Accessories

### Score Color Description
Id | Color | Hexcode
--- | ------- | ------
1 | Green | #12ba7e
2 | Yellow | #fbb03b
3 | Red | #d11900

### Legend Description
Id | Text | Display Symbol
--- | ---------- | --------
1 | Excellent / Working | ![](https://cloud.githubusercontent.com/assets/19970971/21040041/3e9b06c6-be08-11e6-80f2-682e98ba79f3.png)
2 | Good | ![](https://cloud.githubusercontent.com/assets/19970971/21040045/42bc4dd2-be08-11e6-8660-aafaba151592.png)
3 | Average | ![](https://cloud.githubusercontent.com/assets/19970971/21040046/42bd031c-be08-11e6-94a5-6c746a21d8a4.png)
4 | Not Working / (Minor) Work Needed | ![](https://cloud.githubusercontent.com/assets/19970971/21040047/430a4438-be08-11e6-8333-6ba5982d43b6.png)
5 | Damaged / Major Work Needed | ![](https://cloud.githubusercontent.com/assets/19970971/21040050/43400f0a-be08-11e6-937c-89412652b08d.png)
6 | Available | ![](https://cloud.githubusercontent.com/assets/19970971/21040048/431564bc-be08-11e6-9868-8a1bfc68e30e.png)
7 | Not Available | ![](https://cloud.githubusercontent.com/assets/19970971/21040049/43183228-be08-11e6-86dd-706dd86639f3.png)


### Create/Edit StockCertification:
POST request assumption: If certification already exists for a stock(active or inactive certification), API will give validation error "Certification already exists for this stock. Please use PUT Api if update intended". If stock do not exist on Carwale, API will give validation error "Stock do not exist on carwale. Please PUSH the stock before adding certification"

PUT request assumption: If certification do not exist for a stock, API will give validation error "Certification do not exist for this stock. Please use POST Api if create intended". If stock do not exist on Carwale, API will give validation error "Stock do not exist on carwale. Please PUSH the stock before adding certification"


Request Url format: http://stg3.carwale.com/api/stocks/{stockId}/certification/   [POST/PUT]

Request Url Sample: http://stg3.carwale.com/api/stocks/1234/certification/   [POST/PUT]

Request Body Sample (Ref: https://www.cartrade.com/buy-used-cars/thane/chevrolet/tavera/2520528.html#certification)
```json
{
  "reportUrl" : "www.cartradeexchange.com/certification/carid500.pdf",
  "isActive" : true,
  "overallScore" : 4.1,
  "overallScoreColorId" : 1,
  "overallCondition" : "Excellent",
  "carExteriorImageUrl" : "https://images.cartradeexchange.com/img/450x313/damageimages/def_8944_901829_1480236717460.jpg",
  "evaluationId" : 901829,
  "description": [
    {
      "carItemId" : 1,
      "score": 3.8,
      "condition": "Good",
      "scoreColorId": 2,
      "subItems" : [
        {
          "name" : "Silencer",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Exhaust is in perfect condition",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Radiator/Condensor",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Radiator is in perfect condition",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Abnormal Engine Noise",
          "condition" : "No Abnormal Engine Noise",
          "legendId" : 1
        },
        {
          "name" : "Oil Leakage",
          "condition" : "No Leakage",
          "legendId" : 1,
          "details" : [
            {
              "text" : "No oil leakage",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Hoses",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Belts",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Plugs",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Filters",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Oil",
          "condition" : "Good",
          "legendId" : 2
        }
      ]
    },
    {
      "carItemId" : 2,
      "score": 4.1,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Suspension Noise While Driving - Front",
          "condition" : "No Noise",
          "legendId" : 1,
          "details" : [
            {
              "text" : "No abnormal noise noticed",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Suspension Noise While Driving - Rear",
          "condition" : "No Noise",
          "legendId" : 1,
          "details" : [
            {
              "text" : "No abnormal noise noticed",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Steering Operation",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Steering working fine",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Steering Lock",
          "condition" : "Working",
          "legendId" : 1
        },
        {
          "name" : "Wheel Alignment / Balancing / Wobbling",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Tyres are aligned and balanced",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 3,
      "score": 4.4,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Gear Box",
          "condition" : "Proper",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Gears assembly working fine",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Axel And Boots",
          "condition" : "perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Axel working fine",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Differential And Crown",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Working fine",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 4,
      "score": 4.1,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Cooling",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "A/C cooling is Ideal",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Blower Fan",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No noise noticed",
              "legendId" : 6
            },
            {
              "text" : "Working at all speeds",
              "legendId" : 6
            },
            {
              "text" : "Consistent air flow",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Heating",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "Heater Functioning Properly",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 5,
      "score": 4.7,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Car Body",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "No dents",
              "legendId" : 6
            },
            {
              "text" : "No painting required",
              "legendId" : 6
            },
            {
              "text" : "No corrosion",
              "legendId" : 6
            },
            {
              "text" : "No structural damage",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Headlights",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Main bulb working (dipper)",
              "legendId" : 6
            },
            {
              "text" : "Parking bulb working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Wipers",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Wiper blades are ok",
              "legendId" : 6
            },
            {
              "text" : "Wiper motor is working fine",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Inside & Outside Rear View Mirrors",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Mirror and casing OK",
              "legendId" : 6
            },
            {
              "text" : "Electric folding functional",
              "legendId" : 6
            },
            {
              "text" : "Adjustment lever functioning ok",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Turn Indicators",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Side indicator light working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Tail Lights",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Main bulb working",
              "legendId" : 6
            },
            {
              "text" : "Parking bulb working",
              "legendId" : 6
            },
            {
              "text" : "Reverse indicator bulb working",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 6,
      "score": 3.1,
      "condition": "Good",
      "scoreColorId": 2,
      "subItems" : [
        {
          "name" : "Front Right Tyre",
          "condition" : "75%",
          "legendId" : 2
        },
        {
          "name" : "Front Left Tyre",
          "condition" : "75%",
          "legendId" : 2
        },
        {
          "name" : "Rear Right Tyre",
          "condition" : "50%",
          "legendId" : 3
        },
        {
          "name" : "Rear Left Tyre",
          "condition" : "70%",
          "legendId" : 2
        },
        {
          "name" : "Stepney Tyre",
          "condition" : "40%",
          "legendId" : 4
        }
      ]
    },
    {
      "carItemId" : 7,
      "score": 4.5,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Brake Pedal Operation",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Pedal is fine",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Brake Assembly",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Brake working fine",
              "legendId" : 6
            },
            {
              "text" : "Hand brake works fine",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 8,
      "score": 3.6,
      "condition": "Good",
      "scoreColorId": 2,
      "subItems" : [
        {
          "name" : "Instrument Cluster - Warning Lights / Meters",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "All warning lights functional",
              "legendId" : 6
            },
            {
              "text" : "All meters working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Battery Condition",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Alternator And Starter Motor",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Fuel Pump",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "No immediate repair / replacement required",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 9,
      "score": 4.7,
      "condition": "Excellent",
      "scoreColorId": 1,
      "subItems" : [
        {
          "name" : "Power Windows - Front",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Window operating smooth",
              "legendId" : 6
            },
            {
              "text" : "Power window motor working",
              "legendId" : 6
            },
            {
              "text" : "Power window switch working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Power Windows - Back",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Window operating smooth",
              "legendId" : 6
            },
            {
              "text" : "Power window motor working",
              "legendId" : 6
            },
            {
              "text" : "Power window switch working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Central Locking",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Central locking working",
              "legendId" : 6
            },
            {
              "text" : "Motors functioning of all doors",
              "legendId" : 6
            },
            {
              "text" : "Remote working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Headlamp / Indicator Switches",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Headlight switch working",
              "legendId" : 6
            },
            {
              "text" : "Side indicator switch working",
              "legendId" : 6
            },
            {
              "text" : "Wiper switch working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Horn",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Horn working",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Tool Kit",
          "condition" : "Available",
          "legendId" : 6,
          "details" : [
            {
              "text" : "Wheel spanner available",
              "legendId" : 6
            },
            {
              "text" : "Jack with handle available",
              "legendId" : 6
            },
            {
              "text" : "Warning Triangle available",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Condition Of Seats",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "Seats in good condition",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Roof Wear & Tear",
          "condition" : "Good",
          "legendId" : 2,
          "details" : [
            {
              "text" : "Roof lining in good condition",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Seat Recliner",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Seat recliner working",
              "legendId" : 6
            },
            {
              "text" : "Seat recliner lever functional",
              "legendId" : 6
            }
          ]
        },
        {
          "name" : "Seat Belts",
          "condition" : "Working",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Seat belt operating smoothly",
              "legendId" : 6
            },
            {
              "text" : "Seat belt lock working",
              "legendId" : 6
            }
          ]
        }
      ]
    },
    {
      "carItemId" : 10,
      "subItems" : [
        {
          "name" : "Seat Covers",
          "condition" : "Available",
          "legendId" : 6
        },
        {
          "name" : "Floor Mats",
          "condition" : "Available",
          "legendId" : 6
        },
        {
          "name" : "Mud Flaps",
          "condition" : "Available",
          "legendId" : 6
        },
        {
          "name" : "Music System",
          "condition" : "Available",
          "legendId" : 6
        },
        {
          "name" : "Sound Speakers",
          "condition" : "Available",
          "legendId" : 6
        }
      ]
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

Request Url format: http://stg3.carwale.com/api/stocks/{stockId}/certification/status  [PUT]

Request Url Sample: http://stg3.carwale.com/api/stocks/123/certification/status  [PUT]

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

Url format: http://stg3.carwale.com/api/stocks/{stockId}/certification/   [GET]

Url Sample: http://stg3.carwale.com/api/stocks/123/certification/   [GET]

Response Sample 
```json
{
  "reportUrl" : "www.cartradeexchange.com/certification/carid500.pdf",
  "isActive" : true,
  "overallScore" : 4.1,
  "overallScoreColorId" : 1,
  "overallCondition" : "Excellent",
  "carExteriorImageUrl" : "https://images.cartradeexchange.com/img/450x313/damageimages/def_8944_901829_1480236717460.jpg",
  "evaluationId" : 901829,
  "description": [
    {
      "carItemId" : 1,
      "score": 3.8,
      "condition": "Good",
      "scoreColorId": 2,
      "subItems" : [
        {
          "name" : "Silencer",
          "condition" : "Perfect Condition",
          "legendId" : 1,
          "details" : [
            {
              "text" : "Exhaust is in perfect condition",
              "legendId" : 6
            }
          ]
        }
      ]
    }
  ]
}
```