## Ожидание больше 200 мс

Создадим новую базу данных и подключимся к ней:
```
$ psql -h localhost -U postgres
Password for user postgres: 
psql (18.6 (Ubuntu 18.6-0ubuntu0.26.04.1))
Type "help" for help.

postgres=# create database locks_test;
CREATE DATABASE
postgres=# \c locks_test
You are now connected to database "locks_test" as user "postgres".
```

Включим вывод в лог сообщений о блокировке, если она длится более 200 мс:
```
locks_test=# show deadlock_timeout;
 deadlock_timeout 
------------------
 1s
(1 row)

locks_test=# alter system set deadlock_timeout = '200ms';
ALTER SYSTEM
locks_test=# show log_lock_waits;
 log_lock_waits 
----------------
 off
(1 row)

locks_test=# alter system set log_lock_waits = on;
ALTER SYSTEM
locks_test=# select pg_reload_conf();
 pg_reload_conf 
----------------
 t
(1 row)

locks_test=# show deadlock_timeout;
 deadlock_timeout 
------------------
 200ms
(1 row)

locks_test=# show log_lock_waits;
 log_lock_waits 
----------------
 on
(1 row)
```

Создадим тестовую таблицу:
```
locks_test=# create table products (id int, amount int);
CREATE TABLE
locks_test=# insert into products values (1, 10), (2, 20);
INSERT 0 2
```

Воспроизведем блокировку. Для этого откроем две сессии к базе данных. Чтобы различать их, изменим приглашение ввода в каждой сессии.

Сессия 1:
```
locks_test=# \set PROMPT1 '%/%R%x (1) %# '
locks_test= (1) #
```

Сессия 2:
```locks_test=# \set PROMPT1 '%/%R%x (2) %# '
locks_test= (2) #
```

Начнем транзакцию в каждой сессии и попытаемся обновить одну и ту же строку таблицы.

Сессия 1:
```
locks_test= (1) # begin;
BEGIN

locks_test=* (1) # update products set amount = amount + 1 where id = 1;
UPDATE 1
```

Сессия 2:
```
locks_test= (2) # begin;
BEGIN
locks_test=* (2) # update products set amount = amount + 1 where id = 1;
```

Логи:
```
2026-11-27 18:34:43.009 UTC [2458] LOG:  process 2458 still waiting for ShareLock on transaction 768 after 200.098 ms
2026-11-27 18:34:43.009 UTC [2458] DETAIL:  Process holding the lock: 209. Wait queue: 2458.
2026-11-27 18:34:43.009 UTC [2458] CONTEXT:  while updating tuple (0,1) in relation "products"
2026-11-27 18:34:43.009 UTC [2458] STATEMENT:  update products set amount = amount + 1 where id = 1;
```

Зафиксируем транзакцию в первой сессии:
```
locks_test=* (1) # commit;
COMMIT
```

При этом в логах получим сообщение о захвате блокировки:
```
2026-11-27 18:38:10.714 UTC [2458] LOG:  process 2458 acquired ShareLock on transaction 768 after 207904.756 ms
2026-11-27 18:38:10.714 UTC [2458] CONTEXT:  while updating tuple (0,1) in relation "products"
2026-11-27 18:38:10.714 UTC [2458] STATEMENT:  update products set amount = amount + 1 where id = 1;
```

Обновление строки во второй сессии после этого завершится:
```
locks_test=* (2) # update products set amount = amount + 1 where id = 1;
UPDATE 1
locks_test=* (2) # commit;
COMMIT
```

## Использование pg_locks

Посмотрим содержимое представления `pg_locks` до изменения строки:
```
locks_test= (1) # select * from pg_locks;
  locktype  | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid |      mode       | granted | fastpath | waitstart 
------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-----+-----------------+---------+----------+-----------
 relation   |    16389 |    12073 |      |       |            |               |         |       |          | 45/12              | 430 | AccessShareLock | t       | t        | 
 virtualxid |          |          |      |       | 45/12      |               |         |       |          | 45/12              | 430 | ExclusiveLock   | t       | t        | 
(2 rows)
```

