## GET `/line/groups`

Get line group list.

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
    }
  ]
}
```

## GET `/line/group/{line-group-id}`

Get line group.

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
    }
  ]
}
```

## POST `/line/group`

Create line group.

### Request

```
{
  "groupId": "line-group-id"  // Required
  "groupName": "group-name",  // Optional
  "groupDesc": "group-description",  // Optional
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
    "groupId": "line-group-id",
    "groupName": "Group name",
    "groupDesc": "Group description,
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## PUT `/line/group/{line-group-id}`

Update line group.

### Request

```
{
  "groupName": "group-name",  // Optional
  "groupDesc": "group-description",  // Optional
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
    "groupId": "line-group-id",
    "groupName": "Group name",
    "groupDesc": "Group description,
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## DELETE `/line/group/{line-group-id}`

Delete line group, group issues and remove all users from the group.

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
