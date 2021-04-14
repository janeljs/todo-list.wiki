### User
- name
- url (사진)
- cards (리스트)

### Card
- author
- title
- contents
- status (to-do, doing, done)
- postTime 

```Json
{
    "columns": {
        "todo": [
            {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글2",
                "contents": "contents",
                "postTime": "2021-04-14 15:04"
            }
        ],
        "doing": [],
        "done": [
            {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글1",
                "contents": "contents",
                "postTime": "2021-04-14 15:04"
            }
        ]
    },
    "history": [
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글3"
            },
            "action": "remove",
            "preStatus": null,
            "currStatus": "todo",
            "actionTime": "2021-04-14 15:07"
        },
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글1"
            },
            "action": "move",
            "preStatus": "todo",
            "currStatus": "done",
            "actionTime": "2021-04-14 15:06"
        },
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글3"
            },
            "action": "add",
            "preStatus": null,
            "currStatus": "todo",
            "actionTime": "2021-04-14 15:04"
        },
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글2"
            },
            "action": "add",
            "preStatus": null,
            "currStatus": "todo",
            "actionTime": "2021-04-14 15:04"
        },
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글1"
            },
            "action": "add",
            "preStatus": null,
            "currStatus": "todo",
            "actionTime": "2021-04-14 15:04"
        },
        {
            "card": {
                "user": {
                    "name": "hihi",
                    "profileUrl": null
                },
                "title": "글1"
            },
            "action": "add",
            "preStatus": null,
            "currStatus": "to-do",
            "actionTime": "2021-04-14 15:04"
        }
    ]
}
```