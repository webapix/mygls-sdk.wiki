Changes COD amount for specific parcel.

``` php
use GuzzleHttp\Client as HttpClient;
use Webapix\GLS\Client;
use Webapix\Requests\ModifyCod;

$account = new DefaultAccount();

$client = new Client(new HttpClient);

$request = new ModifyCod(123456789, 987654321, 1000);

/** @var \Webapix\GLS\Responses\ModifyCod $response */
$response = $client->on($account)->request($request);

if ($response->successfull()) {
    // COD value updated successfully
}
```