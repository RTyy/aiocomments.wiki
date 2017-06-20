# Instance Comments

## Get the first level comments for the instance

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
{
  "comments": [
    {
      "id": comment_id,
      "user_id": author_id,
      "content": comment_content,
      "create_date": comment_create_date,
      "update_date": comment_update_date,
    },
    {
      ...
    }
  ]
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

## Get children comments tree

**Request:**
```
  "itype_id": instance_type_id,  # id of the instance type (0 or unspecified = comment),
  "i_id": instance_id,  # id of the instance,
```
```
curl -i -X GET http://local.server.com/api/comments/tree/{i_id}/{itype_id}/
```

**Responses:**

**On Success**
_Status Code_: 200
```json
{
  "comments": [
    {
      "id": comment_id,
      "user_id": author_id,
      "content": comment_content,
      "create_date": comment_create_date,
      "update_date": comment_update_date,
      "comments": [
        {
          "id": comment_id,
          "user_id": author_id,
          "content": comment_content,
          "create_date": comment_create_date,
          "update_date": comment_update_date,
          "comments": [
            ...
          ],
        }
      ],
    },
    {
      ...
    }
  ]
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
```json
{
  "comments": [
    {
      "id": comment_id,
      "user_id": author_id,
      "content": comment_content,
      "create_date": comment_create_date,
      "update_date": comment_update_date,
      "comments": [
        {
          "id": comment_id,
          "user_id": author_id,
          "content": comment_content,
          "create_date": comment_create_date,
          "update_date": comment_update_date,
          "comments": [
            ...
          ],
        }
      ],
    },
    {
      ...
    }
  ]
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
