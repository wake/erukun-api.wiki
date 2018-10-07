## Issue JSON structure

```
{
  // Issue id
  "id": "1",

  // ----------------------------

  "group": null

  or 

  "group": {
    "id": "1",
    "groupId": "456789",
    "groupName": null,
    "groupDesc": null,
    "createdate": "2018-10-03 21:24:55"
  },

  // ----------------------------

  "opener": null,

  or

  "opener": {
    "id": "1",
    "userId": "line-user-id",
    "userName": "line-user-name",
    "userAvatar": "line-user-avatar-url",
    "createdate": "2018-01-01 00:00:00"
  },

  // ----------------------------

  "assignee": null,

  or

  "assignee": {
    "id": "1",
    "userId": "line-user-id",
    "userName": "line-user-name",
    "userAvatar": "line-user-avatar-url",
    "createdate": "2018-01-01 00:00:00"
  },

  // ----------------------------

  "title": "Issue title",
  "desc": "Issue description",

  "status": 0, // 0: uncheck, 1: checked

  "duedate": "2018-01-01 00:00:00", // or null

  "createdate": "2018-01-01 00:00:00"
}
```

## GET `/line/group/{line-group-id}/issues`

Get line group issue list.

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
      "group": {...}, // or null
      "opener": {...}, // or null
      "assignee": {...}, // or null
      "title": "Issue title",
      "desc": "Issue description",
      "status": 0, // 0: uncheck, 1: checked
      "duedate": "2018-01-01 00:00:00", // or null
      "createdate": "2018-01-01 00:00:00"
    }
  ]
}
```

## GET `/line/group/{line-group-id}/issue/{issue-id}`

Get line group issue.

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
      "group": {...}, // or null
      "opener": {...}, // or null
      "assignee": {...}, // or null
      "title": "Issue title",
      "desc": "Issue description",
      "status": 0, // 0: uncheck, 1: checked
      "duedate": "2018-01-01 00:00:00", // or null
      "createdate": "2018-01-01 00:00:00"
    }
  ]
}
```

## POST `/line/group/{line-group-id}/issue`

Create line group issue.

### Request

```
{
  // Required

  "openerId": "line-user-id",  
  "title": "Issue title",

  // Optional

  "assigneeId": "line-user-id",
  "desc": "Issue description",
  "duedate": "2018-01-01 00:00:00"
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
    "group": {...}, // or null
    "opener": {...}, // or null
    "assignee": {...}, // or null
    "title": "Issue title",
    "desc": "Issue description",
    "status": 0, // 0: uncheck, 1: checked
    "duedate": "2018-01-01 00:00:00", // or null
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## PUT `/line/group/{line-group-id}/issue/{issue-id}`

Update line group issue.

### Request

```
{
  "title": "Issue title",
  // Optional, can't be an empty string

  "desc": "Issue description",
  // Optional

  "assigneeId": "line-user-id" or null,
  // Optional, set null to remove field value

  "duedate": "2018-01-01 00:00:00" or null
  // Optional, set null to remove field value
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
    "group": {...}, // or null
    "opener": {...}, // or null
    "assignee": {...}, // or null
    "title": "Issue title",
    "desc": "Issue description",
    "status": 0, // 0: uncheck, 1: checked
    "duedate": "2018-01-01 00:00:00", // or null
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## PUT `/line/group/{line-group-id}/issue/{issue-id}/check`

Check line group issue.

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
    "group": {...}, // or null
    "opener": {...}, // or null
    "assignee": {...}, // or null
    "title": "Issue title",
    "desc": "Issue description",
    "status": 1, // 0: uncheck, 1: checked
    "duedate": "2018-01-01 00:00:00", // or null
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## PUT `/line/group/{line-group-id}/issue/{issue-id}/uncheck`

Unheck line group issue.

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
    "group": {...}, // or null
    "opener": {...}, // or null
    "assignee": {...}, // or null
    "title": "Issue title",
    "desc": "Issue description",
    "status": 0, // 0: uncheck, 1: checked
    "duedate": "2018-01-01 00:00:00", // or null
    "createdate": "2018-01-01 00:00:00"
  }
}
```

## DELETE `/line/group/{line-group-id}/issue/{issue-id}`

Delete line group issue.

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