## GET `/line/users`

Get line user list.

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

## GET `/line/user/{line-user-id}`

Get line user.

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

## POST `/line/user`

Create line user.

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

## PUT `/line/user/{line-user-id}`

Update line user.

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

## DELETE `/line/user/{line-user-id}`

Delete line user. This will remove user from all line groups, remove all issues opened by the user, clear all assignees of the user.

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