# Extras within the tabs api

Once you start implementing the booking routes into your application, you will undoubtedly start thinking about which extras you may or may not wish to add as booking options.  These can vary from pets, cots and highchairs to annexes, welcome hampers - anything which the agency may require. Before you get started, it's good to discuss this with your agency first. 

Tabs has three different types of extras at its core.  _Inclusive_, _compulsory_ and _optional_.  **Inclusive** are detailed within the booking system but are included within the basic cost of the booking.  As a third party developer you needn't be concerned with managing these.  **Compulsory** extras are included within a new booking (i.e. when you call the POST /booking endpoint).  It's up to you if you wish to present these to customers.  Normally it is recommended to itemise the costs of the booking to the customer, details of these extras are included in the GET /booking/{bookingId} end point which you can use to achieve this. **Optional** extras are ones which you may be required to add controls for so that customers have the choice of adding these onto their booking.

## Requesting a list of optional extras
The OPTIONS /booking/{bookingId}/extra endpoint presents all of the extras (and their prices) available to the booking that has just been created.  This means that any PUT /booking/{bookingId}/extra/{extracode} request made will return an ok response.

### Restricting the customer choice
Some agencies may not want all extras available to the customer, or indeed, they may want to control how many of these extras can be booked at one time.  There isn't any standard configuration in tabs for this, so we would recommend creating a mapping from an attribute to extra.  This way the agency has a degree of control over the extra's available. Consider these cases:

#### Case 1
The Agency wants Cot, High chair, Travel cot and Stair gate available for properties which have them available for hire.  To do this, it would be recommended to create four boolean attributes in tabs, each one representing the item available.  If any of these are ticked, you can show that option as bookable within your booking process.

#### Case 2
The agency wants to offer linen, of varying amounts and varying types, such as King, Double and Single sheet.  For this, a number attribute would be better.  If the number is greater than zero, display your extra control.  The number will limit how many items can choose.  Alternatively, you could use the party size integer on the booking as your limit.

## Property specific extras
One thing to note is that tabs offers property specific extras.  This means that any agency can have a default price for an extra but offer the flexibility to properties who wish to be different.  For example, you may have a standard pet fee for £10 per week, but a handful of property owners want to charge, £20.  Have a property specific extra for this gives this flexibility.  As a developer, you don't need to do anything to enable this.  If an extra has a different price, it will be reflected in the price that's returned by the api.