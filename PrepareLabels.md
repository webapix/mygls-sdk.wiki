Validates parcel data for labels and adds valid parcel data to MyGLS's database.

``` php
use GuzzleHttp\Client as HttpClient;
use Webapix\GLS\Client;
use Webapix\GLS\Models\Parcel;
use Webapix\Requests\PrepareLabels;

$account = new DefaultAccount();

$parcel = (new Parcel)
    ->setClientNumber($account->clientNumber())
    ->setPickupAddress(<class that extends \Webapix\GLS\Contracts\Address>)
    ->setDeliveryInfo(<class that extends \Webapix\GLS\Contracts\Contact>);

$client = new Client(new HttpClient);

$request = new PrepareLabels();
$request->addParcel($parcel);
// You can add multiple parcels

/** @var \Webapix\GLS\Responses\PrepareLabels $response */
$response = $client->on($account)->request($request);

if ($response->successfull()) {

    // get the parcels information: ParcelId, clientReference:

    /** @var \Webapix\GLS\Models\ParcelInfo[] $parcelsInfo */
    $parcelsInfo = $response->parcelInfoList();
    // $parcelsInfo[0]->parcelId;
    // $parcelsInfo[0]-> clientReference;
}
```