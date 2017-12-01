Request Url format: http://staging.carwale.com/api/customers/{mobile}/finance/ [PUT]

This would be secured API with same security mechanism as of Stocks API. Send content type as text/JSON in the body of HTTP request. The format of JSON going to be as listed below.

Field Name | DataType | Description | Validations
---------- | -------- | ----------- | --------------
mobile | string | mobile number of user with approved loan | mandatory, 10 digits, starts with 6/7/8/9.
loanAmount | int | Loan amount approved on mobile number. | mandatory 
loanExpiry| datetime| The date-time at which approved loan offer gets expired | mandatory, should be greater than current date

Example of content when loan offer is available:
URI: http://staging.carwale.com/api/customers/9971609993/finance/
```json
  {
    "loanAmount":15000,
    "loanExpiry": "2018-07-26 17:10:11.853"
  }
```

### Responses
Http Response Code | Reasons
--------- |----------
200 | OK
401 | Unauthorized
400 | Bad Request (Validation Errors)
500 | Internal Server Error