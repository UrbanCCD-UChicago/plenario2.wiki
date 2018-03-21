# Plenario API Version 2 Specification

The 2.0 version of the Plenario API is a **read only API**. Any additive
or mutative actions must be done via the web application.

## Contents

- [What does the API need to provide?](#what-does-the-api-need-to-provide)
- [What can I do with the API and what can I expect as a response?](#what-can-i-do-with-the-api-and-what-can-i-expect-as-a-response)
  - [HTTP Version](#http-version)
  - [HTTP Verbs](#http-verbs)
  - [HTTP Request Headers](#http-request-headers)
  - [Response Structure](#response-structure)
    - [Request/Response Examples](#requestresponse-examples)
  - [Request Parameters and Queries](#request-parameters-and-queries)
    - [Caveats](#caveats)
- [The Search Endpoint](#search-endpoint)
  - [Search URL](#search-url)
  - [Search Parameters](#search-parameters)
    - [Time Based Searches](#time-based-searches)
    - [Geo-bound Searches](#geo-bound-searches)
  - [Search Example](#search-example)
- [The Data Set List Endpoint](#the-data-set-list-endpoint)
  - [Data Set List URL](#data-set-list-url)
  - [List Parameters](#list-parameters)
  - [List Example](#list-example)
- [Data Set Detail Endpoints](#data-set-detail-endpoints)
  - [Data Set Detail URL](#data-set-detail-url)
  - [Data Set Detail Verbs](#data-set-detail-verbs)
  - [Data Set Detail Requests](#data-set-detail-requests)
    - [Detail GET Example](#detail-get-example)
    - [Detail HEAD Example](#detail-head-example)
    - [Detail OPTIONS Example](#detail-options-example)

## What does the API need to provide?

- A search endpoint
- A data set list endpoint
- Data set detail endpoints
- Specialized Array of Things specific endpoints

We also will provide meta capabilities via `OPTIONS` requests. See below.

## What can I do with the API and what can I expect as a response?

### HTTP Version

We currently support only HTTP/1.1.

### HTTP Verbs

We accept the following HTTP/1.1 verbs:

- `GET` will be accepted as a request verb for getting resources
- `HEAD` will be accepted as a request verb for getting the first
  resource of a set
- `OPTIONS` will be accepted as a request verb for getting metadata about
  endpoints and resources

All other request types will be rejected with `405 Method Not Allowed`.

### HTTP Request Headers

The following headers have provisional acceptance and support:

- `Accept` declares the format of response data; currently we only
  support responses in `application/json`
- `Accept-Charset` asks for the format of response text; currently we only
  support responses in `UTF-8`
- `Accept-Language` asks for responses to be in a given language; currently
  we only support `en-US`

_Regarding response data format (Accept):_
In the future we may support other response types (such as XML or YAML),
although right now we do not have any specific plans to do so. It will be
driven by demand from our clients.

_Regarding response charsets (Accept-Charset):_
In the future we may support other character encodings other than UTF-8.
For the time being, there doesn't seem to be a compelling argument for anything
else, but that doesn't mean that some day we may need to support UTF-16 for
example.

_Regarding response languages (Accept-Language):_
In the future, we may add translation abilities for some internal aspects of
the system: error messages would be the most likely first candidate. This
will be largely driven through community support.

### Response Structure

There are three possible keys at the top level of the response document:

- `meta`
- `errors`
- `data`

`errors` and `data` are mutually exclusive: If the request errs, then all
relevant error messages are returned as strings in an array under the
`errors` key. If the request succeeds, the resources returned are objects
within an array under the `data` key.

`meta` contains meta information about the request. it's subfields are:

- `current` is a self-referential link to the current response
- `previous` is a link to the previous page of results; nullable
- `next` is a link to next page of results; nullable
- `page_number` is the page number of the results; nullable, but defaults to `1`
  for list endpoints
- `page_size` is the maximum number of resources contained in `data`; nullable,
  but defaults to `500` for list endpoints
- `page_count` is the number of pages of results; nullable, but given for list
  endpoints
- `queries` is an object that contains applied queries, filters and ordering
  applied to the data set; nullable
- `queries.timestamp_field` is used to designate the field used to time box
  the results
- `queries.max_timestamp` is the value used to cap timestamps
- `results_count` is the total number of data results that can be paged through
- `data_size` is the number of documents contained in `data`
- `error_size` is the number of error messages contained in `errors`

`queries.max_timestamp` and `queries.timestamp_field` are used to constrain
results returned. They are necessary for reliably paginating results. Since data
sets are continuously updated in the background, it's possible that while paging
through a result set more documents can be added to the table, thus breaking the
expected pagination. These values are easily abstracted away by using the
_previous_ and _next_ links provided in the response meta.
`queries.timestamp_field` has a designated default value supplied by the data
set owner. This can be overrriden in the request using any other timestamp
type field of the data set. `queries.max_timestamp` is the oldest timestamp
found in the results of the first query of the data set.

#### Request/Response Examples

For example, let's say we make the following request:

```
GET https://dev.plenar.io/api/v2/data-sets/some-slug
```

and it succeeds with the following body:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/some-slug?page_number=1&page_size=500&timestamp_field=timestamp&max_timestamp=2018-01-01T12:23:34Z&order_by=timestmap%3Adesc",
    "previous": null,
    "next": "https://dev.plenar.io/api/v2/data-sets/some-slug?page_number=2&page_size=500&timestamp_field=timestamp&max_timestamp=2018-01-01T12:23:34Z&order_by=timestmap%3Adesc",
    "page_number": 1,
    "page_size": 500,
    "page_count": 2,
    "queries": {
      "timestamp_field": "timestamp",
      "max_timestamp": "2018-01-01T12:23:34Z",
      "order_by": {
        "timestamp": "desc"
      }
    },
    "results_count": 538,
    "data_size": 500,
    "error_size": 0
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```

we could parse the response `data` and use the meta `next` link to get the
next page of results:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/some-slug?page_number=2&page_size=500&timestamp_field=timestamp&max_timestamp=2018-01-01T12:23:34Z&order_by=timestmap%3Adesc",
    "previous": "https://dev.plenar.io/api/v2/data-sets/some-slug?page_number=1&page_size=500&timestamp_field=timestamp&max_timestamp=2018-01-01T12:23:34Z&order_by=timestmap%3Adesc",
    "next": null,
    "page_number": 2,
    "page_size": 500,
    "page_count": 2,
    "queries": {
      "timestamp_field": "timestamp",
      "max_timestamp": "2018-01-01T12:23:34Z",
      "order_by": {
        "timestamp": "desc"
      }
    },
    "results_count": 538,
    "data_size": 38,
    "error_size": 0
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```

and if for whatever reason we decided to try for page 3:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/some-slug?page_number=3&page_size=500&timestamp_field=timestamp&max_timestamp=2018-01-01T12:23:34Z&order_by=timestmap%3Adesc",
    "previous": null,
    "next": null,
    "page_number": 3,
    "page_size": 500,
    "page_count": 2,
    "queries": {
      "timestamp_field": "timestamp",
      "max_timestamp": "2018-01-01T12:23:34Z",
      "order_by": {
        "timestamp": "desc"
      }
    },
    "results_count": 0,
    "data_size": 0,
    "error_size": 1
  },
  "errors": [
    "the page you requested exceeds the maximum page number for this data set"
  ]
}
```

### Request Parameters and Queries

The following parameters can, and should, be attached to detail endpoint
requests:

- `page_number` to specify which page of results should be returned
- `page_size` to specify the maximum number of results to provide in a page
- `timestamp_field` names the _timestamp_ field to use for boxing results
- `max_timestamp` provides the upper limit of values for the timestamp field
- `order_by` to specify ordering preference

All of these can be omitted on an initial request and their default and/or
computed values will be supplied in the `current` and `next` meta links.

Additionally, you can provide these filters to narrow your results:

- `time_range` to specify an explicit acceptable time range of results; applied
  to the field named in `timestamp_field`
- `point_field` is similar to _timestamp field_ in that is specifies a field to
  be used when requesting data in a specific geometry; it has a default
  designation for the data set provided by the data set owner
- `bbox` to specify an explicit acceptable geometric shape that all results
  must reside within; applied to the field named in `point_field`

#### Caveats

When `page_number` exceeds the maximum page number for a data set, given the
size of the pages and the number of records in the database, it will return
an error (as exemplified above).

`page_size` has an implicit minimum value of 1 and a maximum value of 1000. If
you request a page size outside these bounds the request will err.

`timestamp_field` has a default value set by the data set owner. Other fields
may exist that are _timestamps_ as well, and you can explicitly request to
use those fields, but you should note that **those fields are not indexed**
and could severely degrade the response time of your query.

We compute `max_timestamp` typically on the first run of a query (when you would
initially request the base detail endpoint). You should never override this
value.

`point_field` has a designated default value. Other fields may exist that are
_GEOM_ types for the data set, and you can explicitly request to use those
fields, but you should note that **those fields are not indexed** and could
severely degrade the response time of your query.

`bbox` must be a URL encoded GEOJSON or WKT string **Polygon**. All
other values will result in errors.

For example, if you had a bounding box of:

```json
{
  "type": "Polygon",
  "coordinates": [[
    [1, 2],
    [2, 2],
    [2, 1],
    [1, 1],
    [1, 2]
  ]]
}
```

You could compress and stringify it as

```json
"{\"type\":\"Polygon\",\"coordinates\":[[[1,2],[2,2],[2,1],[1,1],[1,2]]]}"
```

and then URL encode it as

```
%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B1%2C2%5D%2C%5B2%2C2%5D%2C%5B2%2C1%5D%2C%5B1%2C1%5D%2C%5B1%2C2%5D%5D%5D%7D
```

`order_by` is an array parameter (meaning it can be used multiple times). Its
format should be `{field name}:{desc|asc}` and should be URL encoded.

For example, if you wanted to order the results by _timestamp_ in descending
order and by _inspector id_ in ascending order, you could add the following
queries to your URL:

```
?order_by=timestamp%3Adesc&order_by=inspector%20id%3Aasc
```

Noting that `%3A` is the escape code for `:` and `%20` to escape the `<space>`
in `inspector id`.

## The Search Endpoint

The search endpoint allows users to specify a time range and/or a bounding
box to find data sets.

### Search URL

The search URL responds to `GET` requests at `/api/v2/search`. For example:

```
GET https://dev.plenar.io/api/v2/search?starts=blah&ends=blah&bbox=blah
```

### Search Parameters

You can search by a starting time, a time range, a bounding box, or a
combination of a bounding box and either a start time or time range.

#### Time Based Searches

To limit search results whose data falls within a specific time range, you have
two options:

1. specify `starts` and `ends`
1. specify only `starts`, with an implicit `ends` being _now_

Both options require an ISO 8601/IETF 3339 formatted date time string -- that
is it must conform to the following:

```
YYYY-MM-DDThh:mm:ssZ
```

where:

- `YYYY` is the four digit year,
- `MM` is a zero-padded two digit month,
- `DD` is a zero-padded two digit day,
- `T` is a literal t used to divide the date from the time,
- `hh` is a zero-padded two digit hour in 24 hour format
  (e.g. _13_ for _1 PM_),
- `mm` is a zero-padded two digit minute,
- `ss` is a zero-padded two digit second, and
- `Z` can either be a literal z or a fully extended timezone offset
  (e.g. _+05:00_ for _Central Daylight Savings Time_ or _Eastern Standard Time_
  given timezone changes).

For example, the current time of writing this document is March 19th, 2018 at
4:10 PM CDT. To express this in 8601 format, I would use:

```
2018-03-19T16:10:00+05:00
```

When added as parameter, be sure to URL encode it. The example above after
encoding look like:

```
2018-03-19T16%3A10%3A00%2B05%3A00
```

**Beware** that any given bounds are inclusive of the dates given.

#### Geo-bound Searches

To limit search results whose data falls within a specific geometric shape, you
must specify a bounding box. The bounding box must be a URL encoded
GEOJSON or WKT string **Polygon**. All other values will result in errors.

For example, if you had a bounding box of:

```json
{
  "type": "Polygon",
  "coordinates": [[
    [1, 2],
    [2, 2],
    [2, 1],
    [1, 1],
    [1, 2]
  ]]
}
```

You could compress and stringify it as

```json
"{\"type\":\"Polygon\",\"coordinates\":[[[1,2],[2,2],[2,1],[1,1],[1,2]]]}"
```

and then URL encode it as

```
%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B1%2C2%5D%2C%5B2%2C2%5D%2C%5B2%2C1%5D%2C%5B1%2C1%5D%2C%5B1%2C2%5D%5D%5D%7D
```

### Search Example

Here is an example of a search request and response:

```
GET https://dev.plenar.io/api/v2/search/starts=2017-08-03T00%3A00%3A00Z&end=2017-12-23T59%3A59%3A59Z&bbox=%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B1%2C2%5D%2C%5B2%2C2%5D%2C%5B2%2C1%5D%2C%5B1%2C1%5D%2C%5B1%2C2%5D%5D%5D%7D
```

would produce:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/search/starts=2017-08-03T00%3A00%3A00Z&end=2017-12-23T59%3A59%3A59Z&bbox=%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B1%2C2%5D%2C%5B2%2C2%5D%2C%5B2%2C1%5D%2C%5B1%2C1%5D%2C%5B1%2C2%5D%5D%5D%7D",
    "previous": null,
    "next": null,
    "page_number": 1,
    "page_size": 500,
    "page_count": 1,
    "queries": {
      "starts": "2017-08-03T00:00:00Z",
      "ends": "2017-12-23T59:59:59Z",
      "bbox": {
        "type": "Polygon",
        "coordinates": [[
          [1, 2],
          [2, 2],
          [2, 1],
          [1, 1],
          [1, 2]
        ]]
      }
    },
    "results_count": 12,
    "data_size": 12,
    "error_size": 0
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```

## The Data Set List Endpoint

If running a search is too targeted for your tastes and you'd like to
thumb through our catalog, then you're in luck! Similar to paging through
detail results (covered below), you can list out data sets and page through
them.

### Data Set List URL

The data set list endpoint responds to `GET` requests at `/api/v2/data-sets`.

### List Parameters

You may specify ordering of data sets via the `order_by` parameter. Accepted
values for ordering are:

- `id` (the default value)
- `name`
- `first_import`
- `latest_import`
- `next_import`

Just as in the examples above, you specify the key and the direction as a URL
encoded string (`:desc` or `:asc`):

```
/api/v2/data-sets?order_by=next_import%3Adesc
```

for `next_import:desc` or _next import in descending order_.

### List Example

Here is an example of data set list request and response:

```
GET https://dev.plenar.io/api/v2/data-sets?order_by=next_import%3Adesc&page_size=10
```

would produce the result:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets?order_by=next_import%3Adesc&page_size=10&page=1",
    "previous": null,
    "next": "https://dev.plenar.io/api/v2/data-sets?order_by=next_import%3Adesc&page_size=10&page=2",
    "page_number": 1,
    "page_size": 10,
    "page_count": 4,
    "queries": {
      "order_by": {
        "next_import": "desc"
      }
    },
    "results_count": 38,
    "data_size": 10,
    "error_size": 0
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```

## Data Set Detail Endpoints

Data set detail endpoints exist to extract information for individual data sets.
Unlike _searching_ and _data set listing_, the endpoints give you the actual
records of the data set, not the metadata about it.

### Data Set Detail URL

The data set detail endpoints are constructed as:

```
/api/v2/data-sets/{the slug value of the data set}
```

So, for example, if we have a data set named _Array of Things Chicago_, the
slug value for the data set would be `array-of-things-chicago` and you would
access its data at:

```
/api/v2/data-sets/array-of-things-chicago
```

Slugs and links to detail endpoints are given when you search or list data sets.

### Data Set Detail Verbs

The detail endpoints respond as follows:

- `GET` executes a full query and list of the records to page through (more on
  this below)
- `HEAD` executes a query and returns the first record
- `OPTIONS` provides rich metadata about the data set (more information below)

### Data Set Detail Requests

When you send a GET request to the detail endpoint of a data set, you will
receive a response that contains metadata about the request and records in a
`meta` key, and records in a `data` key.

Records are returned as paginated results, defaulting to 500 per page. You can
request a specific page size up to 1000 records at a time. The ordering of
the results defaults to descending order based on the unique key(s) of the data
set, but is also optionally available to be requested.

You may also filter results based on time range and bounding box (see examples
above for format).

#### Detail GET Example

In the following examples, let's say we have a data set named _Array of Things
Chicago_ with a slug `array-of-things-chicago`; fields defined as

| Field Name   | Postgres Type |
| ------------ | ------------- |
| node_id      | text          |
| timestamp    | timestamptz   |
| latitude     | float         |
| longitude    | float         |
| observations | jsonb         |

We have a _virtual point field_ that combines `latitude` and `longitude` into a
single, parseable geometric point; we have a unique key for the data set that
targets the `node_id` and `timestamp` fields.

Request:

```
GET https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago
```

Response:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago?page_size=500&page-number=1&order_by=node_id%3Adesc&order_by=%3Adesc&timestamp_field=timestamp&max_timestamp=2018-03-21T12%3A21%3A00Z",
    "previous": null,
    "next": "https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago?page_size=500&page-number=2&order_by=node_id%3Adesc&order_by=%3Adesc&timestamp_field=timestamp&max_timestamp=2018-03-21T12%3A21%3A00Z",
    "page_number": 1,
    "page_size": 500,
    "page_count": 149,
    "queries": {
      "timestamp_field": "timestamp",
      "max_timestamp": "2018-03-21T12:21:00Z",
      "order_by": {
        "node_id": "desc",
        "timestamp": "desc"
      }
    },
    "results_count": 74123,
    "data_size": 500,
    "error_size": 0
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```

Like the list endpoint request, this applies a _timestamp field_ and _max
timestamp_ to preserve result windows.

#### Detail HEAD Example

Using the same model as above, if we requested the same endpoint using the
_HEAD_ verb we would get a similar result, although it would be truncated to
only the first record of the data set:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago?page_size=1&page_number=1&order_by=node_id%3Adesc&order_by=%3Adesc&timestamp_field=timestamp&max_timestamp=2018-03-21T12%3A21%3A00Z",
    "previous": null,
    "next": null,
    "page_number": 1,
    "page_size": 1,
    "page_count": 1,
    "queries": {
      "timestamp_field": "timestamp",
      "max_timestamp": "2018-03-21T12:21:00Z",
      "order_by": {
        "node_id": "desc",
        "timestamp": "desc"
      }
    },
    "results_count": 74123,
    "data_size": 1,
    "error_size": 0
  },
  "data": [
    { ... }
  ]
}
```

#### Detail OPTIONS Example

If we were to make an _OPTIONS_ request to the endpoint:

```
OPTIONS https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago
```

or

```
GET https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago/@describe
```

We would expect a response:

```json
{
  "meta": {
    "current": "https://dev.plenar.io/api/v2/data-sets/array-of-things-chicago/%40describe",
    "previous": null,
    "next": null,
    "page_number": 1,
    "page_size": 1,
    "page_count": 1,
    "queries": null,
    "results_count": 1,
    "data_size": 1,
    "error_size": 0
  },
  "data": [{
    "name": "Array of Things Chicago",
    "slug": "array-of-things-chicago",
    "owner": "Vince Forgione",
    "description": "Observations made by the Array of Things Network in the Chicagoland region.",
    "attribution": "Array of Things Project, Argonne National Laboratory, University of Chicago, City of Chicago",
    "time_range": {
      "lower": "2017-01-01T00:00:00Z",
      "upper": "2018-03-21T12:21:00Z"
    },
    "bbox": {
      "type": "Polygon",
      "coordinates": [[
        [1, 2],
        [2, 2],
        [2, 1],
        [1, 1],
        [1, 2]
      ]]
    },
    "first_import": "2017-01-01T00:03:01Z",
    "latest_import": "2018-03-21T12:23:02Z",
    "next_import": "2018-03-21T12:28:02Z",
    "refresh_rate": "minutes",
    "refresh_interval": 5,
    "record_count": 74123,
    "fields": [
      {
        "name": "node_id",
        "type": "text",
        "description": "the node's unique identifier"
      },
      {
        "name": "timestamp",
        "type": "timestamptz",
        "description": "the timestamp of the recorded observations"
      },
      {
        "name": "latitude",
        "type": "float",
        "description": "the latitude component of the node's location"
      },
      {
        "name": "longitude",
        "type": "float",
        "description": "the longitude component of the node's location"
      },
      {
        "name": "observations",
        "type": "jsonb",
        "description": "the observations recorded by the node at the given timestamp"
      }
    ],
    "virtual_dates": null,
    "virtual_points": [
      {
        "name": "vpf_some long nonsensical string",
        "latitude_field": "latitude",
        "longitude_field": "longitude"
      }
    ],
    "unique_constraints": [
      {
        "name": "uc_some long nonsensical string",
        "fields": [
          "node_id", "timestamp"
        ]
      }
    ]
  }]
}
```
