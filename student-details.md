## Student Details

URL = http://localhost:8000/api/account/student/(username)/

Request type = `GET`

API model ,

```JSON
{
    "username": "user1",
    "first_name": "<student-firstname>",
    "last_name": "<student-lastname>",
    "account_type": "student",
    "is_left": false,
    "student_personal_info": {
        "gardian": {
            "name": "<gardian-full_name>",
            "username": "<username>",
            "gender": null,
            "phone_numbers": [
                {
                    "id": 5,
                    "number": "123"
                }
            ],
            "email": "example@email.com"
        },
        "gender": "male",
        "dob": null,
        "religion": "Islam",
        "blood_group": "B+",
        "admitted_at": null,
        "address": "",
        "email": "example@email.com"
    },
    "academic_info": {
        "class_list": [
            "ix", "viii"
        ],
        "session_list": [
            2020, 2019
        ],
        "class_info": [
            {
                "id": 1,
                "shift": "Morning",
                "class_code": "ix",
                "group": "Science",
                "section": "A",
                "roll": 10,
                "session": 2020,
                "class_id": 1
            }
        ]
    },
    "pictures": {
        "profile": "http://localhost:8000/media/pictures/profile/default.png",
        "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
    },
    "phone_numbers": [
        {
            "id": 2,
            "number": "123"
        }
    ]
}
```

`class_list` and `session_list` of `academic_info` specifies _student class record_ and _session record_ the database have.
And `class_info` gives the immediate class information of the student. 

To get the specific class record set a query after the URL,

URL = http://localhost:8000/api/account/student/(username)/?class=viii