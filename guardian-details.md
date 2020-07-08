URL = http://localhost:8000/api/account/guardian/(username)/

Request Type = `GET`

API Example,
```JSON
{
    "username": "testguardian",
    "first_name": "Test",
    "last_name": "Guardian",
    "account_type": "guardian",
    "guardian_personal_info": {
        "occupation": null,
        "gender": "female",
        "dob": null,
        "religion": null,
        "address": null,
        "email": "testguardian@gmail.com",
        "facebook_url": null
    },
    "academic_info": {
        "students": [
            {
                "username": "test-student",
                "first_name": "Test",
                "last_name": "Student"
            }
        ]
    },
    "pictures": {
        "profile": "http://localhost:8000/media/pictures/profile/default.png",
        "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
    },
    "phone_numbers": [
        {
            "id": 5,
            "number": "123"
        }
    ]
}
```