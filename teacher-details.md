URL = http://localhost:8000/api/account/teacher/<username>/

Request type = `GET`

API model,
```JSON
{
    "username": "itsmeuknow986",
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
            {
                "id": 1,
                "code": "physics(ix-x)",
                "name": "Physics",
                "discription": "",
                "terget_class": [
                    "ix"
                ]
            }
        ],
        "designation": "Teacher",
        "joined_at": null
    },
    "pictures": {
        "profile": "/media/pictures/profile/default.png",
        "thumbnail": "/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
    },
    "phone_numbers": []
}
```