URL = http://localhost:8000/api/guardian/search-list/

Request Type = `GET`

This URL will provide all Guardian list of 'username' and 'full_name'.

GET data model,
```JOSN
[
    {
        "username": "test",
        "full_name": "Test Guardian"
    },
    {
        "username": "test1",
        "full_name": "Test Guardian1"
    },
    {
        "username": "test2",
        "full_name": "Test Guardian2"
    }
]
```