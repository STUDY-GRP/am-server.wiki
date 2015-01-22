# How To Git

### 1. clone  
リポジトリをcloneする。
```
$ git clone https://github.com/STUDY-GRP/am-server.git
```
### 2. status  
ファイルの状態の確認する。
```
$ git status
```
### 3. add  
ファイルをステージングエリアへの移動する。
```
$ git add [filepattern]
```
### 4. commit  
ファイルをステージングエリアへ登録する。
```
$ git commit -m "コメント"
```
### 5. push  
#### GitHubにpushして反映する。
```
$ git push [リモート名] [ブランチ]
```
※1 clone元はorigin  
※2 デフォルトのブランチはmaster  

#### 新しく作成したブランチをリモートリポジトリにpushする。
```
$ git push origin [ブランチ名]
```

### 6. pull  
GitHubから最新の状態を取得する。
```
$ git pull [リモート名] [ブランチ]
```

### 7.branch 
新しいブランチを作成してチェックアウトする。
```
$ git checkout -b [ブランチ名]
```

### 8.rm
Gitの管理対象からファイルを削除する。  
普通にファイルを削除すると、Gitで管理されているファイルが存在しない状態になるので、下のコマンドで管理対象から削除する必要がある。  
```
$git rm [ファイル名]
```

### 9.変更の取り消し
変更の取り消しを行う。
```
$git checkout -- [ファイル名]
```