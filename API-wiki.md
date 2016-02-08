# API Info
### base URL
http://52.69.32.124/api/v1/

## Users Collections

### Index
/users
APIは現状あるが、使わない。
groupに紐づくusersの一覧は`group_users#index`を使う

### show
### create
### update
### destroy
### sign_in
### sign_out
### search

## Groups Collections
### Index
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
                "account": "haijima", 
                "created_at": "2016-01-25T12:43:36.000Z", 
                "email": "haijima@r.recruit.co.jp", 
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
                "username": "朏島一樹"
            }, 
            {
                "account": "matsumatsu", 
                "created_at": "2016-01-25T12:43:36.000Z", 
                "email": "matsuyama@r.recruit.co.jp", 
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
                "username": "松山勇輝"
            }
        ]
    }
]
```

### show
groups/:id
 
#### Response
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
            "account": "haijima", 
            "created_at": "2016-01-25T12:43:36.000Z", 
            "email": "haijima@r.recruit.co.jp", 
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
            "username": "朏島一樹"
        }, 
        {
            "account": "matsumatsu", 
            "created_at": "2016-01-25T12:43:36.000Z", 
            "email": "matsuyama@r.recruit.co.jp", 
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
            "username": "松山勇輝"
        }
    ]
}
```

### create
/groups

#### Request

```
{
    "group" : {
        "name" : "hoge",
        "description" : "hogehoge"
    }
}

```

#### Response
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
### update
### destroy

## GroupUsers Collections
### index
### create
### destroy
### accept

## Payments Collections
### index
### show
### create
### update
### destroy

