# 基本的なSQL構文
+
+

## 参考
+
+

## SQL

### DDM

### テーブルの作成
+ `CREATE TABLE {table} (col1 type[, col2 type, ...])`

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
+ `INSERT INTO {table} (col1[, col2, ...]) VALUES(val1[, val2, ...])`

```
INSERT INTO weather (city, temp_lo, temp_hi, prep, date)
  VALUES ('San Francisco', 46, 50, 0.25, '1994-11-27')
```

