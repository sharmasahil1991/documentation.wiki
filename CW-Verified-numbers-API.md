Request Url format: http://staging.carwale.com/api/customers/{mobile}/verification/ [PUT]

This would be secured API with same security mechanism as of Stocks API. Send content type as text/JSON in the body of HTTP request. The format of JSON going to be as listed below.

Field Name | DataType | Description | Validations
---------- | -------- | ----------- | --------------
mobile | string | mobile number of user that has already verified on CT | mandatory, 10 digits, starts from 6/7/8/9.
source | int| 1-CT Mobile, 2- CT Desktop, 3- CT Android, 4- CT Ios | mandatory, value b/w 1 to 4.
sourceId | string| If Mobile- useragent, If Desktop- useragent, If Android- device id, If Ios- device id | mandatory
verificationDateTime| datetime| The date-time at which user last verified in CT | mandatory

Example of content
URI: http://staging.carwale.com/api/customers/9971609993/verification/
```json
  {
    "source":1,
    "sourceId": "fadf3434",
    "verificationDateTime": "2016-07-26 17:10:11.853",
  }
```

### Responses
Http Response Code | Reasons
--------- |----------
200 | OK
401 | Unauthorized
400 | Bad Request (Validation Errors)
500 | Internal Server Error