Для развертывания будем использовать docker compose. Создадим три контейнера с postgres, объединим их в одну сеть,
чтобы они могли общаться друг с другом, и пробросим порты, чтобы можно было подключиться к любому экземпляру.
Для каждого контейнера создадим отдельный том для хранения данных, чтобы база сохранялась между перезапусками
контейнеров.

```yaml
services:

  pg1:
    image: postgres:18.7
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: otus
    networks:
      - postgres_network
    ports:
      - 5431:5432
    volumes:
      - ./data/pg1:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}"]
      interval: 3s
      timeout: 1s
      retries: 5

  pg2:
    image: postgres:18.7
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: otus
    networks:
      - postgres_network
    ports:
      - 5432:5432
    volumes:
      - ./data/pg2:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}"]
      interval: 3s
      timeout: 1s
      retries: 5

  pg3:
    image: postgres:18.7
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: otus
    networks:
      - postgres_network
    ports:
      - 5433:5432
    volumes:
      - ./data/pg3:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}"]
      interval: 3s
      timeout: 1s
      retries: 5

networks:
  postgres_network:
    driver: bridge
```

Создадим таблицы в каждом контейнере:
```
$ psql -h localhost -p 5431 -d otus -U postgres
Password for user postgres: 
psql (18.7 (Ubuntu 18.7-0ubuntu0.26.04.1))
Type "help" for help.

otus=# create table test(id int generated always as identity primary key, value int);
CREATE TABLE
otus=# create table test2(id int generated always as identity primary key, str text);
CREATE TABLE
otus=# 

$ psql -h localhost -p 5432 -d otus -U postgres
Password for user postgres: 
psql (18.7 (Ubuntu 18.7-0ubuntu0.26.04.1))
Type "help" for help.

otus=# create table test(id int generated always as identity primary key, value int);
CREATE TABLE
otus=# create table test2(id int generated always as identity primary key, str text);
CREATE TABLE
otus=# 

$ psql -h localhost -p 5433 -d otus -U postgres
Password for user postgres: 
psql (18.7 (Ubuntu 18.7-0ubuntu0.26.04.1))
Type "help" for help.

otus=# create table test(id int generated always as identity primary key, value int);
CREATE TABLE
otus=# create table test2(id int generated always as identity primary key, str text);
CREATE TABLE
```

Проверим значение параметра `wal_level`, для работы логической репликации необходимо значение `logical`:
```
$ psql -h localhost -p 5431 -d otus -U postgres
Password for user postgres: 
psql (18.7 (Ubuntu 18.7-0ubuntu0.26.04.1))
Type "help" for help.

otus=# show wal_level;
 wal_level 
-----------
 replica
(1 row)
```

Изменим значение этого параметра на первом и втором экземплярах, которые являются источниками данных:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -U postgres -c "alter system set wal_level = 'logical';"
ALTER SYSTEM
$ docker exec -it hw14-replication-pg2-1 psql -U postgres -c "alter system set wal_level = 'logical';"
ALTER SYSTEM
$ docker restart hw14-replication-pg1-1 hw14-replication-pg2-1
hw14-replication-pg1-1
hw14-replication-pg2-1
```

Снова проверим значение параметра:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -U postgres -c "show wal_level;"
 wal_level 
-----------
 logical
(1 row)

$ docker exec -it hw14-replication-pg2-1 psql -U postgres -c "show wal_level;"
 wal_level 
-----------
 logical
(1 row)
```

Проверим содержимое файла `pg_hba.conf`, подключения должны работать:
```sh
$ docker exec -it hw14-replication-pg2-1 sh -c 'cat "$PGDATA/pg_hba.conf" | tail -1'
host all all all scram-sha-256
```

Создадим публикации для мастер-таблиц:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -d otus -U postgres -c "create publication pub_test for table test;"
CREATE PUBLICATION
$ docker exec -it hw14-replication-pg2-1 psql -d otus -U postgres -c "create publication pub_test for table test2;"
CREATE PUBLICATION
```

Создадим подписки:
```sh
$ docker exec -it hw14-replication-pg2-1 psql -d otus -U postgres -c "create subscription sub_test connection 'host=pg1 port=5432 dbname=otus user=postgres password=postgres' publication pub_test;"
NOTICE:  created replication slot "sub_test" on publisher
CREATE SUBSCRIPTION
$ docker exec -it hw14-replication-pg3-1 psql -d otus -U postgres -c "create subscription sub_test13 connection 'host=pg1 port=5432 dbname=otus user=postgres password=postgres' publication pub_test;"
NOTICE:  created replication slot "sub_test13" on publisher
CREATE SUBSCRIPTION
$ docker exec -it hw14-replication-pg1-1 psql -d otus -U postgres -c "create subscription sub_test21 connection 'host=pg2 port=5432 dbname=otus user=postgres password=postgres' publication pub_test;"
NOTICE:  created replication slot "sub_test21" on publisher
CREATE SUBSCRIPTION
$ docker exec -it hw14-replication-pg3-1 psql -d otus -U postgres -c "create subscription sub_test23 connection 'host=pg2 port=5432 dbname=otus user=postgres password=postgres' publication pub_test;"
NOTICE:  created replication slot "sub_test23" on publisher
CREATE SUBSCRIPTION
```

Проверим состояние подписок на всех экземплярах:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -U postgres -c "select subname, pid, received_lsn, latest_end_lsn from pg_stat_subscription;"
  subname   | pid  | received_lsn | latest_end_lsn 
------------+------+--------------+----------------
 sub_test21 | 3126 | 0/1C66DB0    | 0/1C66DB0
(1 row)

$ docker exec -it hw14-replication-pg2-1 psql -U postgres -c "select subname, pid, received_lsn, latest_end_lsn from pg_stat_subscription;"
 subname  | pid  | received_lsn | latest_end_lsn 
----------+------+--------------+----------------
 sub_test | 2673 | 0/1C66078    | 0/1C66078
(1 row)

$ docker exec -it hw14-replication-pg3-1 psql -U postgres -c "select subname, pid, received_lsn, latest_end_lsn from pg_stat_subscription;"
  subname   | pid  | received_lsn | latest_end_lsn 
------------+------+--------------+----------------
 sub_test13 | 5101 | 0/1C66078    | 0/1C66078
 sub_test23 | 5427 | 0/1C66DB0    | 0/1C66DB0
(2 rows)
```

Вставим строку в таблицу `test` первого экземпляра:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -d otus -U postgres -c "insert into test(value) values(10);"
INSERT 0 1
```

Проверим содержимое этой таблицы на втором и третьем экземпляре, данные появились:
```sh
$ docker exec -it hw14-replication-pg2-1 psql -d otus -U postgres -c "select * from test;"
 id | value 
----+-------
  1 |    10
(1 row)

$ docker exec -it hw14-replication-pg3-1 psql -d otus -U postgres -c "select * from test;"
 id | value 
----+-------
  1 |    10
(1 row)
```

Вставим строку в таблицу `test2` второго экземпляра:
```sh
$ docker exec -it hw14-replication-pg2-1 psql -d otus -U postgres -c "insert into test2(str) values('foo');"
INSERT 0 1
```

Проверим эту таблицу на первом и третьем экземпляре, данные появились:
```sh
$ docker exec -it hw14-replication-pg1-1 psql -d otus -U postgres -c "select * from test2;"
 id | str 
----+-----
  1 | foo
(1 row)

$ docker exec -it hw14-replication-pg3-1 psql -d otus -U postgres -c "select * from test2;"
 id | str 
----+-----
  1 | foo
(1 row)
```