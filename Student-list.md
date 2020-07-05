URL = http://localhost:8000/api/account/student/

Request Type = `GET`

API model ,
```JSON
[
    {
        "username": "use1",
        "first_name": "Ikabl",
        "last_name": "Nayem",
        "account_type": "student",
        "academic_info": {
            "id": 1,
            "shift": "Morning",
            "class_code": "ix",
            "group": "Science",
            "section": "section_id",
            "roll": 10,
            "session": 2020,
            "class_id": 1
        },
        "pictures": {
            "profile": "http://localhost:8000/media/pictures/profile/default.png",
            "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
        }
    },
    {
        "username": "user2",
        "first_name": "Sohel",
        "last_name": "Rana",
        "account_type": "student",
        "academic_info": {
            "id": 3,
            "shift": "Morning",
            "class_code": "ix",
            "group": "Science",
            "section": "section_id",
            "roll": 45,
            "session": 2020,
            "class_id": 1
        },
        "pictures": {
            "profile": "http://localhost:8000/media/pictures/profile/default.png",
            "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
        }
    },
    {
        "username": "user3",
        "first_name": "Tanvir",
        "last_name": "Ahmed",
        "account_type": "student",
        "academic_info": {
            "id": 4,
            "shift": "Morning",
            "class_code": "viii",
            "group": null,
            "section": "section_id",
            "roll": 2,
            "session": 2020,
            "class_id": 3
        },
        "pictures": {
            "profile": "http://localhost:8000/media/pictures/profile/default.png",
            "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/4d6b4de50c2731b4514caba817e429c4.jpg"
        }
    }
]
```
By default the URL gives recent year student list, To get previous year students list specify the `year` after the link as a query. For example,

URL = http://localhost:8000/api/account/student/?year=2019