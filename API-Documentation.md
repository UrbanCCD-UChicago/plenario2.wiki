# Plenario Version 2 API Specification

**Contents**

- [What Does the API Provide?](#what-does-the-api-provide)
- [What HTTP Specifics are Allowed?](#what-http-specifics-are-allowed)
  - [HTTP Version](#http-version)
  - [HTTP Verbs](#http-verbs)
  - [HTTP Request Headers](#http-request-headers)
- [Response Structure](#response-structure)
  - [Request/Response Example](#requestresponse-example)
- [List Endpoint](#list-endpoint)
  - [List Endpoint URL](#list-endpoint-url)
  - [GET List Requests](#get-and-head-list-requests)
    - [List Filters](#list-filters)
    - [List Ordering](#list-ordering)
  - [Truncated List Requests](#truncated-list-requests)
  - [Detailed List Requests](#detailed-list-requests)
- [Detail Endpoint](#detail-endpoint)
  - [Detail Endpoint URL](#detail-endpoint-url)
  - [GET and HEAD Detail Requests](#get-and-head-detail-requests)
    - [Detail Filters](#detail-filters)
  - [OPTIONS Detail Requests](#options-detail-requests)
- [Array of Things Endpoint](#aot-endpoint)
  - [AoT Endpoint URL](#aot-endpoint-url)
  - [GET and HEAD AoT Requests](#get-and-head-aot-requests)
    - [AoT Filters](#aot-filters)
  - [OPTIONS AoT Requests](#options-aot-requests)

## What does the API Provide?

The API provides the following read-only endpoints:

- A list endpoint for searching and paging through data set metadata,
- A detail endpoint for paging through a specific data set's records,
- And a specialized endpoint for paging through Array of Things data


## What HTTP Specifics are Allowed?

### HTTP Version

We currently support only HTTP/1.1.

### HTTP Verbs

We accept the following HTTP/1.1 verbs:

- `GET` will be accepted as a request verb for getting resources
- `HEAD` will be accepted as a request verb for getting resources and
  truncating the results to the first data object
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

## Response Structure

There are three possible keys at the top level of the response document:

- `meta`
- `errors`
- `data`

`errors` and `data` are mutually exclusive: If the request errs, then all
relevant error messages are returned as strings in an array under the
`errors` key. If the request succeeds, the resources are returned as objects
within an array under the `data` key.

`meta` contains meta information about the response. Its subfields are:

```json
{
  "links": {
    "current": "a self-referential link",
    "previous": "a link to the previous page of records",
    "next": "a link to the next page of records"
  },
  "query_params": {
    "page_size": "the maximum limit of records in a page",
    "page_number": "the current page number",
    "order_by": {
      "field": "direction"
    }
  },
  "counts": {
    "total_pages": "the total number of pages of records",
    "total_records": "the total number of records in all the pages",
    "data": "the number of records in the data portion of the response",
    "errors": "the number of errors in the errors portion of the response"
  }
}
```

**Note** that `query_params` will contain all parameters applied to the request.
`page_size`, `page_number` and `order_by` are the default minimum parameters
used.

### Request/Response Example

Let's assume we are sending a GET request to a detail endpoint on January 1st,
2018 and it's 10:45 AM UTC (you'll see why I'm being so specific in a moment).
We want all the records in the data set and we have no particular ordering in
mind. The simplest query we can make to get this started is:

```
GET /api/v2/data-sets/some-data-set
```

This basic request will use the default ordering, pagination and truncating
provided by data set. Let's assume the data set has a unique key `id`. The
default page size for the API is 500 records and requests without a specific
`page_number` default to the first page.

Our response would look like this:

```json
{
  "meta": {
    "links": {
      "current": "/api/v2/data-sets/some-data-set?page_size=500&page_number=1&order_by=id%3Adesc",
      "previous": null,
      "next": "/api/v2/data-sets/some-data-set?page_size=500&page_number=2&order_by=id%3Adesc"
    },
    "query_params": {
      "page_size": 500,
      "page_number": 1,
      "order_by": {
        "id": "desc"
      }
    },
    "counts": {
      "total_pages": 21,
      "total_records": 10032,
      "data": 500,
      "errors": null
    }
  },
  "data": [
    { ... },
    { ... },
    ...
  ]
}
```


## List Endpoint

The _List Endpoint_ of the API is where you will be able to search and page
through metadata about the data sets available through the API.

### List Endpoint URL

The URL for the list endpoint is:

```
/api/v2/data-sets
```

### GET List Requests

Using the `GET` verb, you will receive all records that satisfy your query.

#### List Filters

| Name        | Type                    | Default | Example   |
| ----------- | ----------------------- | ------- | --------- |
| time_range  | URL Encoded JSON String | null    | See Below |
| bbox        | URL Encoded JSON String | null    | See Below |

**Example Time Range Object**

```json
{
  "lower": "2017-01-01T00:00:00+00:00",
  "upper": "2018-12-31T23:59:59+00:00"
}
```

as an encoded string:

```
%7B%22lower%22%3A%222017-01-01T00%3A00%3A00%2B00%3A00%22%2C%22upper%22%3A%222018-12-31T23%3A59%3A59%2B00%3A00%22%7D
```

**Example BBox Object**

```json
{
  "type": "Polygon",
  "coordinates": [[
    [1, 2],
    [2, 2],
    [2, 1],
    [1, 1],
    [1, 2]
  ]],
  "srid": 4326
}
```

as an encoded string:

```
%7B%22type%22%3A%22Polygon%22%2C%22coordinates%22%3A%5B%5B%5B1%2C2%5D%2C%5B2%2C2%5D%2C%5B2%2C1%5D%2C%5B1%2C1%5D%2C%5B1%2C2%5D%5D%5D%2C%22srid%22%3A4326%7D
```

#### List Ordering

Ordering can be specified by using the `order_by` parameter. The default value
for ordering is by the constraints of the data set is descending order. This
can be overridden by specifying any field in the data set and a direction.

For example, if a data set has a unique constraint applied to it as:

```
(inspection_id, inspection_timestamp)
```

then the ordering applied to the data set would be (in SQL parlance):

```sql
ORDER BY
  inspection_id DESC,
  inspection_timestamp DESC
```

and the assumed parameter would be:

```
order_by=inspection_id%3Adesc&order_by=inspection_timestamp%3Adesc
```

noting that the form expected is `value:direction` and that we need to URL
encode the `:` as `%3A`.

To override this using another field (let's just say only the timestamp) in
ascending order, we would provide the following parameter to the URL:

```
order_by=inspection_timestamp%3Aasc
```

### Truncated List Requests

You can truncate the results of a query to the first object by appending the `@head` decorator
to the end of the list url:

```
GET /api/v2/data-sets/@head
```

```json
{
  "meta": {
    "links": {
      "current": "/api/v2/data-sets/@head",
      "previous": null,
      "next": null
    },
    "query_params": null,
    "counts": {
      "total_pages": 1,
      "total_records": 1,
      "data": 1,
      "errors": null
    }
  },
  "data": {
    "name": "The Data Set's Name",
    "slug": "the-data-set-slug",
    "id": "the data set's unique identifier",
    "link": "https://the.path/to/the/api/detail/endpoint/for/this/data/set",
    "owner": "Some User",
    "description": "A long form description of the data set",
    "attribution": "Information about the source of the data set",
    "source_url": "https://where.we/download/the/source/from",
    "source_type": "csv or json or whatever",
    "first_import": "an iso 8601 date time string",
    "latest_import": "an iso 8601 date time string",
    "next_import": "an iso 8601 date time string",
    "time_range": {
      "lower": "an iso 8601 date time string",
      "upper": "an iso 8601 date time string"
    },
    "bbox": {
      "type": "Polygon",
      "srid": 4326,
      "coordinates": [[
        ["lats", "longs"]
      ]]
    }
  }
}
```

### Detailed List Requests

Detailed requests can be made by appending the `@describe` decorator to the end of the
list url:

```
GET /api/v2/data-sets/@describe
```

The difference between this and a regular request is that the all of the information returned will be
fully expanded. This provides users with the choice between making lightweight requests that provides
a high level overview of each data object, and heavyweight requests that detail all of the nitty
gritty abstracted fields, database associations, and unique constraints.

```json
{
  "meta": {
    "links": {
      "current": "/api/v2/data-sets/@describe",
      "previous": null,
      "next": null
    },
    "query_params": null,
    "counts": {
      "total_pages": 1,
      "total_records": 1001,
      "data": 1001,
      "errors": null
    }
  },
  "data": [
    {
      "name": "The Data Set's Name",
      "slug": "the-data-set-slug",
      "id": "the data set's unique identifier",
      "link": "https://the.path/to/the/api/detail/endpoint/for/this/data/set",
      "owner": "Some User",
      "description": "A long form description of the data set",
      "attribution": "Information about the source of the data set",
      "source_url": "https://where.we/download/the/source/from",
      "source_type": "csv or json or whatever",
      "first_import": "an iso 8601 date time string",
      "latest_import": "an iso 8601 date time string",
      "next_import": "an iso 8601 date time string",
      "time_range": {
        "lower": "an iso 8601 date time string",
        "upper": "an iso 8601 date time string"
      },
      "bbox": {
        "type": "Polygon",
        "srid": 4326,
        "coordinates": [[
          ["lats", "longs"]
        ]]
      },
      "fields": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "type": "the postgres type of the field",
          "description": "what does the field contain"
        }
      ],
      "virtual_dates": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "year_field": "the id of the field this references to get a value for year",
          "month_field": "the id of the field this references to get a value for month",
          "day_field": "the id of the field this references to get a value for day",
          "hour_field": "the id of the field this references to get a value for hour",
          "minute_field": "the id of the field this references to get a value for minute",
          "second_field": "the id of the field this references to get a value for second",
        }
      ],
      "virtual_points": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "lat_field": "the id of the field this references to get a value for a latitude component",
          "lon_field": "the id of the field this references to get a value for a longitude component",
          "loc_field": "the id of the field this references to get a value for a full location string",
        }
      ],
      "unique_constraints": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "fields": [
            "some singly unique field",
            "or multiple fields that are unique together"
          ]
        }
      ]
    },
    { ... },
    ...
  ]
}
```

## Detail Endpoint

The _Detail Endpoint_ of the API is where you can page through the records of
a specific data set.

### Detail Endpoint URL

The URL for the detail endpoint is:

```
/api/v2/data-sets/:slug
```

where `:slug` is a unique identifier of the data set (provided in its metadata).
For example, if there is a data set named _Chicago Tree Trimming_ we could
reasonably expect its slug to be _chicago-tree-trimming_ and make requests
to `/api/v2/data-sets/chicago-tree-trimming`. Of course, we strongly recommend
getting slugs and URLs from either the list endpoint or directly from the
web app.

### GET and HEAD Detail Requests

Note that all parameters applicable in the _List Endpoint_ section described
above are applicable here as well.

#### Detail Filters

Any numeric field in the data set can be used as a filter.

| Operand | Query Operand |
| ------- | ------------- |
| >       | gt            |
| <       | lt            |
| ==      | eq            |
| >=      | ge            |
| <=      | le            |

The form expected is:

```
field=operand:value
```

where `field` is the name of the field to filter on, `operand` is the associated
value from the table above, and `value` is the filter value. **Note** that
this needs to be URL encoded, just like everything else -- the `:` in the form
is for clarification purposes.

For example, if we wanted to filter our results to only include records whose
`mold_count` field was greater than or equal to 80 we would use the following
parameter:

```
mold_count=ge&3A80
```

### OPTIONS Detail Requests

Options requests can be made using the `OPTIONS` verb to the detail endpoint,
or alternatively using the `GET` verb and supplying a meta resource `@describe`
to the end of the URL:

```
GET /api/v2/data-sets/:slug/@describe
```

The reason for supporting the additional GET request with a meta resource is to
make the API as accessible as possible -- while most API users will be just fine
using proper verbs and programmatically accessing and processing the data, we
also want to support less technically inclined users who typically only access
Internet available resources through a web browser.

The response to an OPTIONS request will be very similar to a GET or HEAD request
in that you will receive a response object with a `meta` key and either a
`data` or `errors` key:

```json
{
  "meta": {
    "links": {
      "current": "/api/v2/data-sets/@describe",
      "previous": null,
      "next": null
    },
    "query_params": null,
    "counts": {
      "total_pages": 1,
      "total_records": 1,
      "data": 1,
      "errors": null
    }
  },
  "data": [
    {
      "name": "The Data Set's Name",
      "slug": "the-data-set-slug",
      "id": "the data set's unique identifier",
      "link": "https://the.path/to/the/api/detail/endpoint/for/this/data/set",
      "owner": "Some User",
      "description": "A long form description of the data set",
      "attribution": "Information about the source of the data set",
      "source_url": "https://where.we/download/the/source/from",
      "source_type": "csv or json or whatever",
      "first_import": "an iso 8601 date time string",
      "latest_import": "an iso 8601 date time string",
      "next_import": "an iso 8601 date time string",
      "time_range": {
        "lower": "an iso 8601 date time string",
        "upper": "an iso 8601 date time string"
      },
      "bbox": {
        "type": "Polygon",
        "srid": 4326,
        "coordinates": [[
          ["lats", "longs"]
        ]]
      },
      "fields": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "type": "the postgres type of the field",
          "description": "what does the field contain"
        }
      ],
      "virtual_dates": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "year_field": "the id of the field this references to get a value for year",
          "month_field": "the id of the field this references to get a value for month",
          "day_field": "the id of the field this references to get a value for day",
          "hour_field": "the id of the field this references to get a value for hour",
          "minute_field": "the id of the field this references to get a value for minute",
          "second_field": "the id of the field this references to get a value for second",
        }
      ],
      "virtual_points": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "lat_field": "the id of the field this references to get a value for a latitude component",
          "lon_field": "the id of the field this references to get a value for a longitude component",
          "loc_field": "the id of the field this references to get a value for a full location string",
        }
      ],
      "unique_constraints": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "fields": [
            "some singly unique field",
            "or multiple fields that are unique together"
          ]
        }
      ]
    }
  ]
}
```


## AoT Endpoint

The _AoT Endpoint_ of the API is where you can isolate data sets and records
specific to the Array of Things project. AoT data sets have special attributes
associated with them so that we can exposed a more robust and powerful API.

### AoT Endpoint URL

the URL for AoT endpoint is:

```
/api/v2/aot
```

### GET and HEAD AoT Requests

Note that all parameters applicable in the _List Endpoint_ and _Detail Endpoint_
sections described above are applicable here as well.

#### AoT Filters

Data sets associated with Array of Things have special additional metadata
attached to them, and their data sets are relatively uniform. We can filter
results using the following:

| Key               | What it filters       |
| ----------------- | --------------------- |
| network           | Network name          |
| node              | Node identifier       |
| sensor            | Sensor name           |
| observation_type  | Observation key name  |

**Additional Information and Caveats**

Array of Things (AoT) is a generic name for devices that make environmental
observations and report those observations back to the central AoT repo. These
devices are known as _nodes_ and those nodes are roughly arranged by
_networks_. Networks are typically geographic areas -- city or region names.
Each node contains multiple _sensors_ that collect _observations_. The
sensors are uniquely identified by their manufactured serial (think Universal
Product Codes or UPCs). The observations are the simple name for the measurement
being taken -- e.g. temperature or humidity or barometric pressure. Observations
do not need to be, and in fact are not, unique to each sensor board -- for
example there are at least 3 boards that record temperature. Those readings
aren't necessarily the ambient temperature however -- you are encouraged to
read the documentation provided by the AoT team to learn what each
sensor/observation pair is actually measuring.

It is also important to note that not every node has the exact same sensor
configuration. AoT is an on-going, experimental scientific initiative and the
sensors deployed change over time and by demand of operating partners.

Furthermore, we must also note that an individual node may not report all of
its sensors' observations every single beat. This can be due to several factors
not limited to: the sensor erred, the network erred, the reported observation
exceeded a tolerance heuristic (we don't want to report that it's 900°C
outside), etc.

### OPTIONS AoT Requests

Options requests can be made using the `OPTIONS` verb to the AoT endpoint,
or alternatively using the `GET` verb and supplying a meta resource `@describe`
to the end of the URL:

```
GET /api/v2/aot/@describe
```

The reason for supporting the additional GET request with a meta resource is to
make the API as accessible as possible -- while most API users will be just fine
using proper verbs and programmatically accessing and processing the data, we
also want to support less technically inclined users who typically only access
Internet available resources through a web browser.

The response to an OPTIONS request will be very similar to a GET or HEAD request
in that you will receive a response object with a `meta` key and either a
`data` or `errors` key:

```json
{
  "meta": {
    "links": {
      "current": "/api/v2/data-sets/@describe",
      "previous": null,
      "next": null
    },
    "query_params": null,
    "counts": {
      "total_pages": 1,
      "total_records": 1001,
      "data": 1001,
      "errors": null
    }
  },
  "data": [
    {
      "name": "The Data Set's Name",
      "slug": "the-data-set-slug",
      "id": "the data set's unique identifier",
      "link": "https://the.path/to/the/api/detail/endpoint/for/this/data/set",
      "owner": "Some User",
      "description": "A long form description of the data set",
      "attribution": "Information about the source of the data set",
      "source_url": "https://where.we/download/the/source/from",
      "source_type": "csv or json or whatever",
      "first_import": "an iso 8601 date time string",
      "latest_import": "an iso 8601 date time string",
      "next_import": "an iso 8601 date time string",
      "time_range": {
        "lower": "an iso 8601 date time string",
        "upper": "an iso 8601 date time string"
      },
      "bbox": {
        "type": "Polygon",
        "srid": 4326,
        "coordinates": [[
          ["lats", "longs"]
        ]]
      },
      "fields": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "type": "the postgres type of the field",
          "description": "what does the field contain"
        }
      ],
      "virtual_dates": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "year_field": "the id of the field this references to get a value for year",
          "month_field": "the id of the field this references to get a value for month",
          "day_field": "the id of the field this references to get a value for day",
          "hour_field": "the id of the field this references to get a value for hour",
          "minute_field": "the id of the field this references to get a value for minute",
          "second_field": "the id of the field this references to get a value for second",
        }
      ],
      "virtual_points": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "lat_field": "the id of the field this references to get a value for a latitude component",
          "lon_field": "the id of the field this references to get a value for a longitude component",
          "loc_field": "the id of the field this references to get a value for a full location string",
        }
      ],
      "unique_constraints": [
        {
          "id": "the field's unique identifier",
          "name": "the name of the field",
          "fields": [
            "some singly unique field",
            "or multiple fields that are unique together"
          ]
        }
      ],
      "network": "some geographically important name",
      "nodes": [
        {
          "id": "the node's unique identifier",
          "sensors": [
            {
              "id": "the sensor's unique identifier",
              "observation_types": [
                "a", "list", "of", "observation", "types", "for", "this", "sensor"
              ]
            }
          ]
        }
      ]
    },
    { ... },
    ...
  ]
}
```
