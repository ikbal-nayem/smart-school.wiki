URL = http://localhost:8000/api/account/student/add/

Request Type = `POST`

POST data model,
```JSON
{
    "first_name": "Test",
    "last_name": "Student",
    "account_type": "student",
    "student_personal_info": {
        "gender": "male",
        "dob": null,
        "religion": "Muslim",
        "blood_group": null,
        "admitted_at": null,
        "address": null,
        "email": "test@gmail.com"
    },
    "academic_info": {
        "shift": "Morning",
        "class_code": "ix",
        "group": "Science",
        "section": "A",
        "roll": 10,
        "session": 2020
    },
    "phone_numbers": [
        {
            "number": "123456789"
        }
    ],
    "pictures": {
        "profile": "<uploaded-picture>",
    },
}
```