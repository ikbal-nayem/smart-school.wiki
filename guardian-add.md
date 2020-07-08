URL = http://localhost:8000/api/account/guardian/add/

Request Type = `POST`

POST data model,
```JSON
{
    "first_name": "Test",
    "last_name": "Guardian",
    "account_type": "guardian",
    "guardian_personal_info": {
        "occupation": null,
        "gender": "female",
        "dob": null,
        "religion": null,
        "address": null,
        "email": "tg1@gmail.com",
        "facebook_url": null
    },
    "phone_numbers": [
        {
            "number": 123
        }
    ]
}
```