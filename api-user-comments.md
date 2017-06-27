# User Comments

## Get User Comments

**Request:**
```
  "user_id": user_id,  # id of the comments author,
```
```
curl -i -X GET http://local.server.com/api/comments/user/{i_id}/

```

**Responses:**

**On Success**  
_Status Code_: 200  

Server will return a stream of json chunks.

```json
[
    {
      "id": 1,  # comment id
      "content": comment_content,
      "created": comment_create_date,
      "updated": comment_update_date,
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
