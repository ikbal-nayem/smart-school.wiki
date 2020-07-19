URL = http://localhost:8000/api/account/student/add/

Request Type = `POST`

POST data model,
```JSON
{
    "first_name": "Test",
    "last_name": "Student",
    "account_type": "student",
    "student_personal_info": {
        "guardian": "<guardian-username>",
        "gender": "",
        "dob": "",
        "religion": "",
        "blood_group": "",
        "admitted_at": "",
        "address": "",
        "email": "test@email.com"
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
**Note :** `first_name`, `last_name` and `account_type` are require fields. If `academic_info` provides during adding student then each fields of it are require except `group`. Unless skip the full part and update the `academic_info` later.