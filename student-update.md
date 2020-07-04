URL = 

Request Type = `PUT`

PUT request model,
```JSON
{
    "first_name": "<new-first-name>",
    "last_name": "<new-last-name>",
    "student_personal_info": {
        "gardian": "<gardian-username>",
        "gender": "male",
        "dob": null,
        "religion": "Islam",
        "blood_group": "O+",
        "admitted_at": null,
        "address": "<new-address>",
        "email": "<new-email>"
    },
    "academic_info": {
        "id": 3,
        "shift": "Morning",
        "class_code": "ix",
        "group": "Science",
        "section": "B",
        "roll": 45,
        "session": 2020
    },
    "pictures": {
        "profile": "<picture-path>"
    },
    "phone_numbers": [
        {
            "id": 11,
            "number": "123"
        }
    ]
}
```

**Note :** Partial Updates are also allow. For Example:
```JSON
{
    "student_personal_info": {
        "gender": "male",
        "dob": null,
        "religion": "Islam",
        "blood_group": "O+",
        "admitted_at": null,
        "address": "Comilla",
        "email": "sohel@gmail.com"
    }
}
```