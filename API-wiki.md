# API Info
## base URL
http://52.69.32.124/api/v1/

## LINK
- [Users Cllections](#users-collections)
- [Groups Cllections](#groups-collections)
- [GroupUsers Cllections](#groupusers-collections)
- [Payments Cllections](#payments-collections)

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
    "account": "hoge",
    "created_at": "2016-01-25T12:43:36.000Z",
    "email": "hoge@example.com",
    "group_users": [
        {
            "created_at": "2016-01-25T12:43:36.000Z",
            "group_id": 1,
            "id": 1,
            "role": "member",
            "status": "active",
            "updated_at": "2016-01-25T12:43:36.000Z",
            "user_id": 1
        }
    ],
    "id": 1,
    "role": 1,
    "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
    "totals": [
        {
            "group_id": 1,
            "paid": "9586.0",
            "to_pay": "7445.92",
            "user_id": 1
        }
    ],
    "updated_at": "2016-02-11T06:12:08.000Z",
    "username": "hoge_user"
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
  "id": 11,
  "account": "unique1_man",
  "username": "unique_man",
  "email": "unique1@example.com",
  "token": "SCkkmQTTRCI3vanile62rrEjOyWiaPba",
  "role": 0,
  "created_at": "2016-02-11T06:14:37.442Z",
  "updated_at": "2016-02-11T06:14:37.442Z",
  "totals": [],
  "group_users": []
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
  "username": "hoge_user",
  "email": "hoge@example.com",
  "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
  "role": 1,
  "created_at": "2016-01-25T12:43:36.000Z",
  "updated_at": "2016-02-11T11:09:02.000Z",
  "totals": [
    {
      "paid": "9586.0",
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
  "id": 12,
  "account": "piyopiyo",
  "username": "piyopiyo",
  "email": "piyopiyo@example.com",
  "token": "A8kj+nSEEsY75Ku4Yf56uhkU6EjeE+Q8",
  "role": 0,
  "created_at": "2016-02-11T11:18:42.000Z",
  "updated_at": "2016-02-11T11:22:59.454Z",
  "totals": [],
  "group_users": []
}
```

## sign_out
[DELETE] users/12/sign_out

### Response
```
{
  "id": 12,
  "account": "piyopiyo",
  "username": "piyopiyo",
  "email": "piyopiyo@example.com",
  "token": null,
  "role": 0,
  "created_at": "2016-02-11T11:18:42.000Z",
  "updated_at": "2016-02-11T11:27:35.461Z",
  "totals": [],
  "group_users": []
}
```

## search
[GET] users/search?account=#{アカウント名}

### Response
```
{
  "id": 12,
  "account": "piyopiyo",
  "username": "piyopiyo",
  "email": "piyopiyo@example.com",
  "token": null,
  "role": 0,
  "created_at": "2016-02-11T11:18:42.000Z",
  "updated_at": "2016-02-11T11:27:35.000Z",
  "totals": [],
  "group_users": []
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
        "created_at": "2016-01-25T12:43:36.000Z",
        "description": "俺らのグループ",
        "id": 1,
        "name": "研修1G",
        "updated_at": "2016-01-25T12:43:36.000Z",
        "users_with_totals": [
            {
                "account": "fugafuga",
                "created_at": "2016-01-25T12:43:36.000Z",
                "email": "fugafuga@example.com",
                "group_users": [
                    {
                        "created_at": "2016-01-25T12:43:36.000Z",
                        "group_id": 1,
                        "id": 1,
                        "role": "member",
                        "status": "active",
                        "updated_at": "2016-01-25T12:43:36.000Z",
                        "user_id": 1
                    }
                ],
                "id": 1,
                "role": 1,
                "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
                "totals": [
                    {
                        "group_id": 1,
                        "paid": "9586.0",
                        "to_pay": "7445.92",
                        "user_id": 1
                    }
                ],
                "updated_at": "2016-01-25T12:43:36.000Z",
                "username": "hogehoge"
            },
            {
                "account": "piyopiyo",
                "created_at": "2016-01-25T12:43:36.000Z",
                "email": "piyoyama@example.com",
                "group_users": [
                    {
                        "created_at": "2016-01-25T12:43:36.000Z",
                        "group_id": 1,
                        "id": 2,
                        "role": "member",
                        "status": "active",
                        "updated_at": "2016-01-25T12:43:36.000Z",
                        "user_id": 2
                    }
                ],
                "id": 2,
                "role": 0,
                "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
                "totals": [
                    {
                        "group_id": 1,
                        "paid": "30278.0",
                        "to_pay": "6685.17",
                        "user_id": 2
                    }
                ],
                "updated_at": "2016-01-27T09:29:49.000Z",
                "username": "hogehoge2"
            }
        ]
    }
]
```

## Show
groups/:id

### Response
status_code : 200

```
{
    "created_at": "2016-01-25T12:43:36.000Z",
    "description": "俺らのグループ",
    "id": 1,
    "name": "研修1G",
    "updated_at": "2016-01-25T12:43:36.000Z",
    "users_with_totals": [
        {
            "account": "fugafuga",
            "created_at": "2016-01-25T12:43:36.000Z",
            "email": "fugafuga@example.com",
            "group_users": [
                {
                    "created_at": "2016-01-25T12:43:36.000Z",
                    "group_id": 1,
                    "id": 1,
                    "role": "member",
                    "status": "active",
                    "updated_at": "2016-01-25T12:43:36.000Z",
                    "user_id": 1
                }
            ],
            "id": 1,
            "role": 1,
            "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
            "totals": [
                {
                    "group_id": 1,
                    "paid": "9586.0",
                    "to_pay": "7445.92",
                    "user_id": 1
                }
            ],
            "updated_at": "2016-01-25T12:43:36.000Z",
            "username": "hogehoge"
        },
        {
            "account": "piyopiyo",
            "created_at": "2016-01-25T12:43:36.000Z",
            "email": "piyoyama@example.com",
            "group_users": [
                {
                    "created_at": "2016-01-25T12:43:36.000Z",
                    "group_id": 1,
                    "id": 2,
                    "role": "member",
                    "status": "active",
                    "updated_at": "2016-01-25T12:43:36.000Z",
                    "user_id": 2
                }
            ],
            "id": 2,
            "role": 0,
            "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
            "totals": [
                {
                    "group_id": 1,
                    "paid": "30278.0",
                    "to_pay": "6685.17",
                    "user_id": 2
                }
            ],
            "updated_at": "2016-01-27T09:29:49.000Z",
            "username": "hogehoge2"
        }
    ]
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
    "created_at": "2016-02-08T15:41:14.318Z",
    "description": "hogehoge",
    "id": 4,
    "name": "hoge",
    "updated_at": "2016-02-08T15:41:14.318Z",
    "users_with_totals": []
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
  "created_at": "2016-01-25T12:43:36.000Z",
  "updated_at": "2016-02-11T11:34:57.459Z",
  "users_with_totals": [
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
          "paid": "9586.0",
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
          "to_pay": "6685.17",
          "group_id": 1,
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

## Destroy
[DELETE] groups/:id

### Response
status_code 200

```
{
  "id": 5,
  "name": "hoge",
  "description": "hogehoge",
  "created_at": "2016-02-11T11:34:29.000Z",
  "updated_at": "2016-02-11T11:34:29.000Z",
  "users_with_totals": [
    {
      "id": 2,
      "account": "fuga",
      "username": "fuga_user",
      "email": "fuga@example.com",
      "token": "w4vClD4SSQ221su58aYJxWQ98X4vjqGI",
      "role": 0,
      "created_at": "2016-01-25T12:43:36.000Z",
      "updated_at": "2016-02-11T06:12:35.000Z",
      "totals": [],
      "group_users": [
        {
          "id": 18,
          "group_id": 5,
          "user_id": 2,
          "created_at": "2016-02-11T11:39:11.000Z",
          "updated_at": "2016-02-11T11:39:57.000Z",
          "role": "member",
          "status": "active"
        }
      ]
    }
  ]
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
    "username": "hoge_user",
    "email": "hoge@example.com",
    "token": "EGDI+Xv/VfNPmyrbRDS3Wi5PrJCUYt0R",
    "role": 1,
    "created_at": "2016-01-25T12:43:36.000Z",
    "updated_at": "2016-02-11T11:09:02.000Z",
    "totals": [
      {
        "paid": "9586.0",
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
        "to_pay": "6685.17",
        "group_id": 1,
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
      },
      {
        "id": 19,
        "group_id": 1,
        "user_id": 2,
        "created_at": "2016-02-11T11:57:54.000Z",
        "updated_at": "2016-02-11T11:57:54.000Z",
        "role": "member",
        "status": "inviting"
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
  "created_at": "2016-01-25T12:43:36.000Z",
  "updated_at": "2016-02-11T11:34:57.000Z",
  "users_with_totals": [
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
          "paid": "9586.0",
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
          "to_pay": "6685.17",
          "group_id": 1,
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
  "id": 19,
  "group_id": 1,
  "user_id": 2,
  "created_at": "2016-02-11T11:57:54.000Z",
  "updated_at": "2016-02-11T12:24:13.294Z",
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
