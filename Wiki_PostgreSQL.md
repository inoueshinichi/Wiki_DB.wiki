# PostgreSQL

## インストール
+ DB: `$ sudo apt[yum] install postgresql<version>`
+ サービス(サーバ): `$ sudo apt[yum] install postgresql-server`

## Version
+ 10, 11, 12, 13, 14

## サービス(サーバ)起動
+ データベースの初期化: `$ sudo postgresql-setup initdb`
+ サービスの有効化: `$ sudo systemctl enable postgresql`
+ サービスの起動: `$ sudo systemctl start postgresql`
+ サービス起動状況確認: `$ sudo systemctl status postgresql`

## ログインユーザの作成
```
$ sudo -u postgres -i psql
postgres=# create user <user> with password '<password>';
postgres=# create database <database> owner <user>;
postgres=# \q
```

## 基本コマンド
+ データベース一覧を表示: `$ psql -l`
+ 
