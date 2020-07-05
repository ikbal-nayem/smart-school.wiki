URL = http://localhost:8000/api/account/staff/(username)/

Request Type = `PUT`

PUT data model,
```JSON
{
    "first_name": "Mohammad",
    "last_name": "Sufian",
    "account_type": "staff",
    "is_left": false,
    "staff_personal_info": {
        "qualification": null,
        "gender": "male",
        "dob": null,
        "marital_status": null,
        "religion": null,
        "blood_group": null,
        "address": null,
        "email": "sufian@gmail.com",
        "facebook_url": null
    },
    "academic_info": {
        "designation": "office work",
        "joined_at": null
    },
    "phone_numbers": []
}
```
***
### leave information

URL = http://localhost:8000/api/account/staff/(username)/leave/

Request Type = `POST`, `GET`

API get data model,
```JSON
{
    "is_left": false,
    "discription": "Reason of leave",
    "date": "2020-07-05"
}

POST data would be in the same format, that will update the leave information.