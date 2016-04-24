# OauthRegistrations Collections

## Index
[GET] /oauth_registrations

### Response

```
[
  {
    "id": 12,
    "user_id": 3,
    "oauth_id": 1,
    "third_party_id": "123",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  },
  {
    "id": 13,
    "user_id": 3,
    "oauth_id": 2,
    "third_party_id": "1234",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  }
]
```

## Create
[POST] /oauth_registrations

### Request

```
{
    "oauth_registration" : {
        "third_party_id" : "123",
        "oauth_id" : 1,
        "sns_hash_id" : "7cce243ec0dae6dbc21940a58b44f847",
        "icon_img" : "http://example.com/example.jpg"
    }
}
```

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

## Add
[POST] /oauth_registrations/add

### Request

```
{

    "oauth_registration" : {
        "third_party_id" : "123",
        "oauth_id" : 1,
        "sns_hash_id" : "7cce243ec0dae6dbc21940a58b44f847"
    }

}
```

### Response

```
[
  {
    "id": 12,
    "user_id": 3,
    "oauth_id": 1,
    "third_party_id": "123",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  },
  {
    "id": 13,
    "user_id": 3,
    "oauth_id": 2,
    "third_party_id": "1234",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  }
]
```

## Destroy
[DELETE] /oauth_registrations

* 本メソッドは物理削除です。（一応deleted_at的なカラムがありますが、論理削除する必要性を特段感じなかったので、より実装をシンプルにするために物理削除にしております。どこかのタイミングでdeleted_atは削除します。）

## Request
```
{

    "oauth_registration" : {
        "oauth_id" : 1
    }

}
```

## Response

```
[
  {
    "id": 12,
    "user_id": 3,
    "oauth_id": 1,
    "third_party_id": "123",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  },
  {
    "id": 13,
    "user_id": 3,
    "oauth_id": 2,
    "third_party_id": "1234",
    "deleted_at": null,
    "created_at": "2016-04-17T13:25:20.000+09:00",
    "updated_at": "2016-04-17T13:25:20.000+09:00"
  }
]
```
