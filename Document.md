## view all items in the list
### Request URL and method
method: GET 
URL: http://localhost:7777/task
### Response
```json
[
    {
        "id": 1,
        "subject": "subject1",
        "detail": "detail",
        "status": "pending"
    },
    {
        "id": 2,
        "subject": "subject2",
        "detail": "detail",
        "status": "don"
    }
]
```
## view a single task in the list
### Request URL and method
method: GET
URL: http://localhost:7777/task/2
### Response
```json
[
    {
        "id": 2,
        "subject": "subject2",
        "detail": "detail",
        "status": "don"
    }
]
```
## add task to the list
### Request URL and method
method: POST
URL: http://localhost:7777/task
### Json post
```json
[
    {
        "id": 3,
        "subject": "subject3",
        "detail": "detail3",
        "status": "don"
    }
]
```
### Response
```json
[
    {
        "id": 3,
        "subject": "subject3",
        "detail": "detail3",
        "status": "don"
    }
]
```
## edit existing task
### Request URL and method
method: PUT
URL: http://localhost:7777/task/3
### Json PUT
```json
[
    {
        "id": 4,
        "subject": "subject4",
        "detail": "detail4",
        "status": "don"
    }
]
```
### Response
```json
[
    {
        "id": 4,
        "subject": "subject4",
        "detail": "detail4",
        "status": "don"
    }
]
```
## set the task status
### Request URL and method
method: PUT
URL: http://localhost:7777/task/3
### Json PUT
```json
[
    {
        "id": 4,
        "subject": "subject4",
        "detail": "detail4",
        "status": "pending"
    }
]
```
### Response
```json
[
    {
        "id": 4,
        "subject": "subject4",
        "detail": "detail4",
        "status": "pending"
    }
]
```
## delete a task from the list
### Request URL and method
method: DELETE
URL: http://localhost:7777/task/3
### Response
status 204 (No Content): The server successfully processed the request, but is not returning any content