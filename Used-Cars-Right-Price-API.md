***

***

**Note:**
****This API skeleton has been designed keeping in mind scenarios for Valuation Page only. The request url in future will have fields like "sellerAskingPrice" and may be few other parameters. This would be sent when API would be hit from Listings Search Page. We expect CT API to send back the same price in response as a new field. We have not included it here since its not needed for now.****

***

***

### Request Url:
To be decided by CT Team


***

### Headers:
To be decided by CT Team
***

### Request Parameters:

Field Name   |   DataType |   Description  | Validations
----------   |   -------- |   -----------  | ------------
makeId|int|Carwale Make Id|Should be mapped Id in CT system
modelId|int|Carwale Model Id|Should be mapped Id in CT system
versionId|int|Carwale Version Id|Should be mapped Id in CT system
year|short|Manufacturing Year|Min. Year supported in valuation logic and not greater than current year
cityId|int|Carwale City Id|Should be mapped Id in CT system

***


## Response

ResponseCode   |   Response
----------   |   -------- |   
200| Any 1 of 9 cases mentioned below in response
400| Bad Request
404| Not Found
401| Unauthorized
500| Internal Server Error

COMPLETE JSON (This includes all fields, covering all the 9 types of Right Price cases):
```json
{
  "id":"This field is to identify the type of right value response i.e. 1 to 9",
  "make":"Make name of car to be evaluated",
  "model":"Model name of car to be evaluated",
  "version":"Version name of car to be evaluated",
  "fuel":"Fuel type of car to be evaluated",
  "year":"Manufacturing year of car to be evaluated",
  "city":"City name of car to be evaluated",
  "disclaimer":"Warning text to mention these are only indicative prices.",
  "warningNote": "Warning note to indicate we do not have exact matching criteria in our database.",
  "availableInfoNote": "Note to describe the closest information we will display.(Shown only if we do not have exact match)",
  "fairPrice":"price valuation of the stock assuming it has fair condition",
  "goodPrice":"price valuation of the stock assuming it has good condition",
  "purchasePrice":"suggested price of the stock by our system",
  "valuations":[
  {
     "year":"year of closest matching stock with respect to user inputs",
     "version":"version of closest matching stock with respect to user inputs",
     "fairPrice":"price valuation of closest matching stock assuming it has fair condition",
     "goodPrice":"price valuation of closest matching stock assuming it has fair condition"
  },
  {
     "year":"year of closest matching stock with respect to user inputs",
     "version":"version of closest matching stock with respect to user inputs",
     "fairPrice":"price valuation of closest matching stock assuming it has fair condition",
     "goodPrice":"price valuation of closest matching stock assuming it has fair condition"
  }]
}
```

Note: Out of total 9 responses, we except CT not to send key-value if its not needed for a particular case. We have mentioned example of each case below. For example CASE 9 has no "disclaimer", "fairPrice", "goodPrice", "purchasePrice", "valuations", so CT api should not send back these keys in API response for this case.

CASE 1. Price found
```json
{
  "id":1,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "fairPrice":"₹ 4,75,000",
  "goodPrice":"₹ 6,75,000",
  "purchasePrice":"₹ 5,75,000",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser."
}
```

***



CASE 2. Different version [All other parameters same]
```json
{
  "id":2,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for this version. We are in the process of mapping its value.",
  "availableInfoNote": "However, we have price range for other versions of <Make> <Model>.",
  "valuations":[
  {
     "version":"LXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "version":"VXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```


***

CASE 3. Different year[All other parameters same]
```json
{
  "id":3,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for <Year> manufactured <Make> <Model> <Version>. We are in the process of mapping its value.",
  "availableInfoNote": "However, we have price range for this car in other years.",
  "valuations":[
  {
     "year":"2010",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "year":"2011",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```

***



CASE 4. Different year and different version[All other parameters same]
```json
{
  "id":4,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for <Year> manufactured <Make> <Model>. We are in process of mapping its value.",
  "availableInfoNote": "However, we have price range for other versions of <Make> <Model>.",
  "valuations":[
  {
     "year":2010,
     "version":"LXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "year":2011,
     "version":"VXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```


***


CASE 5. Different city and different version[All other parameters same]
```json
{
  "id":5,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for this version in <CityName>. We are in the process of mapping its value.",
  "availableInfoNote": "However, we have price range for other versions of <Make> <Model> in <NearbyCityName>.",
  "valuations":[
  {
     "version":"LXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "version":"VXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```

***


CASE 6. Different city and different year[All other parameters same]
```json
{
  "id":6,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for this car in <CityName>. We are in the process of mapping its value.",
  "availableInfoNote": "However, we have price range for this car in other years in <NearbyCityName>.",
  "valuations":[
  {
     "year":"2010",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "year":"2011",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```


***

CASE 7. Different city, different year and different version[All other parameters same]
```json
{
  "id":7,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for this car. We are in process of mapping its value.",
  "availableInfoNote": "However, we have price range for other versions of <Make> <Model>in <NearbyCityName>.",
  "valuations":[
  {
     "year":"2010",
     "version":"LXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  },
  {
     "year":"2011",
     "version":"VXi",
     "fairPrice":"₹ 4,75,000",
     "goodPrice":"₹ 6,75,000"
  }]
}
```

***


CASE 8. Different city[All other parameters same]
```json
{
  "id":8,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "disclaimer":"These are indicative prices and depends on the condition of the car. Excellent condition cars may cost more and cars not in good condition may cost lesser.",
  "warningNote": "Currently, we don't have Right Price for this car in <CityName>. We are in the process of mapping its value.",
  "availableInfoNote": "However, we do have Right Price in <NearbyCityName>.",
  "fairPrice":"₹ 4,75,000",
  "goodPrice":"₹ 6,75,000",
  "purchasePrice":"₹ 5,75,000"
}
```

***

CASE 9. No data available
```json
{
  "id":9,
  "make":"Maruti Suzuki",
  "model":"Swift",
  "version":"VXi",
  "fuel":"Diesel",
  "year":"2010",
  "city":"Mumbai",
  "warningNote": "Currently, we don't have Right Price matching your criteria. We are in process of mapping its value.",
  "availableInfoNote": "We will come back to you with this shortly."
}
```

***


