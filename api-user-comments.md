# User Comments

## Get User Comments

**Request:**
```javascript
"user_id": int,  // ID of the comments Author,
```
```
curl -i -X GET "http://localhost:8085/api/comments/stream/user/{i_id}/"
```

**Responses:**
Stream response will return stream of json chunks formatted as:
```
{"id": 1, ..., "parent_id": null}\n
```

**On Success**  
_Status Code_: 200  

Server will return a stream of json chunks.

```javascript
[
  {
    "id": int,  // Comment's ID
    "i_id": int, // Commented Instance ID
    "itype_id": int,  // Commented Instance Type ID
    "content": text,  // Comment's Content
    "created": datetime,  // Comment's create datetime
    "updated": datetime,  // Comment's latest updated datetime
    "parent_id": int,  // Parent Comment ID (null if parent is an instance)
  },
  {
    ...
  }
]
```

**On Error**
_Status Code_: 400, 403, 404
```javascript
{
  "error": error_title,
  "data_errors": {
     "var_name": error_code,
     ...
  }
}
```