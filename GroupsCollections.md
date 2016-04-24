# Groups Collections
## Index
/groups

### Response
status_code : 200

```
[
  {
    "id": 1,
    "name": "研修1G",
    "description": "俺らのグループ",
    "created_at": "2016-02-13T07:19:08.000Z",
    "updated_at": "2016-02-13T07:19:08.000Z",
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
    "invited_users": []
  }
]
```

## Show
groups/:id

### Response
status_code : 200

```
{
  "id": 1,
  "name": "研修1G",
  "description": "俺らのグループ",
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:19:08.000Z",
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
  "invited_users": []
}
```

## Create
/groups

### Request

```
{
    "group" : {
        "name" : "hoge",
        "description" : "hogehoge"
    }
}

```

### Response
status_code : 201

```
{
  "id": 3,
  "name": "hoge",
  "description": "hogehoge",
  "created_at": "2016-02-13T07:28:07.660Z",
  "updated_at": "2016-02-13T07:28:07.660Z",
  "active_users": [
    {
      "id": 2,
      "account": "fugafuga",
      "username": "ふがさん",
      "email": "fugafuga@example.com",
      "token": "56gHcrQraAYLCzE/GYGN1yVBYmGH9g7d",
      "role": 0,
      "created_at": "2016-02-13T07:19:08.000Z",
      "updated_at": "2016-02-13T07:25:21.000Z",
      "totals": []
    }
  ],
  "invited_users": []
}
```
## Update
[PATCH] groups/:id

### Request
```
{
    "group" : {
        "name" : "hoge"
    }
}

```
### Response
```
{
  "id": 1,
  "name": "hoge",
  "description": "俺らのグループ",
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:29:10.584Z",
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
  "invited_users": []
}
```

## Destroy
[DELETE] groups/:id

### Response
status_code 200

```
{
  "id": 1,
  "name": "hoge",
  "description": "俺らのグループ",
  "created_at": "2016-02-13T07:19:08.000Z",
  "updated_at": "2016-02-13T07:29:10.584Z",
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
  "invited_users": []
}
```
