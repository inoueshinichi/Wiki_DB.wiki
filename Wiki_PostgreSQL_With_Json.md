# PostgreSQLでJSONファイルを扱う方法

## 参考
+

## JSONの型
+ json型・・・テキストで保存. DBでの処理関数が走る毎に解析が実行される.
+ jsonb型・・・解析済みのバイナリ形式で保存する(最初の格納時が重いが、その後の処理関数が高速). インデックスをサポート
+ 基本的にjsonb型を使用する.

```
e.g.

// テーブル作成時
CREATE TABLE "Account" ("id" SERIAL NOT NULL, "friends" jsonb NOT NULL)

// 登録(jsonb)
json_build_object()関数を使用すると便利
INSERT INTO Account (~, friends, ~) VALUES(~, json_build_object('key', 'value', json_build_object('nested', 'nestedvalue'))

// 検索(->>)
TEXT型による完全一致で検索可能.
SELECT * FROM Account WHERE friends --> 'key' = 'value';

// ネスト回想には(->)でアクセス
SELECT * FROM Account WHERE friends -> 'nest' -> 'nested' = 'nested_value';
```

