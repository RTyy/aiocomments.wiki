# User Comments

## Get User Comments

**Request:**
```
  "user_id": user_id,  # id of the comments author,
```
```
curl -i -X GET http://local.server.com/api/comments/user/{i_id}/
curl -i -X GET http://local.server.com/api/comments/stream/user/{i_id}/
```

**Responses:**
Stream response will return stream of json chunks formatted as:
```
{"id": 1, ..., "parent_id": null}\n
```

**On Success**  
_Status Code_: 200  

Server will return a stream of json chunks.

```json
[
    {
      "id": 1,  # comment id
      "i_id": 1, # instance_id,
      "itype_id": 2,  # instance type id
      "content": "some content",
      "created": "2017-06-29T16:09:42.347Z",
      "updated": "2017-06-29T16:09:42.347Z",
      "parent_id": null,
    },
    {
      ...
    }
]
```

**On Error**
_Status Code_: 400, 403, 404
```json
{
  "error": error_title,
  "data_errors": {
     "var_name": error_code,
     ...
  }
}
```
