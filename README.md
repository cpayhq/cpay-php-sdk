# cpay-php-sdk

```
$client = new ClientApi(new CpaySDKBaseOptions());
```

## Protected checkout charges

On CPAY environments that support protected checkout, create a charge with `access=protected` in the query.
Keep the returned `id` and `accessToken` together in your server-side payment record.

```php
$checkout = $client->publicCheckout;
$charge = $checkout->createChargeByCheckout($checkoutIdentifier, [
    'access' => 'protected',
    'clickId' => $orderReference,
]);

$info = $checkout->chargeInfo($charge['id'], [], $charge['accessToken']);
```

Pass the token as the last argument to `chargeInfo`, `saleTokenChargeInfo`, `updateCustomerDetailByCharge`,
or `createWalletByCharge`. For direct HTTP clients, send the token in `X-Checkout-Access-Token`.
Protected customer-details updates return the charge `id`. Recover the merchant order reference from your payment record
or the payment webhook. The webhook keeps the same charge ID and order correlation.

To open a protected charge in the hosted checkout, use the normal charge page for its type and append
`#accessToken=<token>`. Share the complete link only with the intended payer.
Checkout accepts the link and keeps access in the browser tab for subsequent requests and reloads.
To reopen the charge in a different tab or browser, use the complete link or choose **Copy link** on the charge page.
Reusable checkout links and WooCommerce payment redirects still create a fresh charge when the payer opens them.

Omit the token when resuming an existing legacy charge during the compatibility window.
Move direct clients to protected creation before CPAY ends support for legacy creation.