Видим две захваченных блокировки:
1. `AccessShareLock` на само представление `pg_locks`, захваченная для выполнения запроса;
2. `ExclusiveLock` на виртуальный идентификатор транзакции, созданной для запроса к представлению.

Обновим строку таблицы в первой сессии:
```
locks_test= (1) # begin;
BEGIN
locks_test=* (1) # update products set amount = 100 where id = 1;
UPDATE 1
```

Проверим блокировки:
```
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid |       mode       | granted | fastpath | waitstart 
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-----+------------------+---------+----------+-----------
 relation      |    16389 |    12073 |      |       |            |               |         |       |          | 45/21              | 430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 45/21              | 430 | RowExclusiveLock | t       | t        | 
 virtualxid    |          |          |      |       | 45/21      |               |         |       |          | 45/21              | 430 | ExclusiveLock    | t       | t        | 
 transactionid |          |          |      |       |            |           770 |         |       |          | 45/21              | 430 | ExclusiveLock    | t       | f        | 
(4 rows)
```

Появились новые блокировки:
1. `transactionid` на номер открытой транзакции;
2. `relation` на изменяемую таблицу.


Обновим эту же строку во второй сессии:
```
locks_test= (2) # begin;
BEGIN
locks_test=* (2) # update products set amount = 100 where id = 1;
```

Получим следующие блокировки:
```
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid  |       mode       | granted | fastpath |           waitstart           
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+------+------------------+---------+----------+-------------------------------
 relation      |    16389 |     2663 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |     1259 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |    12073 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |     2662 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 45/21              |  430 | RowExclusiveLock | t       | t        | 
 relation      |    16389 |     3455 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 transactionid |          |          |      |       |            |           770 |         |       |          | 45/21              |  430 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 45/21      |               |         |       |          | 45/21              |  430 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 38/8               | 5194 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           770 |         |       |          | 38/8               | 5194 | ShareLock        | f       | f        | 2026-12-12 17:31:22.899808+00
 transactionid |          |          |      |       |            |           771 |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | f        | 
 tuple         |    16389 |    16390 |    0 |     1 |            |               |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 38/8       |               |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | t        | 
(13 rows)
```

Помимо блокировок, относящихся к служебный представлениям и таблицам, существует несколько блокировок, созданных второй транзакцией:
1. `relation` на изменяемую таблицу;
2. `tuple` на изменяемую строку;
3. `transactionid` на номер транзакции из первой сессии, эта блокировка не захвачена.

В сессии 3 снова обновим эту же строку:
```
locks_test= (3) # begin;
BEGIN
locks_test=* (3) # update products set amount = 100 where id = 1;
```

Проверим блокировки:
```
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid  |       mode       | granted | fastpath |           waitstart           
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+------+------------------+---------+----------+-------------------------------
 relation      |    16389 |     2663 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 45/21              |  430 | RowExclusiveLock | t       | t        | 
 relation      |    16389 |     3455 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |     1259 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |    12073 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 relation      |    16389 |     2662 |      |       |            |               |         |       |          | 45/21              |  430 | AccessShareLock  | t       | t        | 
 transactionid |          |          |      |       |            |           770 |         |       |          | 45/21              |  430 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 45/21      |               |         |       |          | 45/21              |  430 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 38/8               | 5194 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           771 |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | f        | 
 transactionid |          |          |      |       |            |           770 |         |       |          | 38/8               | 5194 | ShareLock        | f       | f        | 2026-12-12 17:31:22.899808+00
 tuple         |    16389 |    16390 |    0 |     1 |            |               |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 38/8       |               |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 30/12              | 8293 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           772 |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | f        | 
 tuple         |    16389 |    16390 |    0 |     1 |            |               |         |       |          | 30/12              | 8293 | ExclusiveLock    | f       | f        | 2026-12-12 17:51:28.854063+00
 virtualxid    |          |          |      |       | 30/12      |               |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | t        | 
(17 rows)
```

