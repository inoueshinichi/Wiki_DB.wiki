# PostgreSQL

## インストール
| パッケージ | コマンド |
| :-- | :-- |
| DB | `$ sudo apt[yum] install postgresql{version}` |
| サービス(サーバ) | `$ sudo apt[yum] install postgresql-server` |

## Version
+ 10, 11, 12, 13, 14

## サービス(サーバ)起動
| 指示 | コマンド |
| :-- | :-- |
| データベースの初期化 | `$ sudo postgresql-setup initdb` |
| サービスの有効化 | `$ sudo systemctl enable postgresql` |
| サービスの起動 | `$ sudo systemctl start postgresql` |
| サービス起動状況確認 | `$ sudo systemctl status postgresql` |

## データベース一覧の確認
```
$ psql -U postgres -l
```

## ログインユーザの作成
```
$ psql -U postgres -d postgres
postgres=# CREATE USER {user} WITH PASSWORD {password};
postgres=# \q
```

## データベースの作成
```
$ psql -U postgres -d postgres
postgres=# CREATE DATABASE {database} OWNER {user}
postgres=# \q
```

## 接続
| 指示 | コマンド |
| :-- | :-- |
| データベースへの接続 | `$ psql -d {dbname}` |
| デフォルトのデータベースに接続 | `$ psql -d postgres` |
| データベースとユーザー名を指定して接続 | `$ psql -d {database} -U {user}` |

## 基本コマンド
| 指示 | コマンド |
| :-- | :-- |
| データベース一覧を表示 | `$ psql -l` |
| データベースを指定して接続 | `$ psql -d {database}` |
| テーブル一覧の表示 | `<database>=# \dt;` |
| テーブル構造の表示 | `<database>=# \d {table};` |
| テーブル内データの一覧表示 | `<database>=# select * from {table};` |
| データの更新 | `<database>=# update {table} set {update_contents};` |
| データの削除 | `<database>=# delete from {table} where {condition};` |
| テーブルオーナーの変更 | `<database>=# alter table {table} owner to {owner};` |
| カラムの追加 | `<database>=# alter table {table} add {column} {data_type};` |
| カラムの削除 | `<database>=# alter table {table} drop {column};` |
| カラムの変更 | `<database>=# alter table {table} rename {column} to {new_column};` |
| カラムのデータ型を変更する | `<database>=# alter table {table} alter {column} type {data_type};` |
