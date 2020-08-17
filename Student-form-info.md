URL = http://localhost:8000/api/class/student-form/

Request Type = `GET`

This URl will provide class-list, shift-list, group-list and section-list which would be use into student form.

API response,
```JSON
{
    "shifts": [
        "Morning"
    ],
    "shift_classes": {
        "Morning": {
            "ix": {
                "has_group": true,
                "Science": {
                    "sections": [
                        "A"
                    ]
                },
                "Arts": {
                    "sections": [
                        "A"
                    ]
                },
                "group_list": [
                    "Science",
                    "Arts"
                ]
            },
            "viii": {
                "has_group": false,
                "sections": [
                    "A",
                    "B"
                ]
            },
            "i": {
                "has_group": false,
                "sections": [
                    "A",
                    "B"
                ]
            },
            "class_list": [
                "ix",
                "viii",
                "i",
                "ii",
                "iii",
                "iv",
                "v",
                "vi",
                "vii",
                "x"
            ]
        }
    }
}