* Documentation: https://documenter.getpostman.com/view/250019/RVfqoZWu
* Mock Server: https://28d32c4d-4eae-4428-806c-cbe91a12973d.mock.pstmn.io (use with endpoints listed above and below)

# Cleanups

### GET `/api/v1/cleanups`
* Returns first 20 cleanups
* Returns list
```
[
    {
        "id": 2,
        "title": "Charity Clean",
        "description": "Doing it for the kids.",
        "date": "2019-12-25",
        "participants": [],
        "start_time": "15:30:00",
        "end_time": "17:30:00",
        "location": {
            "id": 2,
            "number": "2323",
            "street": "Broadway"
        },
        "host": 1
    },
    {
        "id": 4,
        "title": "SF Cleanup",
        "description": "A cleanup in the neighborhood",
        "date": "2019-12-15",
        "participants": [],
        "start_time": "04:30:00",
        "end_time": "10:30:00",
        "location": {
            "id": 6,
            "number": "123",
            "street": "Lane Way"
        },
        "host": 1
    }
]
```
### GET `/api/v1/cleanups/:id`
* Cleanup detail view

```
    {
        "id": 2,
        "title": "Charity Clean",
        "description": "For the kids man. For the kids.",
        "date": "2017-02-15",
        "participants": [],
        "start_time": "15:30:00",
        "end_time": "17:30:00",
        "location": {
            "id": 2,
            "number": "2323",
            "street": "Broadway"
        },
        "host": 1
    }
```

### POST `/api/v1/cleanups`
* Create cleanup

### POST `/api/v1/locations`
* Create location. __City and State default to Oakland California__

### GET `/api/v1/users/:id`
* Retrieve a users username and id
* Requires authorization

```
{
    "id": 1,
    "username": "oaklandcitizen02"
}
```

### POST `/api/v1/users`
* Create a new user