## Подготовка базы

Создадим базу данных и подключимся к ней:
```
postgres=# create database test_db;
CREATE DATABASE
postgres=# \c test_db
You are now connected to database "test_db" as user "postgres".
```

Создадим схему и таблицы:
```
test_db=# create schema my_schema;
CREATE SCHEMA
test_db=# create table my_schema.table1(id int, value int);
CREATE TABLE
test_db=# create table my_schema.table2(id int, value int);
CREATE TABLE
```

Заполним первую таблицу данными и проверим их:
```
test_db=# insert into my_schema.table1 (id, value)
select
    g,
    g * 10
from
    generate_series(1, 100) g;
INSERT 0 100
test_db=# select * from my_schema.table1 limit 5;
 id | value 
----+-------
  1 |    10
  2 |    20
  3 |    30
  4 |    40
  5 |    50
(5 rows)
```

## Команда copy

Скопируем таблицу в CSV файл на хосте (postgres запущен в docker):
```
test_db=# \copy my_schema.table1 to 'table1.csv' with (format csv, header true, delimiter ',');
COPY 100
```

Проверим содержимое файла:
```sh
$ cat table1.csv | head -5
id,value
1,10
2,20
3,30
4,40
```

Загрузим данные из файла в таблицу `table2` и проверим ее:
```
test_db=# \copy my_schema.table2 (id, value) from 'table1.csv' with (format csv, header true, delimiter ',');
COPY 100
test_db=# select * from my_schema.table2 limit 5;
 id | value 
----+-------
  1 |    10
  2 |    20
  3 |    30
  4 |    40
  5 |    50
(5 rows)
```

## Команда pg_dump

Выполним копирование схемы в файл:
```sh
$ pg_dump -h localhost -U postgres -d test_db -n my_schema -Fc -f my_schema.dump
Password: 
$ file my_schema.dump 
my_schema.dump: PostgreSQL custom database dump - v1.16-0
```

Создадим новую базу данных и схему в ней:
```
test_db=# create database restored_db;
CREATE DATABASE
test_db=# \c restored_db
You are now connected to database "restored_db" as user "postgres".
restored_db=# create schema my_schema;
CREATE SCHEMA
```

Восстановим в новой схеме таблицу `table2`:
```sh
$ pg_restore -h localhost -U postgres -d restored_db -n my_schema -t table2 my_schema.dump
Password: 
```

Проверим содержимое таблицы:
```
restored_db=# select * from my_schema.table2 limit 5;
 id | value 
----+-------
  1 |    10
  2 |    20
  3 |    30
  4 |    40
  5 |    50
(5 rows)
```