Третья транзакция:
1. захватила блокировку `relation` на изменяемую таблицу;
2. не смогла захватить блокировку `tuple` на изменяемую стоку, так как здесь используется эксклюзивный режим.

Выполним коммит в первой транзакции:
```
locks_test=* (1) # commit;
COMMIT
```

Проверим блокировки:
```
  locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid  |       mode       | granted | fastpath |           waitstart           
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+------+------------------+---------+----------+-------------------------------
 relation      |    16389 |    12073 |      |       |            |               |         |       |          | 45/22              |  430 | AccessShareLock  | t       | t        | 
 virtualxid    |          |          |      |       | 45/22      |               |         |       |          | 45/22              |  430 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 38/8               | 5194 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           771 |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 38/8       |               |         |       |          | 38/8               | 5194 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 30/12              | 8293 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           771 |         |       |          | 30/12              | 8293 | ShareLock        | f       | f        | 2026-12-12 17:58:08.033008+00
 transactionid |          |          |      |       |            |           772 |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | f        | 
 tuple         |    16389 |    16390 |    0 |     5 |            |               |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 30/12      |               |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | t        | 
(10 rows)
```

1. Транзакция из второй сессии больше не блокируется на транзакцию из первой, ведь она закрыта.
2. Транзакция из третьей сессии ожидает разделяемую блокировку на номер транзакции второй сессии.

Завершим вторую транзакцию:
```
locks_test=* (2) # commit;
COMMIT
```

Третья транзакция больше не ожидает никаких блокировок:
```
   locktype    | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid  |       mode       | granted | fastpath | waitstart 
---------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+------+------------------+---------+----------+-----------
 relation      |    16389 |    12073 |      |       |            |               |         |       |          | 45/23              |  430 | AccessShareLock  | t       | t        | 
 virtualxid    |          |          |      |       | 45/23      |               |         |       |          | 45/23              |  430 | ExclusiveLock    | t       | t        | 
 relation      |    16389 |    16390 |      |       |            |               |         |       |          | 30/12              | 8293 | RowExclusiveLock | t       | t        | 
 transactionid |          |          |      |       |            |           772 |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | f        | 
 virtualxid    |          |          |      |       | 30/12      |               |         |       |          | 30/12              | 8293 | ExclusiveLock    | t       | t        | 
(5 rows)
```

После завершения третьей транзакции в представлении остаются только блокировки, имеющие отношение к запросу из него:
```
  locktype  | database | relation | page | tuple | virtualxid | transactionid | classid | objid | objsubid | virtualtransaction | pid |      mode       | granted | fastpath | waitstart 
------------+----------+----------+------+-------+------------+---------------+---------+-------+----------+--------------------+-----+-----------------+---------+----------+-----------
 relation   |    16389 |    12073 |      |       |            |               |         |       |          | 45/24              | 430 | AccessShareLock | t       | t        | 
 virtualxid |          |          |      |       | 45/24      |               |         |       |          | 45/24              | 430 | ExclusiveLock   | t       | t        | 
(2 rows)
```

## Взаимоблокировка трех транзакций

Сценарий воспроизведения:
1. первая транзакция меняет первую запись;
2. вторая транзакция меняет вторую запись, затем меняет первую и блокируется;
3. третья транзакция меняет третью запись, затем меняет вторую и блокируется;
4. первая транзакция меняет третью запись, что приводит к дедлоку.

Сессия 1:
```
locks_test= (1) # begin;
BEGIN
locks_test=* (1) # select txid_current(), pg_backend_pid();
 txid_current | pg_backend_pid 
--------------+----------------
          771 |            250
(1 row)

locks_test=* (1) # update products set amount = 100 where id = 1;
UPDATE 1
```

