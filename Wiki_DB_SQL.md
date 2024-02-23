# 基本的なSQL構文
+
+

## 参考
+
+

## スキーマ

| 名前 | DB | 名前 |
| :-- | :-- | :-- |
| information_schema | 全SQL | DBのメタ情報を管理 |
| pg_catalog | PostgreSQL | システム的に備えている独自情報 |
| pg_toast | PostgreSQL | 可変長データ型(byte, varchar(n))を実現する仕組み |
| pg_temp_[バックエンドID] | PostgreSQL | CREATE TEMP TABLE で作成した一時テーブルを管理 |
| pg_toast_temp_[バックエンドID] | PostgreSQL | pg_toast + pg_temp |
| public | - | 標準で使用されるスキーマ. テーブルやインデックスを新規作成すると, この管理下に入る |


### テーブルの作成
+ CREATE TABLE {table} (col1 type[, col2 type, ...])

```
CREATE TABLE weather(
  city varchar(80),
  temp_lo int,
  temp_hi int,
  prep real,
  date date
);
```

### レコードの挿入
+ INSERT INTO {table} (col1[, col2, ...]) VALUES(val1[, val2, ...])

```
INSERT INTO weather (city, temp_lo, temp_hi, prep, date)
  VALUES ('San Francisco', 46, 50, 0.25, '1994-11-27')
```

### テーブルへの問い合わせ
+ SELECT * FROM weather
+ SELECT city, temp_lo, temp_hi, prep, date FROM weather
+ SELECT city, (temp_lo + temp_hi) / 2 AS temp_avg, date FROM weather
+ SELECT * FROM weather WHERE city='San Francisco' AND prep > 0.0
+ SELECT * FROM weather ORDER BY city;
+ SELECT * FROM weather ORDER BY. city, temp_lo

### テーブル間の結合
+ e.g. weatherテーブルとcitiesテーブルの結合
+ SELECT * FROM weather, cities WHERE city=name
+ SELECT weather.city, weather.temp_lo, weather.temp_hi, weather.prep, weather.date, cities.location FROM weather, cities WHERE cities.name = weather.city
+ SELECT * FROM weather INNER JOIN cities ON (weather.city = cities.name)
+ SELECT * FROM weather LEFT OUTER JOIN cities ON (weather.city = cities.name)
* 