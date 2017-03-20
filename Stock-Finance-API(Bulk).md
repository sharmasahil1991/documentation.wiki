Request Url format: http://stg3.carwale.com/api/stocks/finance/ [PUT]

Send content type as text/JSON in the body of HTTP request. The format of JSON going to be as listed below.

Field Name | DataType | Description | Validations
---------- | -------- | ----------- | --------------
profileId| string | CW Profile ID e.g. S123456/D123456 | mandatory, First Letter should be "D" or "S" and rest digits
emiAmount | decimal | Amount for emi. | mandatory, allows 2 digit after decimal point
isEligible| bool| Eligibility of emi | mandatory

Example of content
```json
[
  {
    "profileId":"D548565",
    "emiAmount":15000,
    "isEligible": true
  },
  {
    "profileId":"D69568",
    "emiAmount":15000.23,
    "isEligible": false
  },
  {
    "profileId":"S548565",
    "emiAmount":0,
    "isEligible": true
  }
]
```

### Responses
Http Response Code | Reasons
--------- |----------
200 | OK
400 | Stock Not Available
500 | Internal Server Error