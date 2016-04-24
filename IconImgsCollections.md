# IconImgs Collections

## Create
[POST] /users/:user_id/icon_imgs

※ちょっとここ説明しづらい&ネイティブ側からどう送られてくるか想像できないので、相談させてください。

## Request

```
{
  icon_img: バイナリデータ
}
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
