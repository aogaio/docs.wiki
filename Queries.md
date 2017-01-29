# Basic Query

Retrieve multiple objects by sending a GET request to the class object without parameters.

`GET /classes/<className>`

The format of the returned value is : 
`````
{
  "results": [
    {
      "id": "string",
      "createdAt": "2017-01-29T10:30:36.708Z",
      "updatedAt": "2017-01-29T10:30:36.708Z",
      "param1" : "value1"
    }
  ]
}
`````
`GET /classes/<className>?<param1>=value&<param2>=value2`

# Query parameters

| parameters        | Description           | Data Type  | Example |
| ------------- |:-------------:| -----:| -----:|
| query      | the query is based on native ElasticSearch DSL Query | String | https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax |
| size      | the size of the document      |   int | size=10 |
| from | starting from page     |    int |  from=2 |
| fields | fields to show   |    Array |   |
| sort | fields to sort, default is `desc` sort mode, use `-` for `asc`  |    Array |   |
| explain | obsolete :   |    Boolean | `true` or `false`  |
| count | show counter   |    Boolean | `true` or `false`  |


## Tips

If you want to only count objects, use : 

`GET /classes/<className>?count=true&size=0&query=...`

