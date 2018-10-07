## GET `/line/user/{line-user-id}/groups`

Get line user group list.

### Request

### Response

```
{
  "state": {
    "code": 1,
    "message": ""
  },
  "result": [
    {
      "id": "1",
      "groupId": "line-group-id",
      "groupName": "Group name",
      "groupDesc": "Group description,
      "createdate": "2018-01-01 00:00:00"
    },
  ]
}
```

## GET `/line/user/{line-user-id}/group/{line-group-id}`

Get line user group.

### Request

### Response

```
{
  "state": {
    "code": 1,
    "message": ""
  },
  "result": {
    "id": "1",
    "groupId": "line-group-id",
    "groupName": "Group name",
    "groupDesc": "Group description,
    "createdate": "2018-01-01 00:00:00"
  }
}
```
