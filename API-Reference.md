# Methodes
## General
It's madatory to provide the following http headers **in every request** (unless stated otherwise):
* ``Content-Type: application/json``
* ``Accept: application/json``

You most likely need to include the ``X-StoRe-Session: abcd1234`` header for restricted content.

If you don't provide a session id and try to access restricted content
the server responds the this with an 401 (Unauthorized) status code (unless stated otherwise).

Error 403 occurs (general speaking) if you try to access restricted content and don't have
the right permissions to do so or the session id is simply invalid/expired.

The server responses with the status code 400 (Bad Request)
if the client sends unparsable data e.g. an invalid json body.

Unknown request methods result in server error code 501 (Not Implemented).

## GET /api/v1/auth
> Create a new session
### Request
```json
{
	"username": "foo",
	"password": "bar"
}
```

### Response
#### 200 Success
Your login request was successful.
The session id always contains 8 lower case alphanumeric characters (a-z + 0-9).
```json
{
	"session_id": "abcd1234"
}
```

#### 403 Login Failed
Your username or password was incorrect.

## DELETE /api/v1/auth
> Delete a session (logging out)

The server takes the session provided by the client in the ``X-StoRe-Session`` http header and destroys it.

### Response
#### 200 Success
Your now logged out.

## GET /api/v1/items
> Get a list of all the items
### Request
#### If-Modified-Since (optional)
To save some bandwidth you can specify this HTTP header to only send an http body when it's actually necessary.

### Response
#### 200 Success
The HTTP header ``Last-Modified`` contains the date of the most recent modification to an item.

Json array of [Item](#item)s

#### 204 No Content
No items are stored.

#### 304 Not Modified
No changes since the spcified date.

## GET /api/v1/item/<item_id>
> Get the specified item
### Request
#### If-Modified-Since (optional)
To save some bandwidth you can specify this HTTP header to only send an http body when it's actually necessary.

### Response
#### 200 Success
The HTTP header ``Last-Modified`` contains the date of the last modification to the item.

The body contains your specified [Item](#item).

#### 304 Not Modified
No changes since the spcified date.

#### 404 Not Found
The specified item couldn't be found.

## PUT /api/v1/item
> Create a new item
### Request
[Item](#item) datatype without ``item_id`` field.

### Response
#### 201 Created
```json
{
	"item_id": <item_id>
}
```

#### 404 Not Found
The request contained invalid data.
e.g. an unkown tag id.

## UPDATE /api/v1/item/<item_id>
> Update an existing item
### Request
[Item](#item) datatype without ``item_id`` field.

#### If-Unmodified-Since (optional)
If you wish to only update the item if it hasn't been modified.
Otherwise the server will forcefully overwrite the item. 

### Response
#### 200 Success
The item has been updated.

#### 409 Conflict
The item has been updated since the specified date.

#### 404 Not Found
The request contained invalid data.
e.g. an unkown tag id.

## DELETE /api/v1/item/<item_id>
> Delete the specified item
### Response
#### 200 Success
The item has been deleted.

#### 404 Not Found
The specified item couldn't be found.

## GET /api/v1/tags
> Get a list of all tags
### Response
#### 200 Success
Json array of [Tag](#tag)s

## PUT /api/v1/tag
> Create a new tag
### Request
[Tag](#tag) datatype without ``tag_id`` field.

### Response
#### 201 Created
```json
{
	"tag_id": <tag_id>
}
```

## UPDATE /api/v1/tag/<item_id>
> Update an existing tag
### Request
[Tag](#tag) datatype without ``tag_id`` field.

### Response
#### 200 Success
The tag has been updated.

#### 409 Conflict
This tag name already exists.

## DELETE /api/v1/tag/<tag_id>
> Delete the specified tag
### Response
#### 200 Success
The tag has been deleted.

#### 404 Not Found
The specified tag couldn't be found.

# Data types
## Item
```json
{
	"id": 36543547,
	"name": "TestItem",
	"description": "TestItem please ignore",
	"image": "http://IP/PATH/img.png",
	"location": 65,
	"tags": [1, 2],
	"amount": 25,

	"properties_custom": [
		{"id": 1, "name": "mein-wert", "value": "Hello World"},
		{"id": 2, "name": "Hello Dave", "value": 2001, "display_type": "range", "min": 1999, "max": 2005},
		{"id": 5, "name": "Mein EAN13", "value": 1568745165912, "display_type": "ean13"}
	],

	"properties_internal": [
		{"id": 3, "name": "price", "value": 32}
		{"id": 4, "name": "EAN13", "value": 1568745165976},
	],

	"attachments": {
		"doc1": "http://IP/PATH/file.ext"
	},

	"last_edited": 3165416541646341,
	"created": 3165416541646141
}
```

## Database
```json
{
	"id": 43,
	"name": "Shelter"
}
```

## Location
```json
{
	"id": 65,
	"name": "Shelf",
	"database": 43
}
```

## Tag
```json
{
	"id": 1,
	"name": "test-tag",
	"color": 345156,
	"icon": 24 /* optional*/
}
```
