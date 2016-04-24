## GET /api/v1/groups
期待したデータの一覧が取得されていること.

### Example

#### Request
```
GET /api/v1/groups HTTP/1.1
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q=0.5
Content-Length: 0
Content-Type: application/x-www-form-urlencoded
Host: www.example.com
Token: 68dpypRom/G7sXVAaFQz6JvGNNLDDBWE
Uid: 73
```

#### Response
```
HTTP/1.1 200
Cache-Control: max-age=0, private, must-revalidate
Content-Length: 557
Content-Type: application/json; charset=utf-8
ETag: "948d8d91a95b56d0f757d74fbe069b2b"
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: b474294a-234f-403e-bb8c-72db49a87707
X-Runtime: 0.007387
X-XSS-Protection: 1; mode=block

[
  {
    "id": 81,
    "name": "幻影旅団",
    "description": "所詮虫けらの戯言、俺の心には響かない",
    "created_at": "2016-04-24T23:07:30.000+09:00",
    "updated_at": "2016-04-24T23:07:30.000+09:00",
    "active_users": [

    ],
    "invited_users": [
      {
        "id": 73,
        "account": "sign_in_user",
        "username": "ganbaruhito",
        "email": "sign-in-email@example.com",
        "token": "68dpypRom/G7sXVAaFQz6JvGNNLDDBWE",
        "role": 0,
        "created_at": "2016-04-24T23:07:30.000+09:00",
        "updated_at": "2016-04-24T23:07:30.000+09:00",
        "reset_password_token": null,
        "reset_password_at": null,
        "icon_img": {
          "url": null
        },
        "totals": [

        ]
      }
    ]
  }
]
```

## POST /api/groups
期待したデータが取得されていること.

### Example

#### Request
```
POST /api/v1/groups HTTP/1.1
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q=0.5
Content-Length: 140
Content-Type: application/x-www-form-urlencoded
Host: www.example.com
Token: vSji816oOK+EOCMQoDcMATvWVZ/wgny6
Uid: 80

group[name]=%E5%8D%81%E6%9C%AC%E5%88%80&group[description]=%E5%B0%96%E9%96%A3%E3%81%AF%E5%85%A5%E3%82%8C%E3%81%AA%E3%81%8B%E3%81%A3%E3%81%9F
```

#### Response
```
HTTP/1.1 200
Cache-Control: max-age=0, private, must-revalidate
Content-Length: 525
Content-Type: application/json; charset=utf-8
ETag: "7d0a2d8a951367b1ddd610b8761b20ef"
Set-Cookie: request_method=POST; path=/
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: a1834e77-e239-43ee-8ea9-a2549f50600b
X-Runtime: 0.012190
X-XSS-Protection: 1; mode=block

{
  "id": 86,
  "name": "十本刀",
  "description": "尖閣は入れなかった",
  "created_at": "2016-04-24T23:07:30.348+09:00",
  "updated_at": "2016-04-24T23:07:30.348+09:00",
  "active_users": [
    {
      "id": 80,
      "account": "sign_in_user",
      "username": "ganbaruhito",
      "email": "sign-in-email@example.com",
      "token": "vSji816oOK+EOCMQoDcMATvWVZ/wgny6",
      "role": 0,
      "created_at": "2016-04-24T23:07:30.000+09:00",
      "updated_at": "2016-04-24T23:07:30.000+09:00",
      "reset_password_token": null,
      "reset_password_at": null,
      "icon_img": {
        "url": null
      },
      "totals": [

      ]
    }
  ],
  "invited_users": [

  ]
}
```

## PATCH /api/groups/:id
期待したデータが取得されていること.

### Example

#### Request
```
PATCH /api/v1/groups/89 HTTP/1.1
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q=0.5
Content-Length: 18
Content-Type: application/x-www-form-urlencoded
Host: www.example.com
Token: XwsQPc+TaD2GoGkiq2plF7NlD3cN8ZBp
Uid: 82

group[name]=X-LAWS
```

#### Response
```
HTTP/1.1 200
Cache-Control: max-age=0, private, must-revalidate
Content-Length: 516
Content-Type: application/json; charset=utf-8
ETag: "fc55903bb6eb06d0b957dc0c7e66bef1"
Set-Cookie: request_method=PATCH; path=/
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: 1c3f1420-cdf6-4316-a074-19cdd1478055
X-Runtime: 0.010444
X-XSS-Protection: 1; mode=block

{
  "id": 89,
  "name": "X-LAWS",
  "description": "多くは語れない",
  "created_at": "2016-04-24T23:07:30.000+09:00",
  "updated_at": "2016-04-24T23:07:30.399+09:00",
  "active_users": [

  ],
  "invited_users": [
    {
      "id": 82,
      "account": "sign_in_user",
      "username": "ganbaruhito",
      "email": "sign-in-email@example.com",
      "token": "XwsQPc+TaD2GoGkiq2plF7NlD3cN8ZBp",
      "role": 0,
      "created_at": "2016-04-24T23:07:30.000+09:00",
      "updated_at": "2016-04-24T23:07:30.000+09:00",
      "reset_password_token": null,
      "reset_password_at": null,
      "icon_img": {
        "url": null
      },
      "totals": [

      ]
    }
  ]
}
```

## DELETE /api/groups/:id
指定したデータが削除されていること.

### Example

#### Request
```
DELETE /api/v1/groups/96 HTTP/1.1
Accept: text/xml,application/xml,application/xhtml+xml,text/html;q=0.9,text/plain;q=0.8,image/png,*/*;q=0.5
Content-Length: 0
Content-Type: application/x-www-form-urlencoded
Host: www.example.com
Token: ymFJFIgeh5hui4tmYUKJkJh/B1XDt4+R
Uid: 86
```

#### Response
```
HTTP/1.1 200
Cache-Control: max-age=0, private, must-revalidate
Content-Length: 525
Content-Type: application/json; charset=utf-8
ETag: "704121fb2e929e5952b7fc88c6518f92"
Set-Cookie: request_method=DELETE; path=/
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: 79505efe-4017-4bf9-ad53-4745474a1b08
X-Runtime: 0.007977
X-XSS-Protection: 1; mode=block

{
  "id": 96,
  "name": "南斗五車星",
  "description": "多くは語れない",
  "created_at": "2016-04-24T23:07:30.000+09:00",
  "updated_at": "2016-04-24T23:07:30.000+09:00",
  "active_users": [

  ],
  "invited_users": [
    {
      "id": 86,
      "account": "sign_in_user",
      "username": "ganbaruhito",
      "email": "sign-in-email@example.com",
      "token": "ymFJFIgeh5hui4tmYUKJkJh/B1XDt4+R",
      "role": 0,
      "created_at": "2016-04-24T23:07:30.000+09:00",
      "updated_at": "2016-04-24T23:07:30.000+09:00",
      "reset_password_token": null,
      "reset_password_at": null,
      "icon_img": {
        "url": null
      },
      "totals": [

      ]
    }
  ]
}
```
