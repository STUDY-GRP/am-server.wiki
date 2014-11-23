# WebAPI Specifications - Administrator
※ 2014.11.18 暫定です。変更するかもしれません。
### *Administrator Side*
***
#### ログインAPI
**Request URL** https://[hostname]/admin/api/1.0/login  
**HTTP Method** POST
##### 概要
管理者ユーザーIDとパスワードでログインを行い、アクセストークンを返す。
##### Request
```
TODO:ここに記載予定。
```
##### Response
```
TODO:ここに記載予定。
```
#### ログアウトAPI
##### 概要
管理機能からログアウトする。この時、アクセストークンを破棄する。
##### Request
**Request URL** https://[hostname]/admin/api/1.0/logout  
**HTTP Method** GET  
```
TODO:ここに記載予定。
```
##### Response
```
TODO:ここに記載予定。
```
#### ユーザー登録API
##### 概要
一般ユーザーを登録する。
**Request URL** https://[hostname]/admin/api/1.0/user  
**HTTP Method** POST  
##### Request
```
TODO:ここに記載予定。
```
##### Response
```
TODO:ここに記載予定。
```
#### 勤怠取得API
##### 概要
ユーザーと年月を入力して勤怠情報を取得する
##### Request
**Request URL** https://[hostname]/admin/api/1.0/attendance/*[user id]*/*[year]*/*[month]*  
**HTTP Method** GET  
```
TODO:ここに記載予定。
```
##### Response
```
TODO:ここに記載予定。
```