# Objects

## Creating Objects

Create an object by sending a POST request to the class URL with the content of the object you want to create. The content is a JSON object. See example below:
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

The response will be as below, `id` and `createdAt` DateTime of the object freshly created :

````
{
  "id": "string",
  "createdAt": "2017-01-28T12:02:42.834Z"
}
````