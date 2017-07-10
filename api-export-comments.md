# Export Comments API

## Get the list of all previous user's export requests
**Request:**

```javascript
"user_id": int,  // id of the user,
```
```
curl -i -X GET "http://localhost:8085/api/comments/download/requests/{user_id}/"

```

**Responses:**

**On Success**  
_Status Code_: 200  

```javascript
[
  {
    "id": int,  // Request_id,
    "itype_id": int,  // Commented Instance Type ID (could be null if author_id is provided)
    "i_id": int,  // Commented Instance ID (could be null if author_id is provided)
    "author_id": int,  // Comment's Author ID (could be null id itype_id and i_id are provided)
    "start": datetime,  // Requested period start datetime (could be null),
    "end": datetime,  // Requested period end datetime (could be null),
    "fmt": int,  // Request Format: 0 = XML,
    "created": datetime,  // Request creation datetime,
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

## Download comments in specified format

**Request:**

```
"user_id": int,  // ID of the user which requested a report,
"itype_id": int,  // Commented Instance Type ID (could be null if i_id is null or i_id is a comment ID),
"i_id": int,  // Commented Instance ID (could be null if author_id is provided),
"autor_id": int,  // ID of the comments author (could be null if at least i_id is provided),
"start": unix timestamp (13 digits),  // Start datetime of the period
"end": unix timestamp (13 digits),  // End datetime of the period
"format": format of the file (XML by default and only XML is supported atm)
```
```
curl -i -X GET "http://localhost:8085/api/comments/download/{format}/?user_id={user_id}&itype_id={itype_id}&i_id={i_id}&author_id={author_id}&start={1234567890123}&end={1234567890123}"

```

**Responses:**

**On Success**  
_Status Code_: 200  

Server will return a stream of bytes from the previously generated file in the requested format.

```xml
<user_request>
  <request>
    <itype_id>1</itype_id>
    <i_id>1</i_id>
    <author_id>1</author_id>
  </request>
  <report>
    <root>
      <itype_id>1</itype_id>
      <i_id>1</i_id>
    </root>
    <comment>
      <id>2</id>
      <i_id>1</i_id>
      <itype_id>1</itype_id>
      <author_id>1</author_id>
      <content>test</content>
      <created>2017-07-10 06:57:29.581740+00:00</created>
      <updated>2017-07-10 06:57:29.581744+00:00</updated>
      <parent_id>None</parent_id>
    </comment>
    <comment>
      ...
    </comment>
  </report>
</user_request>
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