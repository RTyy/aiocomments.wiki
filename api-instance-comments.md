# Instance Comments

## Get first level comments for the instance

**Request:**
```javascript
"itype_id": int,  // Root Instance Type ID
"i_id": int, // Root Instance ID
"last_id": int,  // id of the last (the eldest comment from the previous request),
"limit": int,  // number of comments should be returned
```
```
curl -i -X GET "http://localhost:8085/api/comments/list/{itype_id}/{i_id}/"
curl -i -X GET "http://localhost:8085/api/comments/list/{itype_id}/{i_id}/{limit}/"
curl -i -X GET "http://localhost:8085/api/comments/list/{itype_id}/{i_id}/{limit}/{last_id}/"
```

**Responses:**

**On Success**
_Status Code_: 200
```javascript
[
  {
    "id": int,  // Comment's ID
    "author_id": int,  // Comment's Author ID
    "content": text,  // Comment's Content
    "created": datetime,  // Comment's create datetime
    "updated": datetime,  // Comment's latest updated datetime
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

## Get children comments tree

**Request:**
```javascript
"itype_id": int,  // Root Instance Type ID
"i_id": int, // Root Instance ID
```
```
curl -i -X GET "http://localhost:8085/api/comments/tree/{i_id}/{itype_id}/"
curl -i -X GET "http://localhost:8085/api/comments/stream/tree/{i_id}/{itype_id}/"
```

**Responses:**  
Stream response will return stream of chunks with json-styled strings formatted as:
```
{"id": 1, ..., "parent_id": null}\n
```

**On Success**
_Status Code_: 200
```javascript
[
  {
    "id": int,  // Comment's ID
    "itype_id": int,  // Commented Instance Type ID
    "i_id": int, // Commented Instance ID
    "author_id": int,  // Comment's Author ID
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

## Get the branch of comments

**Request:**
```
  "itype_id": instance_type_id,  # id of the instance type (0 or unspecified = comment),
  "i_id": instance_id,  # id of the instance,
```
```
curl -i -X GET "http://localhost:8085/api/comments/branch/{i_id}/"
curl -i -X GET "http://localhost:8085/api/comments/branch/{i_id}/{itype_id}/"
```

**Responses:**

**On Success**
_Status Code_: 200  
_if root is a comment_
```javascript
{
  "root": {
    "id": int,  // Comment's ID
    "itype_id": int,  // Commented Instance Type ID
    "i_id": int, // Commented Instance ID
    "author_id": int,  // Comment's Author ID
    "content": text,  // Comment's Content
    "created": datetime,  // Comment's create datetime
    "updated": datetime,  // Comment's latest updated datetime
    "parent_id": int,  // Parent Comment ID (null if parent is an instance)
  },
  "comments": [
    {
      "id": int,  // Comment's ID
      "itype_id": int,  // Commented Instance Type ID
      "i_id": int, // Commented Instance ID
      "author_id": int,  // Comment's Author ID
      "content": text,  // Comment's Content
      "created": datetime,  // Comment's create datetime
      "updated": datetime,  // Comment's latest updated datetime
      "parent_id": int,  // Parent Comment ID (null if parent is an instance)
    },
    {
      ...
    }
  ]
}
```

_if root is an instance_
```javascript
{
  "root": {
    "id": int,  // Comment's Intance ID (tree_id)
    "itype_id": int,  // Commented Instance Type ID
    "i_id": int, // Commented Instance ID
  },
  "comments": [
    {
      "id": int,  // Comment's ID
      "itype_id": int,  // Commented Instance Type ID
      "i_id": int, // Commented Instance ID
      "author_id": int,  // Comment's Author ID
      "content": text,  // Comment's Content
      "created": datetime,  // Comment's create datetime
      "updated": datetime,  // Comment's latest updated datetime
      "parent_id": int,  // Parent Comment ID (null if parent is an instance)
    },
    {
      ...
    }
  ]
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