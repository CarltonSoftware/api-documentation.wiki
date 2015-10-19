This page explains how you can use the API to perform searches for properties.

# Basics #
All property searches are done via the 'property' endpoint

    http://<APIROOT>/property

Without any parameters, the API will output a paginated list of all properties in the API along with
information about the search that was performed. This includes the following
keys:
* searchId
* totalResults
* pageSize
* page
* nextPage
* previousPage
* filter
* orderBy
* results
* shortBreak

Most of these are self-explanatory. The results key contains an array of all the
properties returned.

# Filtering results #
It is possible to filter the results by a large number of attributes relating
to properties. This is done by passing in a list of one or more filter
keys and values as a parameter in the URL. To illustrate, get all properties
that allow pets:

    http://<APIROOT>/property?filter=pets=true

When an invalid filter is used an exception is thrown with error code 30005. This only applies to the name of the filter (the key) but not the value which is not checked.

## What filters can be used?
For a full list of available filters, simply request the root of the api (`GET /`) and look for the 
/->constants->searchTerms array.  This is a static list of all of the available filters which can be used in the api.

### Boolean filters
Attributes which are core to the property object will use true and false
as values as seen in the example above, however, other less used attributes
will use Y and N as values. This is an implementation inconsistency which
should be fixed in the future. See below for a full list of filter keys and
values.

### Numeric filters
Filter values can be slightly different when dealing with numeric attributes,
such as bedrooms. For example, we might want to search for properties with
four or more bedrooms. To accomplish this we use the greater-than sign:

    http://<APIROOT>/property?filter=bedrooms=>4

This can be done usin the less-than sign as well to search for less than four
bedroom properties and also with only the equal sign to search for properties
with exactly four bedrooms.  You can also search between values with the following syntax:

    http://<APIROOT>/property?filter=accommodates=2-4

This would return properties that sleep 2 to 4 people.

### String filters
String filters are quite straightforward in the sense that the format is just
key=value. To illustrate we search for a property by property reference:

    http://<APIROOT>/property?filter=reference=AW201

Note, the reference example below can also accept a comma separated list of
property references to return multiple results.

### Multiple filters
It is possible to group multiple filters by breaking them up with a colon.
There is no limit as to how many filters can be used, however, URLs cannot
exceed 2000 characters. To illustrate this we search for properties that
allow pets and have four or more bedrooms:

    http://<APIROOT>/property?filter=pets=true:bedrooms=>4

### OR Filters
It is also possible to filter a property with multiple values per filter. For example:

    http://<APIROOT>/property?filter=area=AREACODE1|AREACODE2

Or for attribute data:

    http://<APIROOT>/property?filter=ATTR01=1|2

### Filter Keys and Values ##
Here is a list of filter keys and their possible values. This does not include
special attributes which are set in TABS as there are too many of them and
they are not always the same between TABS installations.

**List of boolean filters**
This is a list of all boolean filters in the API. The rules regarding boolean
filters described above apply to these. Bear in mind that the values can be
true/false or Y/N.

Whether pets are allowed or not:

    http://<APIROOT>/property?filter=pets=true

Whether the property is promoted (featured) or not:

    http://<APIROOT>/property?filter=promote=true

Whether smoking is allowed or not:

    http://<APIROOT>/property?filter=smoking=true

Whether properties have a special offer or not:

    http://<APIROOT>/property?filter=specialOffer=true

**List of numeric filters**
This is a list of all numeric filters in the API. The rules regarding numeric
filters described above apply to these.

The number of people that the property accommodates:

    http://<APIROOT>/property?filter=accommodates=1

The number of bedrooms in the property:

    http://<APIROOT>/property?filter=bedrooms=1

The rating on the property:

    http://<APIROOT>/property?filter=rating=1

**List of string filters**
This is a list of all string filters in the API. The rules regarding string
filters described above apply to these.

The area the property is in, by the area code:

    http://<APIROOT>/property?filter=area=EDR

The location the property is in, by the location code:

    http://<APIROOT>/property?filter=location=HON

To filter via an attribute:

    http://<APIROOT>/property?filter=attr01=Y

**Note: The url http://APIROOT/ will return a list of available attribute codes and meanings**

The property reference:

    http://<APIROOT>/property?filter=reference=AW201

**Note: Using the reference filter will override all other filters including availability filters. It is best not to include this search in a general property search as it may cause unexpected results.**

The property name. This filter uses LIKE so partial matches are returned:

    http://<APIROOT>/property?filter=name=Mouse Cott

### Availability filters
One of the main filtering features is by property availability. To filter by
availability a from date must be provided along with an optional number of
nights and a to date. If no numer of nights is specified it will default to
seven (may vary between TABS installations in the future). Subsequently the to
date will default to the from date plus the number of nights. All dates are
in the format YYYY-MM-DD.

