# NotificationTokens Collections

## Create
[POST] /notification_tokens

### Request
```
{
    "notification_token" : {
        "device_token" : "apuiohdsfiuoa",
        "device_type" : "ios"
    }
}
```

### Response
```
{
  "id": 2,
  "account": "matsumatsu",
  "username": "hogehoge",
  "email": "hoge@example.com",
  "token": "+g3UVu0W+JIiaZuUhLYut5q6CdQA+tyn",
  "role": 0,
  "created_at": "2016-02-13T09:40:24.000Z",
  "updated_at": "2016-02-18T15:16:59.274Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T09:40:25.000Z",
      "updated_at": "2016-02-13T09:40:25.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "508990.0",
      "to_pay": "530663.74",
      "group_id": 1,
      "user_id": 2
    }
  ]
}
```

## Update
[PATCH] /notification_tokens

### Request
```
{
    "notification_token" : {
        "auth_device_token" : "apuiohdsfiuoa", //古いtoken
        "device_token" : "apuiohdsfiuoa",// 新しいtoken
        "device_type" : "ios"
    }
}
```

### Response
```
{
  "id": 2,
  "account": "matsumatsu",
  "username": "hogehoge",
  "email": "hoge@example.com",
  "token": "+g3UVu0W+JIiaZuUhLYut5q6CdQA+tyn",
  "role": 0,
  "created_at": "2016-02-13T09:40:24.000Z",
  "updated_at": "2016-02-18T15:16:59.274Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T09:40:25.000Z",
      "updated_at": "2016-02-13T09:40:25.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "508990.0",
      "to_pay": "530663.74",
      "group_id": 1,
      "user_id": 2
    }
  ]
}
```

## Destroy
[DELETE] /notification_tokens

### Request
```
{
    "notification_token" : {
        "auth_device_token" : "apuiohdsfiuoa", //今のtoken
    }
}
```

### Response
```
{
  "id": 2,
  "account": "matsumatsu",
  "username": "hogehoge",
  "email": "hoge@example.com",
  "token": "+g3UVu0W+JIiaZuUhLYut5q6CdQA+tyn",
  "role": 0,
  "created_at": "2016-02-13T09:40:24.000Z",
  "updated_at": "2016-02-18T15:16:59.274Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T09:40:25.000Z",
      "updated_at": "2016-02-13T09:40:25.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "508990.0",
      "to_pay": "530663.74",
      "group_id": 1,
      "user_id": 2
    }
  ]
}
```
