```php

//You need an account to use the GLS API.
//You need to use the correct API URL, for more information: https://github.com/webapix/mygls-sdk/wiki/Basic-usage
$account = new \Webapix\GLS\Models\Account(
    'https://api.test.mygls.hu/ParcelService.svc/json/',
    '100000001',
    'myglsapitest@test.mygls.hu',
    '1pImY_gls.hu'
);

//You need to create a Parcel object, this object contains the package and the delivery information

//Create the delivery address:
$deliveryAddress = new \Webapix\GLS\Models\Address(
    'John Doe',
    'HU',
    '2045',
    'Törökbálint',
    'Raktárvárosi',
    '1'
);
//Set the contact information
$deliveryAddress->setContactEmail('example@example.com');
$deliveryAddress->setContactName('John Doe');
$deliveryAddress->setContactPhone('+3630123456789');

//Create the pickup address, the address of place where courier pick up the shipment.
$pickupAddress = new \Webapix\GLS\Models\Address(
    'XY logistic',
    'HU',
    '2045',
    'Törökbálint',
    'Raktárvárosi',
    '1'
);
//Set the contact information
$pickupAddress->setContactEmail('example@example.com');
$pickupAddress->setContactName('John Doe');
$pickupAddress->setContactPhone('+3630123456789');

$parcel = (new \Webapix\GLS\Models\Parcel())
    ->setClientNumber('100000001')
    ->setDeliveryInfo($deliveryAddress)
    ->setPickupAddress($pickupAddress)
    ->setContent('Parcel info printed on label.');

//For more options please check the wiki: https://github.com/webapix/mygls-sdk/wiki/Create-a-parcel

//You need to send the request to the GLS
//We send the PrintLables request, so the GLS API will return the printable label pdf

$request = new \Webapix\GLS\Requests\PrintLabels();
$request->addParcel($parcel);

$client = new \Webapix\GLS\Client(new \GuzzleHttp\Client);

/** @var \Webapix\GLS\Responses\PrintLabels $response */
$response = $client->on($account)->request($request);

if ($response->successfull()) {

    // get the parcels information: ParcelId, ParcelNumber ...
    //$response->printLabelsInfo();

    // get the original response body (it's available for every requests)
    //$response->data();

    // show the pdf
    header('Content-Type: application/pdf');
    die($response->getPdf());
} 
 
die($response->errors()->firstErrorMessage());

```
