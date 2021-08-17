* [Settings](#settings)
* Payment Method
* Payment Statuses
* Email
* Support

Please configure these settings to make sure the communication from and to Mollie works correctly.

## Settings

### Mollie API
|Configuration|Required|Description|
|---|---|---|
|API key|YES|Enter the <code>api_key</code> of the website profile you want to use. The API key starts with <code>test_</code> or <code>live_</code>..|

### Mollie App
|Configuration|Required|Description|
|---|---|---|
|Client ID|NO|By registering your module as an App on the Mollie dashboard, you will unlock added functionalities. This is not required to use Mollie payments.|
|Client Secret|NO|By registering your module as an App on the Mollie dashboard, you will unlock added functionalities. This is not required to use Mollie payments.|
|Redirect URI|NO|Redirect URI in your mollie dashboard must match with this URI.|
|Mollie Connect|NO|When your Client ID and Secret have been saved, use this button to activate Connect via Mollie.|

### General
|Configuration|Default|Description|
|---|---|---|
|Show icons|No||
|Align icons|Left||
|Show message if payment is cancelled|No||
|Payment screen default language|Your store default language||
|Create shipment|Create shipment automatically upon order creation||
|Order Expiry Days|25||
|Payment Fee Tax Class|-||
|Single Click Payment|Disabled||
|Partial Refund|Disabled||
|Always pay with|Currency used in the store||
|Mollie components|Disabled||

### Custom CSS For Mollie Components
Use these fields to style the Mollie components fields to match your store template.

