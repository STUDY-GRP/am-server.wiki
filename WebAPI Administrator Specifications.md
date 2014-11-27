# WebAPI Specifications - Administrator
※ 2014.11.18 暫定です。変更するかもしれません。
### *Administrator Side*
***
#### ログインAPI
##### 概要
クライアント側は管理ユーザーIDとパスワード「:」で繋ぎBase64エンコードしたものをAuthorizationヘッダに付加してリクエストを送信する。サーバー側は認証を行いレスポンスとしてアクセストークンを返す。  
**Request URL** https://[hostname]/admin/api/1.0/login  
**HTTP Method** POST
##### Request
**サンプルリクエスト**
```
POST /admin/api/1.0/login HTTP/1.1
Host: [hostname]
Authorization:Basic bXlfdXNlcmlkOnBhc3N3b3Jk
Cache-Control:no-cache
Connection:keep-alive。

```
##### Response
**サンプルレスポンス**
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
    "access_token" : ‹access_token›,
    "sid" : ‹session_id›
}
```
#### ログアウトAPI
##### 概要
管理機能からログアウトする。この時、アクセストークンを破棄する。  
リクエスト時にはアクセストークンをAuthorizationヘッダーに含む形で送信する。  
##### Request
**Request URL** https://[hostname]/admin/api/1.0/logout  
**HTTP Method** GET  
**サンプルリクエスト**
```
GET /admin/api/1.0/logout HTTP/1.1
Host: [hostname]
Authorization: Bearer ‹access_token›
```
##### Response
**サンプルレスポンス**
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
。
```
#### ユーザー登録API
##### 概要
一般ユーザーを登録する。  
リクエスト時にはアクセストークンをAuthorizationヘッダーに含む形で送信する。  
**Request URL** https://[hostname]/admin/api/1.0/user  
**HTTP Method** POST  
##### Request
**サンプルリクエスト**
```
POST /admin/api/1.0/user HTTP/1.1
Host: [hostname]
Authorization: Bearer ‹access_token›

{
    "user_id" : <user_id>,
    "password": <password>,
    "user_name": <username>
}
```
##### Response
**サンプルレスポンス**
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

```
#### 勤怠取得API
##### 概要
ユーザーと年月を入力して勤怠情報を取得する  
リクエスト時にはアクセストークンをAuthorizationヘッダーに含む形で送信する。  
##### Request
**Request URL** https://[hostname]/admin/api/1.0/attendance/*[user id]*/*[year]*/*[month]*  
**HTTP Method** GET    
**サンプルリクエスト**
```
POST /admin/api/1.0/attendance/[user id]/[year]/[month] HTTP/1.1
Host: [hostname]
Authorization: Bearer ‹access_token›
```
##### Response
**サンプルレスポンス**
```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
    "year" : <year>,
    "month" : <month>,
    "list" :[ 
        {"day": <day>, "attendance_time" <attendance_time>, "quitting_time": <quitting_time>}, ...
    ]
}
```