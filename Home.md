# am-server wiki!!

## Gitの使い方

1. clone
```
$ git clone [Gitリポジトリ]
```
2. add

3. commit

4. push

## Node.js
### Node.jsのインストール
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