URL = http://localhost:8000/api/class/?year=2019

Request Type = `GET`

This URL will provide a class list of year `2019`, If the value of the year is not given by default it will provide present year class list.
To get all class list put `year=all`.

GET API model,
```JSON
[
    {
        "id": 1,
        "shift": {
            "name": "Morning",
            "start_time": "06:00:00",
            "end_time": "18:00:00"
        },
        "has_group": true,
        "attendance_type": "per day",
        "year": 2019,
        "class_code": {
            "code": "ix",
            "name": "Nine"
        }
    },
    {
        "id": 3,
        "shift": {
            "name": "Morning",
            "start_time": "06:00:00",
            "end_time": "18:00:00"
        },
        "has_group": false,
        "attendance_type": "per day",
        "year": 2019,
        "class_code": {
            "code": "viii",
            "name": "Eight"
        }
    }
]
```