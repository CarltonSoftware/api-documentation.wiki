The tabs booking system allows an agency to add special offers onto properties in order to reduce the price of particular holidays.  This special offer data is available via the API in a number of ways.

## Finding Properties with Special Offers
You are able to get a list of properties that have special offers on using the specialOffer filter

```
http://<APIROOT>/property?filter=specialOffer=true
```

The specialOffer filter can also be combined with other filters in order to return more specific searches. eg.

```
http://<APIROOT>/property?filter=specialOffer=true&accommodates=2
```

More examples are available on the [Performing-a-property-search](https://github.com/CarltonSoftware/api-documentation/wiki/Performing-a-property-search) page