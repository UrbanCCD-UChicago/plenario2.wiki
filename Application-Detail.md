# Changes to the Application

Plenario is making a massive departure and is being rewritten in [Elixir](https://elixir-lang.org/) using the [Phoenix framework](http://phoenixframework.org/).

The idea behind this is: _The monolith is dead, long live the monolith_. There are many issues with the current application that are easily remedied with Elixir:

- Python is slow (people who know me will laugh because I always argue that Python is fast enough -- which it is for most things -- and that the network is slow), especially when it comes to the overhead of mapping database results to full blown objects with all the other ORM overhead attached to them
- Asynchronicity just isn't there (ignoring the async library which doesn't work with Django or Flask and the _aio-*_ community libs which, to me, are just NodeJS in Python and that's a nonstarter), and the workarounds are difficult to administer and properly scale
- Microservices are great, but only if you have 100 engineers and 20 ops people

What we get with Elixir is a language that compiles fast, runs on the [Erlang/OTP stack](http://learnyousomeerlang.com/what-is-otp), gives us concurrency, asynchronicity and supervisor trees natively, is purely functional therefore skips the overhead and ceremony of traditional ORMs, and is able to be composed in a microservice fashion without the operational costs of typical microservice architecture. 

In short, we can _simulate_ a many node architecture, with each node performing a discrete task, on a single server running under a single supervisor process.

# Detail

![plenario-detail](https://user-images.githubusercontent.com/4360430/32683182-ef37ea32-c63e-11e7-9efe-67caf2599795.png)

# Lib Packages / Namespaces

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
- emails requester