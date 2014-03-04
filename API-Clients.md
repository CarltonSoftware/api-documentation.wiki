Once you've familiarised yourself with the API documentation you'll want to start writing some code to communicate with the API.  Being a RESTful api, you're able to write in any language that is capable of making HTTP requests and can interpret JSON.

We strongly recommend that you make use of an API client within your code, in order to simplify the integration process.  You can choose to develop your own API client, or use one of the two that we've already developed.

### API Client (lite) ###
Our light-weight API client can be downloaded from https://github.com/CarltonSoftware/api-documentation/blob/master/examples/php-curl/helpers/ApiClient.class.php.  The lightweight API client allows a developer to make simple GET/POST/PUT requests to the API, with all of the complicated authentication and headers being handled automatically.
```php
// new curl request
$client = new ApiClient(APIURL, '', APIKEY, APISECRET);

try {

	$res = $client->get('/property', array('fields' => 'id', 'pageSize' => '9999'));
	$properties = $res->response;

	var_dump($properties);

} catch(Exception $e) {

}
```