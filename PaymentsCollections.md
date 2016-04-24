# Payments Collections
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
