# Instance Comments

## Get first level comments for the instance

**Request:**
```
  "itype_id": instance_type_id,  # id of the instance type (0 or unspecified = comment),
  "i_id": instance_id,  # id of the instance,
  "last_id": last_comment_id,  # id of the last (the eldest comment from the previous request),
  "limit": number_of_comments_on_page,  # number of comments should be returned
```
```
curl -i -X GET http://local.server.com/api/comments/list/{itype_id}/{i_id}/
curl -i -X GET http://local.server.com/api/comments/list/{itype_id}/{i_id}/{limit}/
curl -i -X GET http://local.server.com/api/comments/list/{itype_id}/{i_id}/{limit}/{last_id}/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
[
    {
      "id": comment_id,
      "author_id": author_id,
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

## Get children comments tree

**Request:**
```
  "itype_id": instance_type_id,  # id of the instance type (0 or unspecified = comment),
  "i_id": instance_id,  # id of the instance,
```
```
curl -i -X GET http://local.server.com/api/comments/tree/{i_id}/{itype_id}/
curl -i -X GET http://local.server.com/api/comments/stream/tree/{i_id}/{itype_id}/
```

**Responses:**  
Stream response will return stream of chunks with json-styled strings formatted as:
```
{"id": 1, ..., "parent_id": null}\n
```

**On Success**
_Status Code_: 200
```json
[
    {
      "id": comment_id,
      "i_id": instance_id,
      "itype_id": instance_type_id,
      "author_id": author_id,
      "content": comment_content,
      "created": comment_create_date,
      "updated": comment_update_date,
      "parent_id": comment_parent_id,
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

## Get the branch of comments

**Request:**
```
  "itype_id": instance_type_id,  # id of the instance type (0 or unspecified = comment),
  "i_id": instance_id,  # id of the instance,
```
```
curl -i -X GET http://local.server.com/api/comments/tree/{i_id}/
curl -i -X GET http://local.server.com/api/comments/tree/{i_id}/{itype_id}/
```

**Responses:**

**On Success**
_Status Code_: 200  
_if root is a comment_
```json
{
  "root": {
      "id": comment_id,
      "i_id": instance_id,
      "itype_id": instance_type_id,
      "author_id": author_id,
      "content": comment_content,
      "created": comment_create_date,
      "updated": comment_update_date,
      "parent_id": comment_parent_id,
  },
  "comments": [
    {
      "id": comment_id,
      "i_id": instance_id,
      "itype_id": instance_type_id,
      "author_id": author_id,
      "content": comment_content,
      "created": comment_create_date,
      "updated": comment_update_date,
      "parent_id": comment_parent_id,
    },
    {
      ...
    }
  ]
```

_if root is an instance_
```json
{
  "root": {
      "id": comment_id,
      "i_id": instance_id,
      "itype_id": instance_type_id,
  },
  "comments": [
    {
      "id": comment_id,
      "i_id": instance_id,
      "itype_id": instance_type_id,
      "author_id": author_id,
      "content": comment_content,
      "created": comment_create_date,
      "updated": comment_update_date,
      "parent_id": comment_parent_id,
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