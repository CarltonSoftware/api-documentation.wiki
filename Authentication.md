In order to prevent access to the API to unauthenticated clients, we make use of a system known as [HMAC](http://en.wikipedia.org/wiki/Hash-based_message_authentication_code) to authenticate each request.  HMAC operates by applying a secure hash function to the request parameters, an example of how to do this can be found in the [examples](https://github.com/CarltonSoftware/api-documentation/tree/master/examples) folder.

## Note
For post and put requests, please note that the provided data must be wrapped in an array with a key of 'data' (this is potentially for future enhancements), for example:

```
// Call a post end point
$response = ApiClient::post(
    '/post-endpoint',
    array(
        'data' => json_encode($requestData)
    )
);
```