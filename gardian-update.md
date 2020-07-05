URL = http://localhost:8000/api/account/gardian/(username)/

Request Type = `PUT`

PUT data model,
```JSON
{
    "first_name": "Test",
    "last_name": "Gardian",
    "account_type": "gardian",
    "gardian_personal_info": {
        "occupation": null,
        "gender": null,
        "dob": null,
        "religion": null,
        "address": null,
        "email": "testgardian@email.com",
        "facebook_url": ""
    },
    "phone_numbers": [
        {
            "number": 123
        }
    ],
    "pictures": {
        "profile": "<uploaded-picture-path>",
    }
}
```
***
### leave information

URL = http://localhost:8000/api/account/gardian/(username)/leave/

Request Type = `POST`, `GET`

API get data model,
```JSON
{
    "is_left": false,
    "description": "Reason of leave",
    "date": "2020-07-05"
}

POST data would be in the same format, that will update the leave information.