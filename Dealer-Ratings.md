### Update dealer rating

Method: PUT

Url: api/usedcardealers/{dealerID}/rating/ i.e. http://www.carwale.com:9012/api/usedcardealers/25295/rating/

Authorization: Yes (HMAC, Same as Stock/StockImages API authorization)

Send content type as text/JSON in the body of HTTP request.

API field description

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
dealerID| int| CW dealer ID | Required. Should be a valid CW dealer ID
ratingText| string | Rating text | Required. Length<=20

```json
{ 
  "ratingText":"Top Rated Seller"
}
```
### Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully updated dealer rating.
400| "Message":"The request is invalid.","ModelState":{"inputs.DealerId":["Dealer Id must be greater than 0."],"inputs.RatingText":["'RatingText' should not be empty."],"inputs.RatingText":["RatingText should not contain more then 20 characters"],"Input":["Request body should not be null"]}
401| Unauthorised 
403| dealer is not mapped. **OR** package has not been mapped. **OR** package has future date. **OR** dealer is not migrated. **OR** package has expired.
500| Internal Server Error



### Delete dealer rating

Method: DELETE

Url: api/usedcardealers/{dealerID}/rating/ i.e. http://www.carwale.com:9012/api/usedcardealers/25295/rating/

Authorization: Yes (HMAC, Same as Stock/StockImages API authorization)

Send content type as text/JSON in the body of HTTP request.

API field description

Field Name | DataType | Description | Validation
---------- | -------- | ----------- | ----------
dealerID| int| CW dealer ID | Required. Should be a valid CW dealer ID

### Response

ResponseCode   |   Response
----------   |   --------    
200| Successfully deleted dealer rating.
400| "Message":"The request is invalid.","ModelState":{"inputs.DealerId":["Dealer Id must be greater than 0."]}
401| Unauthorised 
500| Internal Server Error