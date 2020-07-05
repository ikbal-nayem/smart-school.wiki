URL = http://localhost:8000/api/account/student/(username)/

Request Type = `PUT`

PUT request model,
```JSON
{
    "first_name": "Moklesur",
    "last_name": "Rahaman",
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
        "email": "moklesur@gmail.com",
        "facebook_url": null
    },
    "academic_info": {
        "takes": [
                1,2
        ],
        "designation": "Class teacher",
        "joined_at": null
    },
    "phone_numbers": []
}
```
***
### leave information

URL = http://localhost:8000/api/account/student/(username)/leave/

Request Type = `POST`, `GET`

API get data model,
```JSON
{
    "is_left": false,
    "description": "Reason of leave",
    "date": "2020-07-05"
}

POST data would be in the same format, that will update the leave information.