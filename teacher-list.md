URL = http://localhost:8000/api/account/teacher/

Request Type = GET

By default the link will provide all existing teacher list. To get quit teacher list set a query "status=quit" such as, 
'http://localhost:8000/api/account/teacher/?status=quit'

API model,
```JSON
[
    {
        "username": "dummyteacher1",
        "first_name": "Dummy",
        "last_name": "Teacher",
        "account_type": "teacher",
        "academic_info": {
            "takes": [],
            "designation": null,
            "joined_at": null
        },
        "pictures": {
            "profile": "http://localhost:8000/media/pictures/profile/default.png",
            "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/436737744554258389628b6dfc406cdd.jpg"
        }
    },
    {
        "username": "dummyteacher2",
        "first_name": "Dummy",
        "last_name": "Teacher",
        "account_type": "teacher",
        "academic_info": {
            "takes": [],
            "designation": null,
            "joined_at": null
        },
        "pictures": {
            "profile": "http://localhost:8000/media/pictures/profile/default.png",
            "thumbnail": "http://localhost:8000/media/CACHE/images/pictures/profile/default/436737744554258389628b6dfc406cdd.jpg"
        }
    }

]
```