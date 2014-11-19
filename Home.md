# am-server wiki!!

#### [How To Git](https://github.com/STUDY-GRP/am-server/wiki/How-To-Git)
Gitコマンドの使い方のメモ書きです。

#### Node.js
#### Node.jsのインストール
#### nvmのインストール
1. nvmとは
Node.jsのバージョン管理ツール。Windowsの場合はnvmwあります。

#### nodeのインストール
```
nvm install v0.10.xx
nvm use v0.10.xx
```

#### npmインストール
v0.10.xx使用するモジュールのグローバルインストールする。
```
$ npm install -g express  
$ npm install -g coffee-script 
```

### サーバーの起動

```
$cd am-server
$ npm install
$ DEBUG=am-server ./bin/www
```