Сессия 2:
```
locks_test= (2) # begin;
BEGIN
locks_test=* (2) # select txid_current(), pg_backend_pid();
 txid_current | pg_backend_pid 
--------------+----------------
          772 |            724
(1 row)

locks_test=* (2) # update products set amount = 200 where id = 2;
UPDATE 1
locks_test=* (2) # update products set amount = 101 where id = 1;
```

Сессия 3:
```
locks_test= (3) # begin;
BEGIN
locks_test=* (3) # select txid_current(), pg_backend_pid();
 txid_current | pg_backend_pid 
--------------+----------------
          773 |            809
(1 row)

locks_test=* (3) # update products set amount = 300 where id = 3;
UPDATE 1
locks_test=* (3) # update products set amount = 202 where id = 2;
```

Сессия 1:
```
locks_test=* (1) # update products set amount = 301 where id = 3;
ERROR:  deadlock detected
DETAIL:  Process 250 waits for ShareLock on transaction 773; blocked by process 809.
Process 809 waits for ShareLock on transaction 772; blocked by process 724.
Process 724 waits for ShareLock on transaction 771; blocked by process 250.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,3) in relation "products"
locks_test=! (1) # 
```

Содержимое лога:
```
2026-12-13 08:29:00.530 UTC [250] LOG:  process 250 detected deadlock while waiting for ShareLock on transaction 773 after 200.214 ms
2026-12-13 08:29:00.530 UTC [250] DETAIL:  Process holding the lock: 809. Wait queue: .
2026-12-13 08:29:00.530 UTC [250] CONTEXT:  while updating tuple (0,3) in relation "products"
2026-12-13 08:29:00.530 UTC [250] STATEMENT:  update products set amount = 301 where id = 3;
2026-12-13 08:29:00.530 UTC [250] ERROR:  deadlock detected
2026-12-13 08:29:00.530 UTC [250] DETAIL:  Process 250 waits for ShareLock on transaction 773; blocked by process 809.
        Process 809 waits for ShareLock on transaction 772; blocked by process 724.
        Process 724 waits for ShareLock on transaction 771; blocked by process 250.
        Process 250: update products set amount = 301 where id = 3;
        Process 809: update products set amount = 202 where id = 2;
        Process 724: update products set amount = 101 where id = 1;
2026-12-13 08:29:00.530 UTC [250] HINT:  See server log for query details.
2026-12-13 08:29:00.530 UTC [250] CONTEXT:  while updating tuple (0,3) in relation "products"
2026-12-13 08:29:00.530 UTC [250] STATEMENT:  update products set amount = 301 where id = 3;
2026-12-13 08:29:00.531 UTC [724] LOG:  process 724 acquired ShareLock on transaction 771 after 62950.536 ms
2026-12-13 08:29:00.531 UTC [724] CONTEXT:  while updating tuple (0,1) in relation "products"
2026-12-13 08:29:00.531 UTC [724] STATEMENT:  update products set amount = 101 where id = 1;
```

В логе указано, что дедлок возник в процессе 250, это процесс первой сессии. Процесс ждал лок на транзакцию 773 и был заблокирован процессом 809, то есть первая сессия ждала третью. В тоже время процесс 809 ждал лок на транзакцию 772 и был заблокирован процессом 724, то есть третья сессия ждала вторую. А процесс 724 ждал лок на транзакцию 771 и был заблокирован процессом 250 -- вторая сессия ждала первую. Получается, что по логу можно восстановить картину произошедшего.

## Блокировка на UPDATE

Две транзакции, выполняющие обновление одной и той же таблицы целиком, могут заблокировать друг друга, если они обходят строки таблицы в разных направлениях. Например, первая транзакция обновляет строку 1, блокируя ее, и идет дальше к строке 1000. Вторая транзакция начинает обновление со строки 1000, блокирует ее и идет к строке 1, обнаруживает, что она уже заблокирована и начинает ожидание первой транзакции. Первая транзакция доходит до строки 1000, обнаруживает блокировку и начинает ожидание второй транзакции. Возникает дедлок.