To illustrate this we search for properties which are available for 7 days
following 5th October 2012:

    http://<APIROOT>/property?filter=fromDate=2012-10-05

    http://<APIROOT>/property?filter=fromDate=2012-10-05:nights=7:toDate=2012-10-12

These two queries should return the same results as they are identical.

It is also possible to filter by properties which are available for a certain
amount of nights between two given dates where the difference between those
dates is greater than the amount of nights specified. To illustrate this we
filter by properties available for three days between 5th October 2012 and
25th October 2012:

    http://<APIROOT>/property?filter=fromDate=2012-10-05:nights=3:toDate=2012-10-25

When searching with dates, a searchPrice field will be returned in the brands node if it is possible to return a price.  Generally, if the period is less than 21 days or if the number of nights equals the days difference between the start and finish period, a price can be calculated (unless it is not allowed due to short break rules).

### Fuzzy Searching
By default the api will add fuzzy searching into a date search. This means that for any Saturday search, it will also pull in other properties with a different changeover day to maximise the yield of search results. For example; If a search is done for next saturday, the search will also bring in properties which changeover on the preceding Friday or the following Sunday providing they have availability for their respective period.

If this behaviour is not desired, you may alter this with a different fuzzy search.  You can provide an additional integer parameter 'plusMinus' which will provide additional flexibility to your search. For example:

    http://<APIROOT>/property?filter=fromDate=2012-10-05:nights=7:plusMinus=3

This would search for properties available for 7 nights starting between 2nd October 2012 and 8th October 2012.

Alternatively:

    http://<APIROOT>/property?filter=fromDate=2013-07-20:nights=3:plusMinus=0

This would search for properties available for 3 nights starting on and only on the 20th July 2013. More of an absolute availability search.  Generally, we would only recommend using a 0 - 3 day range (that is the range used by **tabs**), larger ranges can be used if needed.

One thing to note is that this search is ignoring **tabs** shortbreak rules to maximise the yield of the search results (this is opposite to the behavior in tabs).  If you wish to have the same availability to **tabs**, you must pass the 'shortBreakCheck' parameter as 'true' and the 'shortBreakOnly' flag as 'true'. For example:

    http://<APIROOT>/property?filter=fromDate=2013-07-20:nights=3:plusMinus=0&shortBreakCheck=true&shortBreakOnly=true

This would perform the previous search but also exclude properties who do not accept a short break in the   period specified. The only difference that this search has compared to **tabs** is that the minimum period to holiday is not respected.  Any cottages with a value set in the period applicable will appear in the search irrespective of when that search has occurred.

### Polygon filter (map draw)
The polygon filter is used to filter by the latitude and longitude of
properties within a polygon that a user has drawn on a map. This filter uses
the key polygon and takes in a comma separated list of coordinates. The
coordinates provided must be at least six (three pairs) since a polygon has
to have at least three corners. To illustrate we show an example of a polygon
with six coordinates (three pairs, three corners):

    http://<APIROOT>/property?filter=polygon=52.666,1.280,52.597,1.230,52.625,1.451

This will return all properties within that polygon on a world map.

## Pagination
Paginating search results is supported on the API level. This allows for
faster searches as not all results need to be gathered at once. The API
has a parameter called **page** which can be assigned a numeric value to
indicate which page to serve. There is also a parameter called **pageSize**
which is used to indicate how many properties should be returned per page.

The page parameter defaults to 1 if it is not specified and the pageSize
parameter defaults to 10 although this might be configurable in the future.

To illustrate this we create a request asking for page three of the API:

    http://<APIROOT>/property?page=3

And with 20 properties per page:

    http://<APIROOT>/property?page=3&pageSize=20

There is no limit on the page size but larger page sizes may take seconds to
generate.

### Sorting Results
It is possible to sort the properties returned by the API by a number of
attributes, see below for a list. One of the most commonly used sorting
methods is by price:

    http://<APIROOT>/property?orderBy=price

This will order the properties by their minimum price in ascending order. By
default sorting will be ascending. It is possible to specify whether the
results are sorted in ascending or descending order by appending _asc or _desc
to the value:

    http://<APIROOT>/property?orderBy=price_asc

    http://<APIROOT>/property?orderBy=price_desc

It is also possible to sort by multiple attributes by separating them with a
colon:

    http://<APIROOT>/property?orderBy=stars_desc:bedrooms_desc

The sorting values will be used in the order they are specified, in the
example above it would sort by star grading and then by bedrooms. There is no limit
to the number of values used to sort, however bear in mind that URLs cannot
exceed 2000 characters.

PLEASE NOTE: Ordering by price can not be combined with other attributes it will override any others specified.

