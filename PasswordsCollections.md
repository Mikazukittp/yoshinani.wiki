# Passwords Collections

## Create
[POST] /passwords

* passwordがnilのカスタマー（Oauth経由）以外の場合はエラーになります。

### Request
```
{
    "user" : {
        "new_password" : "password3!",
        "new_password_confirmation" : "password3!"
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
[PATCH] /passwords

### Request
```
{
    "user" : {
        "password" : "password2!",
        "new_password" : "password3!",
        "new_password_confirmation" : "password3!"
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

## init
[POST] /passwords/init

### Description
パスワード再設定用のメールを送信します。
メールアドレスとアカウントで二点認証し、そのメールアドレスに対して再設定に必要なtokenを送付します。


### Request

```
{
    "user" : {
        "account" : "matsuhogehoge",
        "email" : "matsuyama@example.com"
    }
}
```

### Response

```
{
  "message": "パスワード再設定用のメールを送信いたしました"
}
```

## reset
[PACTH] /passwords/reset

### Description
パスワード再設定用のAPIです。（パスワード変更とは別）
initで送付したreset_password_tokenで認証を行い、パスワードを変更します。

### Request

```
{
    "user" : {
        "reset_password_token" : "Wl/djyWZ+0muEA==",
        "new_password" : "hogehoge",
        "new_password_confirmation" : "hogehoge"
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
