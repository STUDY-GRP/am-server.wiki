Node.jsで使用しているモジュール自体がWindowsでコンパイルできないことがあるので、LinuxやMac環境をお勧めします。

### nvmのインストール

nvmとはNode.jsのバージョン管理ツール。Windowsの場合はnvmwあります。

### node.jsのインストール

```
$ nvm install v0.10.xx
$ nvm use v0.10.xx
```
### npmインストール
v0.10.xx使用するモジュールのグローバルインストールする。

```
$ npm install -g express  
$ npm install -g coffee-script 
```

### サーバーの起動

```
$ cd am-server
$ npm install
$ DEBUG=am-server ./bin/www
```
