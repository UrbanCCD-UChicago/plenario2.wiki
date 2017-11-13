# Data Model

![data-model](https://user-images.githubusercontent.com/4360430/32682541-e9808d82-c63a-11e7-8cfe-fc3cc9b9fddb.png)

The core of the data model lies in two schemas: _users_ and _metas_. Plenario will now pin ownership directly to contributors of datasets so that updates, changes, ingest failures or other events and notifications happen automatically. The metadata that these users maintain are the supplemental blocks on which the datasets derive their indices and searchability.

## Users

While `username`s are going to be required, we will not force a _real user name_ policy. We encourage contributors to use their real names, in conjunction with their organization and role, to help identify them and promote the authenticity of the datasets they provide.

There are a handful of additional flags: `is_active`, `is_trusted` and `is_admin`. Users should *never* be deleted, only marked as inactive. _Trusted_ users are users known to Plenario admins and have established a level of trust, so that they can circumvent typical vetting of dataset submissions and changes.

Beyond that, this is a standard user schema.

## Metas

This is the schema that defines the general information about a dataset: its source, description, and other parsing information is stored here.

Metadata is publicly readable. All information contained and related to metadata (other than the owner's email address) can be viewed. Metadata can only be update by their owner or admins.

One thing to note is that the `slug` field is not a traditional slug -- we are opting to use a machine generated short token to help uniquely identify datasets via the API. For example, if we have a data set named `Chicago 311 Calls - Tree Trimming 2017` the slug would be massive; rather we would prefer a shorter identifier. The slugs will be transparent and available to all users.

## Data Set Fields and Data Set Constraints

Dataset fields are straight forward: for a given CSV source, the `name` field is the column header, the `type` is the type of data in the column (text, float, date, etc) and the `opts` field is for database field options (typically `default null`).

Constraints are built up by identifying a single field or a group of fields that uniquely identify a row. *We will be enforcing idempotency in the datasets.* Usually, this will be a primary key: for example, if there is a field named something like `event_id` that is guaranteed in the source to be unique, we can safely apply a constraint using that field. Alternatively, if the data set lacks a single identifiable field, a group of fields can be used: typically we would apply a combination of a timestamp and at least one other field like location or user/reporter id.

## Virtual Date and Point Fields

The _virtual_ fields are used to build machine parsed dates and points for dataset indexing. If a dataset contains fields for longitude and latitude, we can automatically add a trigger to the database that will read those fields and construct an additional `Point` field on the dataset and parse each row for the values needed to fulfill that additional field. The same can be applied for dates that are broken down across multiple fields.

### Points

The requirement to create a point field is either:

1. A single text field that can be lexically parsed as coordinates: e.g. `(1.233456, 2.34567)`; or
1. Two float fields that hold the longitude and latitude coordinates: e.g. `1.23456` and `2.34567`

A trigger will be created for the dataset to parse either option upon creation. Each new row added to the dataset will automatically have a computed `Point` field appended to it.

### Dates

The minimum requirement for a date field is a single field for the _year_ portion of a date. You are able to add values for the month, day, hour, minute and second values. If those values are not present, they will default to their minimum value: January 1st at Midnight (`year`-01-01 00:00:00). 

Similar to the point trigger, as rows are added a date field will be appended with the parsed date.

## ETL Jobs and Data Set Diffs

ETL Jobs are used to track the ingest process of a dataset. They're pretty plain.

As mentioned, datasets will now be idempotent. If an existing row in the database has a value change during a refresh, the difference will be stored so that users are able to roll back exports to a previously known state.

For example, if we have a dataset that contains a column `outcome` for a given event with expected values _pending_, _under investigation_, _under improvement_ and _rectified_, we could assume that a historical entry will change with time as updates are made to the source. In order to provide stability to users, we need to provide a means for them to roll back changes in their exported data. The obvious exception to this is new data -- if your query is for the current month, you should expect new data: e.g. if it's November 2017 and your timerange of the query is from the first to the thirtieth it's reasonable to see changes as the month progresses. However, if your query is for November 2016 (which at the time of writing was a year ago), you would not expect changes to be made to the rows. If a change did happen, we have a system of disclosing those changes and providing the export of them so that you could _fix_ your latest export.

## Export Jobs

Export Jobs are similar ETL Jobs - they track the progress of requested export data for users. Again, very vanilla.