URL = http://localhost:8000/api/account/teacher/add/

Request Type = `POST`

POST data model, 
```JSON
{
    "first_name": "Itsme",
    "last_name": "Uknow",
    "account_type": "teacher",
    "is_left": false,
    "teacher_personal_info": {
        "degree": null,
        "gender": "male",
        "dob": null,
        "marital_status": null,
        "religion": null,
        "blood_group": null,
        "address": null,
        "email": "itsme2@gmail.com",
        "facebook_url": null
    },
    "academic_info": {
        "takes": [
                1
        ],
        "designation": "Teacher",
        "joined_at": null
    },
    "phone_numbers": []
}
```