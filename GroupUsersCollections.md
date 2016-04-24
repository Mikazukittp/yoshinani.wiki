## GroupUsers Collections
## Index
[GET] groups/:group_id/users

### Response
```
[
  {
    "id": 1,
    "account": "hogehoge",
    "username": "ほげたほげ",
    "email": "hogehoge@example.com",
    "token": "lH5SorGCL31TOiz+U8fwC/5waRg1i4ML",
    "role": 1,
    "created_at": "2016-02-13T07:19:08.000Z",
    "updated_at": "2016-02-13T07:23:14.000Z",
    "totals": [
      {
        "paid": "34028.0",
        "to_pay": "17419.0",
        "group_id": 1,
        "user_id": 1
      }
    ]
  },
  {
    "id": 2,
    "account": "fugafuga",
    "username": "ふがさん",
    "email": "fugafuga@example.com",
    "token": "56gHcrQraAYLCzE/GYGN1yVBYmGH9g7d",
    "role": 0,
    "created_at": "2016-02-13T07:19:08.000Z",
    "updated_at": "2016-02-13T07:25:21.000Z",
    "totals": [
      {
        "paid": "17746.0",
        "to_pay": "34355.0",
        "group_id": 1,
        "user_id": 2
      }
    ]
  }
]
```

## Create
[POST] groups/:group_id/users

### Request
```
{
   "group_user": [{
       "user_id": 2
   }]
}

```
### Response
```
{
  "id": 1,
  "name": "hoge",
  "description": "俺らのグループ",
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:29:10.000Z",
  "active_users": [
    {
      "id": 1,
      "account": "hogehoge",
      "username": "ほげたほげ",
      "email": "hogehoge@example.com",
      "token": "lH5SorGCL31TOiz+U8fwC/5waRg1i4ML",
      "role": 1,
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:23:14.000Z",
      "totals": [
        {
          "paid": "34028.0",
          "to_pay": "17419.0",
          "group_id": 1,
          "user_id": 1
        }
      ]
    },
    {
      "id": 2,
      "account": "fugafuga",
      "username": "ふがさん",
      "email": "fugafuga@example.com",
      "token": "56gHcrQraAYLCzE/GYGN1yVBYmGH9g7d",
      "role": 0,
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:25:21.000Z",
      "totals": [
        {
          "paid": "17746.0",
          "to_pay": "34355.0",
          "group_id": 1,
          "user_id": 2
        }
      ]
    }
  ],
  "invited_users": [
    {
      "id": 3,
      "account": "piyopiyo",
      "username": "piyopiyo",
      "email": "piyopiyo@example.com",
      "token": "bqh0LW3iUoflMSAG4y0TgxYK/PhAKz9Z",
      "role": 0,
      "created_at": "2016-02-13T07:24:04.000Z",
      "updated_at": "2016-02-13T07:24:04.000Z",
      "totals": []
    }
  ]
}
```

## Destroy
[DELETE] groups/:group_id/users/:user_id
### Response
status_code 204
```

```

## Accept
[PATCH] groups/:group_id/users/accept
### Response

```
{
  "id": 2,
  "group_id": 1,
  "user_id": 2,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:19:08.000Z",
  "role": "member",
  "status": "active"
}
```
