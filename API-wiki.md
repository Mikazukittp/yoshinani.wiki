# API Info
## base URL
http://52.69.32.124/api/v1/

## LINK
- [Users Cllections](#users-collections)
- [Groups Cllections](#groups-collections)
- [GroupUsers Cllections](#groupusers-collections)
- [Payments Cllections](#payments-collections)
- [Passwords Cllections](#passwords-collections)
- [OauthRegistrations Cllections](#oauthregistrations-collections)
- [NotificationTokens Cllections](#notificationtokens-collections)
- [IconImgs Collections](#iconimgs-collections)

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

## Payments Collections
## Index
[GET] /payments

### Response
status_code : 200

```
{
  "id": 11,
  "amount": 10000,
  "event": "hoge",
  "description": "hogehoge",
  "date": "2015-01-04",
  "paid_user_id": 1,
  "created_at": "2016-02-11T12:30:06.247Z",
  "updated_at": "2016-02-11T12:30:06.247Z",
  "group_id": 1,
  "is_repayment": false,
  "paid_user": {
    "id": 1,
    "account": "hogehoge",
    "username": "hoge_user",
    "email": "hoge@example.com",
    "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
    "role": 1,
    "created_at": "2016-01-25T12:43:36.000Z",
    "updated_at": "2016-02-11T11:09:02.000Z",
    "totals": [
      {
        "paid": "19586.0",
        "to_pay": "7445.92",
        "group_id": 1,
        "user_id": 1
      }
    ],
    "group_users": [
      {
        "id": 1,
        "group_id": 1,
        "user_id": 1,
        "created_at": "2016-01-25T12:43:36.000Z",
        "updated_at": "2016-01-25T12:43:36.000Z",
        "role": "member",
        "status": "active"
      }
    ]
  },
  "participants": [
    {
      "id": 2,
      "account": "fuga",
      "username": "fuga_user",
      "email": "fuga@example.com",
      "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
      "role": 0,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T06:12:35.000Z",
      "totals": [
        {
          "paid": "30278.0",
          "to_pay": "16685.17",
          "group_id": 1,
          "user_id": 2
        },
        {
          "paid": "0.0",
          "to_pay": "0.0",
          "group_id": 2,
          "user_id": 2
        }
      ],
      "group_users": [
        {
          "id": 2,
          "group_id": 1,
          "user_id": 2,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    }
  ]
}
```

## Show
[GET] /payments/:id

### Response
```
{
  "id": 3,
  "amount": 10219,
  "event": "event3",
  "description": "description",
  "date": "2015-08-15",
  "paid_user_id": 8,
  "created_at": "2016-01-25T12:43:36.000Z",
  "updated_at": "2016-01-25T12:43:36.000Z",
  "group_id": 1,
  "is_repayment": false,
  "paid_user": null,
  "participants": [
    {
      "id": 1,
      "account": "hogehoge",
      "username": "hoge_user",
      "email": "hoge@example.com",
      "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
      "role": 1,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T11:09:02.000Z",
      "totals": [
        {
          "paid": "29586.0",
          "to_pay": "7445.92",
          "group_id": 1,
          "user_id": 1
        }
      ],
      "group_users": [
        {
          "id": 1,
          "group_id": 1,
          "user_id": 1,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    },
    {
      "id": 2,
      "account": "fuga",
      "username": "fuga_user",
      "email": "fuga@example.com",
      "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
      "role": 0,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T06:12:35.000Z",
      "totals": [
        {
          "paid": "30278.0",
          "to_pay": "26685.17",
          "group_id": 1,
          "user_id": 2
        },
        {
          "paid": "0.0",
          "to_pay": "0.0",
          "group_id": 2,
          "user_id": 2
        }
      ],
      "group_users": [
        {
          "id": 2,
          "group_id": 1,
          "user_id": 2,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    }
  ]
}
```

## Create
[POST] /payments

### Request
```
{
    "payment" : {
        "amount" : 10000,
        "group_id" : 1,
        "event" : "hoge",
        "description" : "hogehoge",
        "date" : "2015-01-04",
        "paid_user_id" : 1,
        "is_repayment" : false,
        "participants_ids": [
            2,3
        ]
    }

}
```
### Response
```
{
  "id": 13,
  "amount": 10000,
  "event": "hoge",
  "description": "hogehoge",
  "date": "2015-01-04",
  "paid_user_id": 1,
  "created_at": "2016-02-11T12:35:02.751Z",
  "updated_at": "2016-02-11T12:35:02.751Z",
  "group_id": 1,
  "is_repayment": false,
  "paid_user": {
    "id": 1,
    "account": "hogehoge",
    "username": "hoge_user",
    "email": "hoge@example.com",
    "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
    "role": 1,
    "created_at": "2016-01-25T12:43:36.000Z",
    "updated_at": "2016-02-11T11:09:02.000Z",
    "totals": [
      {
        "paid": "39586.0",
        "to_pay": "7445.92",
        "group_id": 1,
        "user_id": 1
      }
    ],
    "group_users": [
      {
        "id": 1,
        "group_id": 1,
        "user_id": 1,
        "created_at": "2016-01-25T12:43:36.000Z",
        "updated_at": "2016-01-25T12:43:36.000Z",
        "role": "member",
        "status": "active"
      }
    ]
  },
  "participants": [
    {
      "id": 2,
      "account": "fuga",
      "username": "fuga_user",
      "email": "fuga@example.com",
      "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
      "role": 0,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T06:12:35.000Z",
      "totals": [
        {
          "paid": "30278.0",
          "to_pay": "36685.17",
          "group_id": 1,
          "user_id": 2
        },
        {
          "paid": "0.0",
          "to_pay": "0.0",
          "group_id": 2,
          "user_id": 2
        }
      ],
      "group_users": [
        {
          "id": 2,
          "group_id": 1,
          "user_id": 2,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    }
  ]
}
```

## Update
[PATCH] payments/:id

### Request
```
{
    "payment" : {
        "amount" : 10000,
        "group_id" : 1,
        "event" : "hoge",
        "description" : "hogehoge",
        "date" : "2015-01-04",
        "paid_user_id" : 2,
        "is_repayment" : false,
        "participants_ids": [
            1,2
        ]
    }

}
```
### Response
```
{
  "id": 16,
  "amount": 10000,
  "event": "hoge",
  "description": "hogehoge",
  "date": "2015-01-04",
  "paid_user_id": 2,
  "created_at": "2016-02-11T12:43:28.000Z",
  "updated_at": "2016-02-11T12:43:28.000Z",
  "group_id": 1,
  "is_repayment": false,
  "paid_user": {
    "id": 2,
    "account": "fuga",
    "username": "fuga_user",
    "email": "fuga@example.com",
    "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
    "role": 0,
    "created_at": "2016-01-25T12:43:36.000Z",
    "updated_at": "2016-02-11T06:12:35.000Z",
    "totals": [
      {
        "paid": "50278.0",
        "to_pay": "61685.17",
        "group_id": 1,
        "user_id": 2
      },
      {
        "paid": "0.0",
        "to_pay": "0.0",
        "group_id": 2,
        "user_id": 2
      }
    ],
    "group_users": [
      {
        "id": 2,
        "group_id": 1,
        "user_id": 2,
        "created_at": "2016-01-25T12:43:36.000Z",
        "updated_at": "2016-01-25T12:43:36.000Z",
        "role": "member",
        "status": "active"
      }
    ]
  },
  "participants": [
    {
      "id": 2,
      "account": "fuga",
      "username": "fuga_user",
      "email": "fuga@example.com",
      "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
      "role": 0,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T06:12:35.000Z",
      "totals": [
        {
          "paid": "50278.0",
          "to_pay": "61685.17",
          "group_id": 1,
          "user_id": 2
        },
        {
          "paid": "0.0",
          "to_pay": "0.0",
          "group_id": 2,
          "user_id": 2
        }
      ],
      "group_users": [
        {
          "id": 2,
          "group_id": 1,
          "user_id": 2,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    },
    {
      "id": 1,
      "account": "hogehoge",
      "username": "hoge_user",
      "email": "hoge@example.com",
      "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
      "role": 1,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T11:09:02.000Z",
      "totals": [
        {
          "paid": "49586.0",
          "to_pay": "12445.92",
          "group_id": 1,
          "user_id": 1
        }
      ],
      "group_users": [
        {
          "id": 1,
          "group_id": 1,
          "user_id": 1,
          "created_at": "2016-01-25T12:43:36.000Z",
          "updated_at": "2016-01-25T12:43:36.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    }
  ]
}
```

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
[POST] /notification_tokens/add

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
[DELETE] /notification_tokens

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

# IconImgs Collections

## Create
[POST] /users/:user_id/icon_imgs

```
{
  icon_img: バイナリデータ
}
```

※ちょっとここ説明しづらい&ネイティブ側からどう送られてくるか想像できないので、相談させてください。


## Request

```
```

## Response

```
{
  "id": 3,
  "account": "yusaku",
  "username": "葉下優作",
  "email": "tokunaga@hoge.co.jp",
  "token": "+ChK0vuxx/pLqVNKoHNFgNyAAkpVLIRW",
  "role": 0,
  "created_at": "2016-04-03T20:53:37.000+09:00",
  "updated_at": "2016-04-20T16:10:07.594+09:00",
  "reset_password_token": null,
  "reset_password_at": null,
  "icon_img": {
    "url": "https://yoshinani-dev.s3.amazonaws.com/uploads/user/icon_img/3/user_icon.jpg"
  },
  "active_groups": [],
  "invited_groups": [
    {
      "id": 1,
      "name": "研修1G",
      "description": "俺らのグループ",
      "created_at": "2016-04-03T20:53:37.000+09:00",
      "updated_at": "2016-04-03T20:53:37.000+09:00"
    }
  ],
  "totals": [
    {
      "paid": "76431.0",
      "to_pay": "29613.31",
      "group_id": 1,
      "user_id": 3
    }
  ]
}
```
