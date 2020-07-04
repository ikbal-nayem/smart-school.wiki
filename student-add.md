URL = http://localhost:8000/api/account/student/add/

Request Type = `POST`

POST data model,
```JSON
{
    "first_name": "Ikabl",
    "last_name": "Nayem",
    "account_type": "student",
    "student_personal_info": {
        "gender": "male",
        "dob": null,
        "religion": "Islam",
        "blood_group": "B+",
        "admitted_at": null,
        "address": "Uttara",
        "email": ""
    },
    "academic_info": {
         "shift": "Morning",
         "class_code": "ix",
         "group": "Science",
         "section": "A",
         "roll": 10,
         "session": 2020
    }
}
```