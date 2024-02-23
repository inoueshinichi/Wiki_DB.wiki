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

#### 内部結合

#### 外部結合

##### 左側外部結合
+ 左外部結合の左側に位置するテーブルは、少なくとも1回出力される。
+ 一致しない右側テーブルの列のセルにはNULLに置換される。

##### 右側外部結合
+ 

##### 完全外部結合


#### 自己結合
+ 

```
SELECT w1.city, w1.temp_lo AS low, w1.temp_hi AS high, w2.city, w2.temp_lo, w2.temp_hi AS high
FROM weather w1, weather w2
WHERE w1.temp_lo < w2.temp_lo
AND w1.temp_hi > w2.temp_hi
```

```
SELECT * FROM weather w, cities c WHERE w.city = c.name
```

### WHERE句
+ グループ化や集約前に行を条件で選択
+ `=, <>, <, <=, >, >=, IN, EXISTS`

### GROUP BY句 
+ 都市ごとに最低気温の最大値を求める
```
SELECT city, max(temp_lo) FROM weather GROUP BY city
```

### HAVING句
+ GOURP BYで集約した各行に条件フィルタを適用する
```
SELECT city, max(temp_lo) FROM weather GROUP BY city HAVING max(temp_lo) < 40
```

### LIKE句
+ パターンマッチング

```
SELECT city, max(temp_lo) FROM weather
  WHERE city LIKE 'S%'(1)
  GROUP BY city
  HAVING max(temp_lo) < 40
```


## 集約関数
+ WHERE句で使用禁止.
+ max
+ min
+ sum
+ count
+ e.g. `SELECT max(temp_lo) FROM weather`

## 副問い合わせ
+ 副問い合わせで、WHERE句で集約関数を使えたと想定するケースと同じ効果を得ることができる

```
// NG
SELECT city FROM weather WHERE temp_lo = max(temp_lo)

// OK
SELECT city FROM weather WHERE temp_lo = (SELECT max(temp_lo) FROM weather)
```

## 更新
+ `UPDATE {table} SET {col1} = {val1}[, {col2} = {val2}]`

```
UPDATE weather SET temp_hi = temp_hi - 2, temp_lo = temp_lo - 2
  WHERE data > '1994-11-28'
```

## 削除
+ DELETE FROM {table} WHERE {col} = {val}

### テーブル全消し(やってはいけない)
+ DELETE FROM {table}


