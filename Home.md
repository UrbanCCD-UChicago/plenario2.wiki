Welcome to the plenario2 wiki!

# data model

![data-model](https://user-images.githubusercontent.com/4360430/32682541-e9808d82-c63a-11e7-8cfe-fc3cc9b9fddb.png)


# black box

![black-box](https://user-images.githubusercontent.com/4360430/32682715-1813bb6e-c63c-11e7-8f1e-7fca43a09ca9.png)


# detail

![plenario-detail](https://user-images.githubusercontent.com/4360430/32683182-ef37ea32-c63e-11e7-9efe-67caf2599795.png)

# app packages

## /core

- provides schemas and business logic

`/schemas`: database mappers  
`/changesets`: database preparation functions  
`/actions`: business logic

## /api

- restful json api for metadata management
- rpc-ish json api with dsl for dataset search, exporting

`/controllers`: call `core.actions`  
`/views`: content negotiation

## /web

- explore datasets
- register users
- manage metadata

`/controllers`: call `core.actions`  
`/views`: render html

## /admin

- privileged admin interface for metadata, datasets, and jobs

`/controllers`: call `core.actions` and provide extended business logic  
`/views`: render html

## /etl_manager

- configures the scheduler
- runs etl tasks
- tracks tasks in database
- upserts data
- handles diffs on existing rows

## /export_manager

- runs tasks for exporting datasets and diffs to csv format
- uploads exported files to s3
- emails requestor