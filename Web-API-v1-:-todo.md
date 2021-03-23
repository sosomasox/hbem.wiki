## 予定データの取得
下記に示すエンドポイントに対して**GETメソッド**を送ることで、行動予定に関する予定データを取得することができる


### エンドポイントの形式
```
GET http://endpoint/api/v1/todo
GET http://endpoint/api/v1/todo/date/[date]
```

| リソースパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **date** | 必須  | 行動予定の日付 | String |


### リクエストの例
**説明**
すべての行動データを返す

```
curl http://localhost:3002/api/v1/todo
```


### レスポンスの例
```
[
  {
    "_id": "6059d1af54d3b0296bde8058",
    "uid": 1000,
    "date": "2021-01-30",
    "content": "going_out",
    "done": true,
    "createdAt": "2021-01-29T13:21:17.230Z",
    "updatedAt": "2021-01-30T00:00:15.330Z"
  },
  {
    "_id": "6059d1c754d3b0296bde8059",
    "uid": 1000,
    "date": "2021-01-31",
    "content": "going_out",
    "done": false,
    "createdAt": "2021-01-30T15:55:37.660Z",
    "updatedAt": "2021-01-30T15:55:37.660Z"
  }
]
```


### リクエストの例
**説明**
リソースパラメータである _**"date"**_ によって指定された特定の日付に行われる予定の予定データを返す

```
curl http://localhost:3002/api/v1/todo/date/2021-01-31
```


### レスポンスの例
```
[
  {
    "_id": "6059d1c754d3b0296bde8059",
    "uid": 1000,
    "date": "2021-01-31",
    "content": "going_out",
    "done": false,
    "createdAt": "2021-01-30T15:55:37.660Z",
    "updatedAt": "2021-01-30T15:55:37.660Z"
  }
]
```


&nbsp;


## 予定データの作成
下記に示すエンドポイントに対して**POSTメソッド**を送ることで、行動予定に関する予定データを作成することができる


### エンドポイントの形式
```
POST http://endpoint/api/v1/todo
```

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **uid**       | 必須  | ユーザID | Number |
| **content**  | 必須  | 予定された宅内行動 | String |
| **date**      | 必須  | 予定された日付 | String |
| **done**     | 必須  | 予定された宅内行動が行われたことを表すフラグ | Boolean |


### リクエストボディの例
```
{
  "uid": 1000,
  "content": "going_out",
  "date": "2021-02-01,
  "done": false
}
```


### リクエストの例
```
curl -X POST -H "Content-Type: application/json" -d '{"uid": 1000, "content": "going_out", "date": "2021-02-01", "done": false}' http://localhost:3002/api/v1/todo
```


&nbsp;


## 予定データの更新
下記に示すエンドポイントに対して**PUTメソッド**を送ることで、 **_"\_id"_** パラメータによって指定された行動予定に関する予定データを更新することができる


### エンドポイントの形式
```
PUT http://endpoint/api/v1/activities/id/[_id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 宅内行動に関する行動データにつけられている固有のID |

| リクエストパラメータ | 必須 | 説明 | 型 |
|:---:|:---:|:---:|:---:|
| **uid**       | 必須  | ユーザID | Number |
| **content**  | 必須  | 予定された宅内行動 | String |
| **date**      | 必須  | 予定された日付 | String |
| **done**     | 必須  | 予定された宅内行動が行われたことを表すフラグ | Boolean |


### リクエストボディの例
```
{
  "uid": 1000,
  "content": "going_out",
  "date": "2021-02-01,
  "done": true
}
```


### リクエストの例
```
curl -X POST -H "Content-Type: application/json" -d '{"uid": 1000, "content": "going_out", "date": "2021-01-31", "done": true}' http://localhost:3002/api/v1/todo/6059d1c754d3b0296bde8059
```


&nbsp;



## 予定データの削除
下記に示すエンドポイントに対して**DELETEメソッド**を送ることで、**_"\_id"_** パラメータによって指定された行動予定に関する予定データを削除することができる


### エンドポイントの形式
```
DELETE http://endpoint/api/v1/todo/id/[_id]
```

| リソースパラメータ | 必須 | 説明 |
|:---:|:---:|:---:|
| **_id** | 必須  | 宅内行動に関する行動データにつけられている固有のID |


### リクエストの例
```
curl -X DELETE http://localhost:3002/api/v1/todo/id/60158179d5dcff6bc1c82793
```


### レスポンスの例
```
{
  "message": "Success!"
}
```