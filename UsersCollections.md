# Users Collections

## Index
[GET] /users
APIは現状あるが、使わない。
groupに紐づくusersの一覧は`group_users#index`を使う

## show
[GET] /users/:id

### Response
```
{
  "id": 2,
  "account": "fugafuga",
  "username": "ふがさん",
  "email": "fugafuga@example.com",
  "token": "56gHcrQraAYLCzE/GYGN1yVBYmGH9g7d",
  "role": 0,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:25:21.000Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:19:08.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "17746.0",
      "to_pay": "34355.0",
      "group_id": 1,
      "user_id": 2
    }
  ]
}
```

## create
[POST] /users

### Request
```
{
  "user" : {
             "email": "unique1@example.com",
             "account": "unique1_man",
             "username": "unique_man",
             "password": "password1!"
           }
}
```

### Response
status_code : 201
```
{
  "id": 3,
  "account": "piyopiyo",
  "username": "piyopiyo",
  "email": "piyopiyo@example.com",
  "token": "bqh0LW3iUoflMSAG4y0TgxYK/PhAKz9Z",
  "role": 0,
  "created_at": "2016-02-13T07:24:04.664Z",
  "updated_at": "2016-02-13T07:24:04.664Z",
  "active_groups": [],
  "invited_groups": [],
  "totals": []
}
```

## update
[PATCH] /users/:id
### Request
```
{
  "user": {
      "account": "hogehoge"
  }
}

```

### Response
```
{
  "id": 1,
  "account": "hogehoge",
  "username": "ほげたほげ",
  "email": "hogehoge@example.com",
  "token": "lH5SorGCL31TOiz+U8fwC/5waRg1i4ML",
  "role": 1,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:23:14.000Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:19:08.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "34028.0",
      "to_pay": "17419.0",
      "group_id": 1,
      "user_id": 1
    }
  ]
}
```

## sign_in
### Request
```
{
    "account": "piyopiyo",
    "password": "password1!"
}
```
### Response
```
{
  "id": 1,
  "account": "hogehoge",
  "username": "ほげたほげ",
  "email": "hogehoge@example.com",
  "token": "y1HNt/JXCAQGLjfjfn29N5uwdNe9sLfK",
  "role": 1,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:22:00.483Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:19:08.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "34028.0",
      "to_pay": "17419.0",
      "group_id": 1,
      "user_id": 1
    }
  ]
}
```

## sign_out
[DELETE] users/12/sign_out

### Response
```
{
  "id": 1,
  "account": "hogehoge",
  "username": "ほげたほげ",
  "email": "hogehoge@example.com",
  "token": "y1HNt/JXCAQGLjfjfn29N5uwdNe9sLfK",
  "role": 1,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:22:00.483Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:19:08.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "34028.0",
      "to_pay": "17419.0",
      "group_id": 1,
      "user_id": 1
    }
  ]
}
```

## search
[GET] users/search?account=#{アカウント名}

### Response

```
{
  "id": 1,
  "account": "hogehoge",
  "username": "ほげたほげ",
  "email": "hogehoge@example.com",
  "token": "y1HNt/JXCAQGLjfjfn29N5uwdNe9sLfK",
  "role": 1,
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:22:00.483Z",
  "active_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:19:08.000Z"
    }
  ],
  "invited_groups": [],
  "totals": [
    {
      "paid": "34028.0",
      "to_pay": "17419.0",
      "group_id": 1,
      "user_id": 1
    }
  ]
}
```
