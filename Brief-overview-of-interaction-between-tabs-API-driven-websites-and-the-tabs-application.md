This overview is intended to brief web developers, who are inexperienced in booking systems, on the ‘typical’ use of the **tabs** API within a **tabs** booking system environment.

## Bookings
After a web customer has identified the property/period that they require, they are required to complete the booking process which involves providing party details, adding any online extras such as linen that may be on offer, and depending how long it is until the holiday start date, make a deposit or full payment using a SagePay I-Frame. Though it is possible to take the payment directly from the card at this stage, usually the payment is put ‘on hold’ (i.e. a deferred payment) subject to booking approval. A free format notes area can be provided for customer input or for the developer to provide additional information to the **tabs** booking team. We would recommend that a confirmation email be sent to the customer confirming receipt of the information and that a booking confirmation will follow. 

Within the **tabs** application the operator/s will see each web booking request come in, the booking information, and **tabs** will identify whether the booking has been made by a customer that already exists.  At this stage the operator will determine whether the booking will be accepted. There may be a number of reasons why a booking would not be accepted. Given the party details the **tabs** operator may feel that the selected property is inappropriate. The **tabs** operator may be aware of other owner requirements that this booking doesn’t satisfy or the customer may be known to the owner or agency and may not be a desirable customer.

Once the booking and payment has been accepted and processed then **tabs** will send the deposit or balance confirmation and any other documentation that the agency desires.

## Availability
As bookings are taken in **tabs** and the website, each updates the other within two minutes. Though there is a potential of a duplicate booking, especially if the web customer or **tabs** operator takes a long time to complete a booking, a second check at the end of end of the process ensures that the requested property/period is still available.

## Payments
As well as accepting payments as part of the booking process above, it is possible to allow customers to login in to make an interim or balance payment for an existing booking. 

## Owner Login
A login facility can be provided for owners to check existing/forthcoming bookings for their property/ies and make their own bookings.

## Brochure Requests
Once a web customer has completed an online brochure request form the transaction will appear in **tabs** awaiting a **tabs** operator to process. **tabs** will highlight if the request belongs to an existing customer and when processed will create an address label and, if needed, a customer record.

## New Owner Enquiry
Some agencies have an online form that allows potential owners to provide some basic contact information and property information. This creates a transaction in **tabs** that allows the **tabs** operator to review before accepting and starting the owner enquiry process.