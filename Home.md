# am-server wiki!!

#### [How To Git](https://github.com/STUDY-GRP/am-server/wiki/How-To-Git)
Gitコマンドの使い方のメモ書きです。

#### 実行環境の作成
Node.jsで使用しているモジュール自体がWindowsでコンパイルできないことがあるので、LinuxやMac環境をお勧めします。

##### nvmのインストール
nvmとはNode.jsのバージョン管理ツール。Windowsの場合はnvmwあります。

##### node.jsのインストール
```
nvm install v0.10.xx
nvm use v0.10.xx
```

##### npmインストール
v0.10.xx使用するモジュールのグローバルインストールする。
```
$ npm install -g express  
$ npm install -g coffee-script 
```
#### サーバーの起動

```
$ cd am-server
$ npm install
$ DEBUG=am-server ./bin/www
```
