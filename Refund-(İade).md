Create Paytr Gateway, set your merchant id, key and salt. You can get them from your Paytr panel.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Paytr");

$gateway->setMerchantId("000000");

$gateway->setMerchantKey("--------------");

$gateway->setMerchantSalt("---------------");

$gateway->setTestMode(true);

$options = [
    "transactionId" => "613b78f5b6cc3",
    "amount" => "13.34"
];

/** @var \Omnipay\Paytr\Message\RefundResponse $response */
$response = $gateway->refund($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Paytr\Models\RefundResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```