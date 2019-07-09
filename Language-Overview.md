# Basics
RESTore is YAML-esque, and allows for an easy to read syntax.
Files are broken into three parts:
  1. Output Declaration
  2. Model Definition
  3. Method Definition

# Output Declaration
Files start with "imports" at the top that define the four main pieces of the API:
  1. The target language
  2. The target database
  3. The Content-Type
  4. The base href for the api

```
with language as 'JavaScript/Node'
with database as 'PostgreSQL/pg'
with format as 'JSON'
with baseHref as '/api/v1/todo/'
```

The first three `with` statements are pulling in plugins on top of RESTore in order to determine just how to create the database wrapper, and the output file.

# Model Definition
Models are defined using a `define` statement followed by a dictionary of key-value pairs.
```
define model 'todo-list' as
  id: uuid,
  name: string
```
The built in data types are `uuid`, `string`, `number`, and `bool`. These types have analogs in the specified database, and will translate over, but you can also use any data type specified by your database.

This will create a table in our SQL database (or rather an table entry in a .sql file for loading into a database) called `todo_list` and an endpoint in our API at `/todo-list`.
If you want some more control over the endpoint, you can give it a different name like so:
```
define model 'todo-list' at endpoint '/lists/' as
  id: uuid,
  name: string
```

# Method Definition
Finally, we define the HTTP methods allowed on the various endpoints that we have.
The methods are defined with an `allow` statement:
```
allow for model 'todo-list' methods
  ...
```

Within the `allow` block, we can define what the parameters on the endpoint will be, and what from the body the endpoint should parse out.

## Reading a model
Typically, we want to provide some sort of GET by id. 
To do this, we specify parameters by
```
  ...
  read 
    with params 'id',
  ...
```

## Reading all models of a certain type
If you want to provide a `GET` with all models for whatever type, you can just simply add a `read all` statement in your `allow` block.
```
  ...
  read all
  ...
```

### Querying on a `read all` (Experimental)
You can generate a `read all` endpoint with query parameters by adding a `with query ...` like so:
```
  ...
  read all
    with query 'name[contains]', 'price[is]'
  ...
```

### Paginating a `read all` (Experimental)
If size or request time is a concern, you can tell the API to use pagination for your endpoint via
```
  ...
  read all paged
  ...
```

## Creating a model
We can define what data our `create` endpoint will accept by
```
  ...
  create 
    with data 'name',
  ...
```
If you want to allow more data, just add the field name to the list
```
  ...
  create 
    with data 'name', 'id'
  ...
```

## Strict mode
By default, `create` requests will error out if the block specifies a field in the data but no that field is missing at runtime.
However, the API will accept extra data in this default mode.
If you want to prevent the API from allowing extra data in data-capable blocks such as `create` and `update`, you can specify `strict` via

```
  ...
  create strict
    with data 'name'
  ...
```
Now if the consumer tries to pass in something like
```json
{
  "data": "asdfqwer",
  "foo": "bar"
}
```
The API will error out with a 400.

## Responses
By default, the endpoint will return the whole model back regardless of the HTTP method. 
If you want more control over this, you can use the `returning` keyword.
```
  ...
  delete 
    with params 'id'
    returning 'id'
  ...
```
You can also be explicit, and use the `returning model` command for returning the whole model, or if you want to send back a `204 No Content`, `returning none`.

An entire endpoint definition would look like
```
allow for model 'todo-list' methods 
  read all
  read 
    with params 'id'
  create 
    with data 'name', 'id'
  update
    with data 'name'
  delete 
    with params 'id'
    returning 'id'
```

This would create a `GET`-capable endpoint that takes in an `id`, like `/lists/<id>`, a `POST`-capable endpoint that allows for the `name` and `id` to be sent, and so on.

RESTore understands the CRUD acronym and will map `create` to `POST`, `read` to `GET`, `delete` to `DELETE`, and `update` to `PUT`. If you want to use other methods, you can specify it with the `as` keyword.
For example, if you wanted your `update` to be a `PATCH`, not a `PUT`, you could specify
```
  ...
  update as PATCH
    with data 'name'
  ...
```