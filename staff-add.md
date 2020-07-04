URL = http://localhost:8000/api/account/staff/add/

Request method = `POST`

POST data type,
```JSON
{
    "first_name": "Test",
    "last_name": "Staff",
    "account_type": "staff",
    "staff_personal_info": {
        "qualification": "A lot",
        "gender": "male",
        "dob": null,
        "marital_status": null,
        "religion": null,
        "blood_group": "A+",
        "address": null,
        "email": "teststaff@gmail.com",
        "facebook_url": null
    },
    "academic_info": {
        "designation": "office work",
        "joined_at": null
    },
    "phone_numbers": []
}
```