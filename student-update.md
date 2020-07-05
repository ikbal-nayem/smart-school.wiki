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
        "class_code": "viii",
        "group": null,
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
        "gardian": "<gardina-username>"
        "gender": "male",
        "dob": null,
        "religion": null,
        "blood_group": "A+",
        "admitted_at": null,
        "address": "Somewhere",
        "email": "example@email.com"
    }
}
```

### _Add into new class_
To add student in a new class pass the `academic_info` without `id` such as,
```JSON
{
    "academic_info": {
        "shift": "Morning",
        "class_code": "ix",
        "group": "Science",
        "section": "A",
        "roll": 20,
        "session": 2021
    }
}
```