**Some more examples**

Sort by price:

    http://<APIROOT>/property?orderBy=price_asc

    http://<APIROOT>/property?orderBy=price_desc

Sort by the number of people that can be accommodated by the property:

    http://<APIROOT>/property?orderBy=accom_asc

    http://<APIROOT>/property?orderBy=accom_desc

Sort by number of bedrooms:

    http://<APIROOT>/property?orderBy=bedrooms_asc

    http://<APIROOT>/property?orderBy=bedrooms_desc

Sort by rating:

    http://<APIROOT>/property?orderBy=stars_asc

    http://<APIROOT>/property?orderBy=stars_desc

Other order by keywords are:

* propref
* propname
* town    

## Persisting Searches
Every search has an ID assigned to it. If no ID is specified in the URL
parameter searchId, a new search ID is generated and returned in the body
of the search results keyed as searchID. To use an existing search ID we must
set the searchId parameter:

    http://<APIROOT>/property?searchId=3

The purpose behind this is that search results are randomly sorted without
overriding any sorting specified by the client. This is to avoid favouring
certain properties over others. Each search ID has its own random order of
properties and this information is stored to allow searching per client to
persist. Search ID is passed as an URL parameter to allow linking and
bookmarking of the results without modifying the order of results.

## Optimising Searches
In some instances it will be required to perform full searches of the property portfolio and return all of the results found (if perhaps an index is required into a third party piece of software).  Returning all of the property data in one request will be costly and will take time to do.  To speed this request up, a field parameter can be added to the request that can be configured to only return the fields that are required.  For example:

    http://<APIROOT>/property?pageSize=9999&fields=id:name:propertyRef

This request will return all properties but with only the id, name and property ref in the response data.  By ommitting images, attributes and descriptions makes the request significantly quicker.

## Using the short break filter
### Please note, this method is now deprecated.  Searching for short breaks is now covered in the 'plusMinus' filter part of the [fuzzySearch](https://github.com/CarltonSoftware/api-documentation/wiki/Performing-a-property-search#fuzzy-searching) above.  
Tabs has a configurable system for controlling short/non changeover day bookings.  This will mean you can restrict when customers can book.  To enable, add the filter 'shortBreak' with the following seven digit code:

    http://<APIROOT>/property?shortBreak=1111111

Each one of the above digits signifies what type of restriction you'd like to enable.  If you wish to disable it, replace the digit 1 with a 0. The following list represents the respective restriction:

1. Short-break is allowed as it spans the entirety of the period
2. Short-break is allowed as there are no SB restrictions on this week
3. Short-break is allowed as the holiday is longer than the minimum length
4. Short-break is allowed as holiday is within 'x' days
5. Short-break is not allowed as SB's are not allowed at all for this period
6. Short-break is not allowed as it is shorter than the minimum SB length
7. Short-break is not allowed as it is not within 'x' days

If you wish to only display properties that are only allowed to be booked within the period you've searched for, then the config option '1111000' would be used.

## Faceting results
Along with the ability to filter properties, the `/property/facet` endpoint provides a summary of a the total amount of properties for a given search. For example:

```
> GET /property/facet
< 
{
    	"area":{
		"COAST":1
	},
	"location":{
		"SOUTH":1
	},
	"changeDay":{
		"Saturday":6
	},
	"accommodates":{
		"10":1
	},
	"bedrooms":{
		"4":1
	},
	"rating":{
		"4":1
	},
	"pets":{
		"true":1,
		"false":0
	},
	"promote":{
		"true":1,
		"false":0
	},
	"specialOffer":{
		"true":1,
		"false":0
	},
	"attributes":{}
}
```

The facet search is compatible with all of the search endpoint filters too so you may provide the 'filter' parameter to reduce the facet set before it starts summing data.

By calling the default facet end point, the search will return a count of all of the property combinations for all default facets.  To retrieve attribute facets, you will have to specify a list of attributes you wish to facet. For example:

```
> GET /property/facet?facetAttributes=ATTR01:ATTR04
< 
{
    	"area":{
		"COAST":1
	},
	"location":{
		"SOUTH":1
	},
	"changeDay":{
		"Saturday":6
	},
	"accommodates":{
		"10":1
	},
	"bedrooms":{
		"4":1
	},
	"rating":{
		"4":1
	},
	"pets":{
		"true":1,
		"false":0
	},
	"promote":{
		"true":1,
		"false":0
	},
	"specialOffer":{
		"true":1,
		"false":0
	},
	"attributes":{
		"ATTR01": 1,
		"Washing Machine": 1,
		"ATTR04": 1,
		"Broadband": 1
	}
}
	
```

As you can see from the example, specifying a colon separated list of attribute codes will return a corresponding list of attribute facets.