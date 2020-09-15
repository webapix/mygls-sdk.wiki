Validates parcel data for labels, adds valid parcel data to MyGLS's database, generates parcel numbers and
returns data for custom generating labels.

``` php
use GuzzleHttp\Client as HttpClient;
use Webapix\GLS\Client;
use Webapix\GLS\Models\Parcel;
use Webapix\Requests\GetPrintData;

$account = new DefaultAccount();

$parcel = (new Parcel)
    ->setClientNumber($account->clientNumber())
    ->setPickupAddress(<class that extends \Webapix\GLS\Contracts\Address>)
    ->setDeliveryInfo(<class that extends \Webapix\GLS\Contracts\Contact>);

$client = new Client(new HttpClient);

$request = new GetPrintData();
$request->addParcel($parcel);

/** @var \Webapix\GLS\Responses\GetPrintData $response */
$response = $client->on($account)->request($request);

if ($response->successfull()) {

    // get the parcels information: ParcelId, ParcelNumber ...
    $response->printLabelsInfo();

}
```