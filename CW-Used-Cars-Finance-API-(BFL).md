Request Url format: http://staging.carwale.com/api/customers/{mobile}/finance/ [PUT]

This would be secured API with same security mechanism as of Stocks API. Send content type as text/JSON in the body of HTTP request. The format of JSON going to be as listed below.

Field Name | DataType | Description | Validations
---------- | -------- | ----------- | --------------
mobile | string | mobile number of user with approved loan | mandatory, 10 digits, starts from 6/7/8/9.
isLoanAvailable | bool | This flag tells if the loan is available OR not. | mandatory, 0 or 1 should be sent.
loanAmount | decimal | Loan amount approved on mobile number. | mandatory if isLoanAvailable, allows at most 2 digits after decimal point if sent
loanExpiry| datetime| mandatory if isLoanAvailable, The date-time at which approved loan offer gets expired | mandatory

Example of content when loan offer is available:
URI: http://staging.carwale.com/api/customers/9971609993/finance/
```json
  {
    "isLoanAvailable": 1
    "loanAmount":15000,
    "loanExpiry": "2016-07-26 17:10:11.853"
  }
```

Example of content when loan offer is NOT available:
URI: http://staging.carwale.com/api/customers/9971609993/finance/
```json
  {
    "isLoanAvailable": 0
  }
```

### Responses
Http Response Code | Reasons
--------- |----------
200 | OK
401 | Unauthorized
400 | Bad Request (Validation Errors)
500 | Internal Server Error