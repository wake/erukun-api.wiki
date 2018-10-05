## GET `/line/group/{line-group-id}/users`

Get line group user list.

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
      "userId": "line-user-id",
      "userName": "line-user-name",
      "userAvatar": "line-user-avatar-url",
      "createdate": "2018-01-01 00:00:00"
    },
  ]
}
```

## GET `/line/group/{line-group-id}/user/{line-user-id}`

Get line group user.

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
      "userId": "line-user-id",
      "userName": "line-user-name",
      "userAvatar": "line-user-avatar-url",
      "createdate": "2018-01-01 00:00:00"
    }
  ]
}
```

## POST `/line/group/{line-group-id}/user`

Create line group user.

### Request

```
{
  "userId": "line-user-id"  // Required
  "userName": "line-user-name",  // Optional
  "userAvatar": "line-user-avatar-url",  // Optional
}
```

### Response

```
{
  "state": {
    "code": 1,
    "message": ""
  },
  "result": {
    "id": "1",
    "userId": "line-user-id",
    "userName": "line-user-name"
    "userAvatar": "line-user-avatar-url",
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## PUT `/line/group/{line-group-id}/user/{line-user-id}`

Update line group user.

### Request

```
{
  "userName": "line-user-name",  // Optional
  "userAvatar": "line-user-avatar-url",  // Optional
}
```

### Response

```
{
  "state": {
    "code": 1,
    "message": ""
  },
  "result": {
    "id": "1",
    "userId": "line-user-id",
    "userName": "line-user-name",
    "userAvatar": "line-user-avatar-url",
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## DELETE `/line/group/{line-group-id}/user/{line-user-id}`

Remove user from the group (will not cause user deletion). This will also remove all issues opened by the user and clear all assignees of the user.

### Request

### Response

```
{
  "state": {
    "code": 1,
    "message": ""
  },
  "result": null
}
```