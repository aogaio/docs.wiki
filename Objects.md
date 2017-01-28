# Objects

## Creating Objects

Create an object by sending a POST request to the `/classes` URL with the content of the object you want to create. The content is a JSON object. See example below:

`PUT /classes`

````
{
  "myFloat": 2.3,
  "myBoolean": true,
  "myDate": "2017-01-28T12:02:42.834Z",
  "myString": "Something ...",
  "myObject": { 
    "field1": "value1",
    "field2": "value2"
  },
  "myArray": ["val1", "val2", "valN"]
}
````

If the new object was successfully created an `id` and `createdAt` DateTime of the object freshly created will be returned with created code `201` as HTTP response:

````
{
  "id": "string",
  "createdAt": "2017-01-28T12:02:42.834Z"
}
````


## Retrieving Objects

Once you have created the object you can retrieve it by sending a GET request to the `/classes/<objectID>` URL with the object id.


`GET /classes/AVmepMy9x0Sc35SvsPUE`


If the object was found it will retrieve the object : 

`````
{
   "id":"AVmeyXFGavffWS8bRoob",
   "createdAt":"2017-01-14T21:01:58.931Z",
   "ok":1
}
`````

otherwise a `404` Not Found message will be returned:

`````
{
   "message" : "Object AVmeyXFGavffWS8bRoobd was not found",
   "code" : 404
}
`````
## Updating Objects

To change an object that already exists, send a PUT request to the classe URL. Only specified fields will be updated.

`PUT /classes/AVmepMy9x0Sc35SvsPUE`

If you want to update an existed field :
`````
{
   "ok": 23
}
`````

adding a new field is allowed as well :
`````
{
   "ok": 23,
   "valid": true  
}
`````

Fields like `id`, `createdAt`, `updatedAt` are protected and by consequence ignored.

Specific actions have been designed to simplify the modification.
Usage : 
`````
"fieldName": {
  "__action": "{ActionName}",
  "objects": Array,
  "counter" : Number
}
`````

### Counters

Aoga allows you to increment a number field automatically. If you want to increment a number by 2 : 
`````
{
  "__action": "Increment",
  "counter": 2
}
`````

To decrement use the same action `Increment` with a negative Number, i.e. decrement by 4 : 
`````
{
  "__action": "Increment",
  "counter": -4
}
`````

### Arrays
To help manipulation of array storage, there are multiple action types for that : 

*   `Add` appends the given array of objects to the end of an array field.
*   `AddUnique` adds only the given objects which aren't already contained in an array field to that field. The position of the insert is not guaranteed.
*   `Remove` removes all instances of each given object from an array field.

To add an unique value into the array field : 
`````
{
  "__action": "AddUnique",
  "objects": ["test", "test", "test2"]
}
`````
Only "test" and "test2" will be added if not present yet.

### Deleting Fields
To remove any un-used field : 
`````
{
  "__action": "DeleteField"
}
`````

🔥 To prevent security leak, further improvement are needed and will be considered during the next release.

## Deleting Objects

## Batch Operations

Batch operations is not supported yet.


## Data Types