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
| ユーザー名とデータベースを指定して接続 | `$ psql -U {user}　-d {database}` |

## 基本コマンド
| 指示 | コマンド |
| :-- | :-- |
| テーブル一覧の表示 | `<database>=# \dt;` |
| テーブル構造の表示 | `<database>=# \d {table};` |
| テーブル内データの一覧表示 | `<database>=# SELECT * FROM {table};` |
| データの更新 | `<database>=# UPDATE {table} SET {update_contents};` |
| データの削除 | `<database>=# DELETE * FROM {table} WHERE {condition};` |
| テーブルオーナーの変更 | `<database>=# ALERT TABLE {table} OWNER TO {owner};` |
| カラムの追加 | `<database>=# ALTER TABLE {table} ADD {column} {data_type};` |
| カラムの削除 | `<database>=# ALTER TABLE {table} DROP {column};` |
| カラムの変更 | `<database>=# ALTER TABLE {table} RENAME {column} TO {new_column};` |
| カラムのデータ型を変更する | `<database>=# ALTER TABLE {table} ALTER {column} TYPE {data_type};` |
