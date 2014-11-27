# WebAPI Specifications - Client

※ 2014.11.28 暫定です。変更するかもしれません。

### *Client Side*
***
#### 認証API  
##### 概要
クライアント側はユーザーIDとパスワード「:」で繋ぎBase64エンコードしたものをAuthorizationヘッダに付加してリクエストを送信する。サーバー側は認証を行いレスポンスとしてアクセストークンを返す。  
##### Request  
**Request URL** https://[hostname]/api/1.0/auth/access_token  
**HTTP Method** POST  
**サンプルリクエスト**  
```
POST /api/1.0/auth/access_token HTTP/1.1
Host: [hostname]
Authorization:Basic bXlfdXNlcmlkOnBhc3N3b3Jk
Cache-Control:no-cache
Connection:keep-alive
:
:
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

#### 出社API
##### 概要
出社通知をサーバーに送信する。  
リクエスト時にはアクセストークンをAuthorizationヘッダーに含む形で送信する。  
##### Request
**Request URL** https://[hostname]/api/1.0/attendance_time  
**HTTP Method** POST
```
POST /api/1.0/attendance_time HTTP/1.1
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

```
#### 退社API
##### 概要
サーバーに退社通知を送信する。  
リクエスト時にはアクセストークンをAuthorizationヘッダーに含む形で送信する。   
##### Request
**Request URL** https://[hostname]/api/1.0/quitting_time  
**HTTP Method** POST  
**サンプルリクエスト**  
```
POST /api/1.0/quitting_time HTTP/1.1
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

```