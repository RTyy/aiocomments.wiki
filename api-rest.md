# REST API

## Create Comment

**Request:**
```json
{
  "user_id": user_id,
  "itype_id": instance_type_id,  # 0 or unspecified means "comment"
  "i_id": instance_id,
  "content": comment_content,
}
```
```
curl -i -X PUT -H "Content-Type: application/json" -d "{creat_comment_json_data}" http://local.server.com/api/comment/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
{
  "id": comment_id,
  "author_id": author_id,
  "itype_id": instance_type_id,  # 0 or unspecified means "comment"
  "i_id": instance_id,
  "content": comment_content,
  "created": comment_create_date,
  "updated": comment_update_date,
}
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

## Get Comment By ID

**Request:**
```
  "id": comment_id,
```
```
curl -i -X GET http://local.server.com/api/comments/{id}/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
{
  "id": comment_id,
  "author_id": author_id,
  "itype_id": instance_type_id,  # 0 or unspecified means "comment"
  "i_id": instance_id,
  "content": comment_content,
  "created": comment_create_date,
  "updated": comment_update_date,
}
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

# Update Comment

**Request:**
```
  "id", comment_id,  # id of the comment that should be updated,
```
```json
{
  "user_id": user_id,
  "content": comment_new_content,
}
```
```
curl -i -X POST -H "Content-Type: application/json" -d "{update_comment_json_data}" http://local.server.com/api/comment/{id}/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
{
  "id": comment_id,
  "author_id": author_id,
  "itype_id": instance_type_id,  # 0 or unspecified means "comment"
  "i_id": instance_id,
  "content": comment_content,
  "created": comment_create_date,
  "updated": comment_update_date,
}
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

# Delete Comment

**Request:**
```
  "id", comment_id,  # id of the comment that should be updated,
```
```json
{
  "user_id": user_id,
}
```
```
curl -i -X DELETE -H "Content-Type: application/json" -d "{delete_comment_json_data}" http://local.server.com/api/comment/{id}/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
{
}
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