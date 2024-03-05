# Docker環境でPostgreSQLを使う方法

## 参考


## 環境変数


| 名前 | 重要度 | 意味 |
| :-- | :-- | :-- |
| POSTGRES_PASSWORD | 必須 | 特権ユーザパスワード ※ 同一コンテナ内では不要 |
| POSTGRES_USER | オプション | 特権ユーザ名 (default: postgres) |
| POSTGRES_DB | オプション | Dockerイメージからコンテナを生成する際の初期DB名 (default: {POSTGRES_USER} |
| POSTGRES_INITDB_ARGS | オプション | `postgre initdb`へ送信するオプション(スペース区切り) e.g.`-e POSTGRES_INIT_ARGS="--data-checksums"` |
| POSTGRES_INITDB_WALDIR | オプション | トランザクションログを保存するディレクトリパス <br />(default: PGDATAのサブディレクトリ)|