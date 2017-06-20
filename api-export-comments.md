# Export Comments API

## Get the list of all previous user's export requests
**Request:**

```
  "user_id": user_id,  # id of the user,
```
```
curl -i -X GET http://local.server.com/api/comments/downloads/{user_id}/

```


**Responses:**

**On Success**  
_Status Code_: 200  

Server will return a stream of json chunks.

```json
[
    {
      "id": request_id,
      "owner_id": request_owner_id,
      "i_type": instance_type_id,  # could be null if user_id was provided
      "i_id": instance_id,  # could be null if user_id was provided
      "user_id": author_id, # could be null id i_type and i_id where provided
      "start_date": beginning of the period,
      "end_data": ending of the period,
      "create_date": comment_create_date,
    },
    {
      ...
    }
]
```

## Download the user comments in specified format

**Request:**

```
  "user_id": user_id,  # id of the user,
  "format": format of the file (XML by default)
```
```
curl -i -X GET http://local.server.com/api/comments/download/{user_id}/{format}/

```

**Responses:**

**On Success**  
_Status Code_: 200  

Server will return a stream of bytes from the previously generated file in the requested format.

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

## Download the instance comments in specified format

**Request:**

```
  "itype_id": user_id,  # id of the instance type,
  "i_id": user_id,  # id of the instance,
  "format": format of the file (XML by default)
```
```
curl -i -X GET http://local.server.com/api/comments/download/{i_id}/{itype_id}/{format}/

```

**Responses:**

**On Success**  
_Status Code_: 200  

Server will return a stream of bytes from the previously generated file in the requested format.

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
