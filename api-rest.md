# REST API

## Create Comment

**Request:**
```javascript
{
  "user_id": int,  // Author ID
  "itype_id": int,  // Instance Type ID: 0 or unspecified means "comment"
  "i_id": int,  // Instance ID
  "content": text,  // New Comment Text
}
```
```
curl -i -X PUT -H "Content-Type: application/json" -d '{creat_comment_json_data}' "http://localhost:8085/api/comment/"
```

**Responses:**

**On Success**
_Status Code_: 200
```javascript
{
  "id": int,  // Comment's ID
  "author_id": int,  // Comment's Author ID
  "itype_id": int,  // Commented's Instance Type ID
  "i_id": int, // Commented's Instance ID
  "content": text,  // Comment's Text
  "created": datetime,  // Comment's Create Date
  "updated": datetime,  // Comment's latest Updated Date
}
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

## Get Comment By ID

**Request:**
```
"id": int,  // ID of a comment that should be returned
```
```
curl -i -X GET "http://localhost:8085/api/comment/{id}/"
```

**Responses:**

**On Success**
_Status Code_: 200
```javascript
{
  "id": int,  // Comment's ID
  "author_id": int,  // Comment's Author ID
  "itype_id": int,  // Commented's Instance Type ID
  "i_id": int, // Commented's Instance ID
  "content": text,  // Comment's Text
  "created": datetime,  // Comment's Create Date
  "updated": datetime,  // Comment's latest Updated Date
}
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

# Update Comment

**Request:**
```
"id": int,  // id of the comment that should be updated
```
```javascript
{
  "user_id": int,  // Editor ID
  "content": text,  // Comment's new text
}
```
```
curl -i -X POST -H "Content-Type: application/json" -d '{update_comment_json_data}' "http://localhost:8085/api/comment/{id}/"
```

**Responses:**

**On Success**
_Status Code_: 200
```javascript
{
  "id": int,  // Comment's ID
  "author_id": int,  // Comment's Author ID
  "itype_id": int,  // Commented's Instance Type ID
  "i_id": int, // Commented's Instance ID
  "content": text,  // Comment's Text
  "created": datetime,  // Comment's Create Date
  "updated": datetime,  // Comment's latest Updated Date
}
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

# Delete Comment

**Request:**
```javascript
"id": int,  // id of the comment that should be updated,
```
```javascript
{
  "user_id": int,  // User ID
}
```
```
curl -i -X DELETE -H "Content-Type: application/json" -d '{delete_comment_json_data}' "http://localhost:8085/api/comment/{id}/"
```

**Responses:**

**On Success**
_Status Code_: 200
```javascript
{
}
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