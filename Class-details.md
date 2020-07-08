URL = http://localhost:8000/api/class/(class_code)/

Request Type = `GET`

> class_code = i, ii, iii, iv, v, vi, vii, viii, ix, x

This URL will Provide present year information of a class, to get a specific year information set a query after the URL such as,

http://localhost:8000/api/class/(class_code)/?year=2018

GET API model,
```JSON
[
    {
        "id": 1,
        "year_list": [
            2020,
            2019
        ],
        "shift": {
            "name": "Morning",
            "start_time": "06:00:00",
            "end_time": "18:00:00"
        },
        "number_of_student": 5,
        "info": [
            {
                "id": 1,
                "group": "Science",
                "number_of_student": 3,
                "subjects": [
                    {
                        "code": "physics(ix-x)",
                        "name": "Physics",
                        "discription": "",
                        "terget_class": [
                            "ix"
                        ]
                    },
                    {
                        "code": "chemistry(ix-x)",
                        "name": "Chemistry",
                        "discription": "",
                        "terget_class": [
                            "ix"
                        ]
                    },
                    {
                        "code": "ict(ix-x)",
                        "name": "ICT",
                        "discription": "",
                        "terget_class": [
                            "ix",
                            "x"
                        ]
                    }
                ],
                "sections": [
                    {
                        "id": 1,
                        "name": "A",
                        "class_teacher": "<teacher-username>"
                    }
                ]
            },
            {
                "id": 5,
                "group": "Arts",
                "number_of_student": 2,
                "subjects": [
                    {
                        "code": "ict(ix-x)",
                        "name": "ICT",
                        "discription": "",
                        "terget_class": [
                            "ix",
                            "x"
                        ]
                    }
                ],
                "sections": [
                    {
                        "id": 6,
                        "name": "A",
                        "class_teacher": "<teacher-username>"
                    }
                ]
            }
        ],
        "has_group": true,
        "attendance_type": "per day",
        "year": 2020,
        "_created": "2020-06-29T11:30:35.689080+06:00",
        "_updated": "2020-06-29T11:30:35.689133+06:00",
        "class_code": "ix"
    }
]
```
**Note :** This will provide a list Based on shift. `year_list` represents a list of information the database have
