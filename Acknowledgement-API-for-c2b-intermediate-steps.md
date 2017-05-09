Request Url format: https://staging.carwale.com:9003/api/selllead/c2b/{carwale_sell_id}/ack

Replace `{carwale_sell_id}` with the one sent from CarWale PUT request.

Send content type as application/json in the body of HTTP request. 

DataType | Description |
---------- | -------- |
string |  c2b_selllead_id

### Responses
Http Response Code | Reasons
--------- |----------
200 | OK
401 | Unauthorized
400 | Bad Request (Validation Errors)
500 | Internal Server Error