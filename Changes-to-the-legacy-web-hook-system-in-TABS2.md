Webhooks allow you to collect information about events as they happen in near real-time. Provide a URL to receive data about changes to data on the API.

## Subscribing

To subscribe to the webhooks just hit this endpoint giving it the url of your endpoint that is set up to receive notifications.

```
https://<APIROOT>/legacy/webhook/subscribe?url=<URL_OF_YOUR_ENDPOINT>&APIKEY=<YOURAPIKEY>&hash=<YOURAPIHASH>
```

We are using Amazon SNS to send out the notifications, more documentation can be found here - [Amazon SNS docs](http://docs.aws.amazon.com/sns/latest/dg/SendMessageToHttp.html)

Once you hit the subscribe endpoint, it will be sent a SubscriptionConfirmation message as below. You will need to hit the SubscribeURL to confirm your subscription.

```
POST / HTTP/1.1
x-amz-sns-message-type: SubscriptionConfirmation
x-amz-sns-message-id: 165545c9-2a5c-472c-8df2-7ff2be2b3b1b
x-amz-sns-topic-arn: arn:aws:sns:us-east-1:123456789012:MyTopic
x-amz-sns-subscription-arn: arn:aws:sns:us-east-1:123456789012:MyTopic:2bcfbf39-05c3-41de-beaa-fcfcc21c8f55
Content-Length: 1336
Content-Type: text/plain; charset=UTF-8
Host: example.com
Connection: Keep-Alive
User-Agent: Amazon Simple Notification Service Agent

{
  "Type" : "SubscriptionConfirmation",
  "MessageId" : "165545c9-2a5c-472c-8df2-7ff2be2b3b1b",
  "Token" : "2336412f37fb687f5d51e6e241d09c805a5a57b30d712f794cc5f6a988666d92768dd60a747ba6f3beb71854e285d6ad02428b09ceece29417f1f02d609c582afbacc99c583a916b9981dd2728f4ae6fdb82efd087cc3b7849e05798d2d2785c03b0879594eeac82c01f235d0e717736",
  "TopicArn" : "arn:aws:sns:us-east-1:123456789012:MyTopic",
  "Message" : "You have chosen to subscribe to the topic arn:aws:sns:us-east-1:123456789012:MyTopic.\nTo confirm the subscription, visit the SubscribeURL included in this message.",
  "SubscribeURL" : "https://sns.us-east-1.amazonaws.com/?Action=ConfirmSubscription&TopicArn=arn:aws:sns:us-east-1:123456789012:MyTopic&Token=2336412f37fb687f5d51e6e241d09c805a5a57b30d712f794cc5f6a988666d92768dd60a747ba6f3beb71854e285d6ad02428b09ceece29417f1f02d609c582afbacc99c583a916b9981dd2728f4ae6fdb82efd087cc3b7849e05798d2d2785c03b0879594eeac82c01f235d0e717736",
  "Timestamp" : "2012-04-26T20:45:04.751Z",
  "SignatureVersion" : "1",
  "Signature" : "EXAMPLEpH+DcEwjAPg8O9mY8dReBSwksfg2S7WKQcikcNKWLQjwu6A4VbeS0QHVCkhRS7fUQvi2egU3N858fiTDN6bkkOxYDVrY0Ad8L10Hs3zH81mtnPk5uvvolIC1CXGu43obcgFxeL3khZl8IKvO61GWB6jI9b5+gLPoBc1Q=",
  "SigningCertURL" : "https://sns.us-east-1.amazonaws.com/SimpleNotificationService-f3ecfb7224c7233fe7bb5f59f96de52f.pem"
  }
```

A typical request script would be:

```
<?php

$snsFullMessage = detectRequestBody();
if ($snsFullMessage && isset($snsFullMessage['SubscribeURL'])) {
    echo file_get_contents($snsFullMessage['SubscribeURL']);
    die();
} else if (is_array($snsFullMessage)) {
	// Do something with the response
}

/**
 * Return the post body
 * 
 * @return string
 */
function detectRequestBody() {
   $data = json_decode(file_get_contents('php://input'), true);
   if (JSON_ERROR_NONE !== json_last_error() || !is_array($data)) {
       throw new \RuntimeException('Invalid POST data.');
   }

   return $data;
}

```

## Notification Message
When using tabs2, the notification body will change to the following:

```
{
    "Type": 'Notification',
    "MessageId": "e2110c21-2c4b-536f-996e-5d74e8a04751",
    "TopicArn": "arn:aws:sns:eu-west-1...",
    "Message": {
        "entity": "Property", // Could be PropertyAvailability too
        "url": "https://XXXX.api.tabs-software.co.uk/property/XXXX",
        "action": "Update",
        "olddata": "",
        "newdata": {
            "id": 1, // The tabs2 property id
            "tabspropref": "ABC123" // The old tabs reference.  This is the property reference you will need to update your legacy cache
        }
    },
    "Timestamp": "2012-04-26T20:45:04.751Z",
    "SignatureVersion": "",
    "Signature": "0.38745900 1387092819",
    "UnsubscribeURL": "https://sns..."
}
```

Note the change of structure.  The property reference is now stored in Message->newdata->tabspropref and you should use this to then update any caches you have stored.  

### Entity Names
Below is a list of entity names which you will encounter when a web hook fires:
* Property
* PropertyAvailability
* Customer
* Owner
* Supplier
* TabsUser
* Booking
* BookingCustomer
* BookingExtra
* BrochureProperty
* Inspection
* PartySizePrice
* PartySizePricing
* Price
* PropertyBookingBrandInstruction
* PropertyBranding
* PropertyChangeDayTemplate
* PropertyCommission
* PropertyMarketingBrandGroupingValue
* PropertyOffice
* PropertyOwner
* PropertyOwnerPaymentTerms
* PropertySecurityDeposit
* PropertySecurityFeature
* PropertySupplierService
* Room
* RoomImage
* ServiceCharge
* ServiceChargeBookingEvent
* Target