# PostgreSQL

## インストール
| パッケージ | コマンド |
| :-- | :-- |
| DB | `$ sudo apt[yum] install postgresql{version}` |
| サービス(サーバ) | `$ sudo apt[yum] install postgresql-server` |

## Version
+ 10, 11, 12, 13, 14

## 環境変数
| 環境変数 | 説明 |
| :-- | :-- |
| POSTGRES_PASSWORD | 特権ユーザのパスワード (必須) |
| POSTGRES_USER | 特権ユーザ名(Default: postgres) |
| POSTGRES_DB | RDBM起動時の初期DB名. (Default: POSTGRES_USER=`postgres`) |
| POSTGRES_INITDB_ARGS | `postgre initdb`へ送信するオプション(スペース区切り). e.g. `-e POSTGRES_INITDB_ARGS="--data-checksums"` |
| POSTGRES_INITDB_WALDIR | トランザクションログを保存するディレクトリパス. (Default: PGDATA=`/var/lib/postgresql/data`) |
| POSTGRES_HOST_AUTH_METHOD | すべてのデータベース・ユーザ・IPアドレスに対するホスト接続時の認証方法を指定する. Default: scram-sha-256 (>=14.x), md5 (<14.x) |
| PGDATA | DBファイルのディレクトリパス. Default: `/var/lib/postgresql/data` |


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

# pg-promiseライブラリ(Node.js)からのアクセス方法

## pg-promise
```
$ npm install pg-promise

postgre_db.js

const pgp = require('pg-promise');
let makeDB = pgp({
  // Initialization Options
  // see https://vitaly-t.github.io/pg-promise/module-pg-promise.html
  pgFormatting,
  pgNative,
  promiseLib,
  capSQL,
  schema,
  noWarnings,
  connect,
  disconnect,
  query,
  receive,
  task,
  transact,
  error,
  extend
});

const postgreConfig = {
  // connectionString: "postgres://{user}:{passwd}@{host}:{port}/{database}?ssl={ssl}&application_name={your-app-name}&fallback_application_name={your-falback-app-name}&client_encoding={encoding}"
  host: "localhost",
  port: 5432,
  database: "postgres", // default DB
  user: "postgres", // default User
  password: "your-secret-passwd",
  ssl: true,
  binary: false, // Binary Result Mode
  client_encoding: "utf-8",
  application_name: "your-app-name",
  fallback_application_name: "your-fallback-app-name",
  idleTimeoutMillis: 60000 // 60秒
  max: 30 // Max size pool
};


```

