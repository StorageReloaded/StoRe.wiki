## General
It's madatory to provide the following http headers **in every request** (unless stated otherwise):
* ``Content-Type: application/json``
* ``Accept: application/json``

You most likely need to include the ``X-StoRe-Session: abcd1234`` header for restricted content.

The server responses with the status code 400 (Bad Request)
when the client sends unparsable data e.g. an invalid json body.

## GET /api/auth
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
The session id always contains 8 alphanumeric characters (a-z + 0-9).
```json
{
	"session_id": "abcd1234"
}
```

#### 401 Login Failed
Your username or password was incorrect.
No response body is provided.

## Items
```json
{
    "id": 36543547,
    "name": "TestItem",
    "description": "TestItem please ignore",
    "image": "http://IP/PATH/img.png",
    "location": "Lager 1, B5",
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

## Tags 
```json
[
    {"id": 1, "name": "test-tag", "color": 345156, "icon": 24 /* optional*/ }
]
```
