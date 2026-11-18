Создадим новую базу данных и таблицы для нагрузочного тестирования:
```
$ psql -h localhost -U postgres
Password for user postgres:
psql (18.7, server 18.6 (Debian 18.6-1.pgdg13+2))
Type "help" for help.

postgres=# create database logs_test;
CREATE DATABASE

$ pgbench -h localhost -U postgres -i logs_test
Password:
dropping old tables...
NOTICE:  table "pgbench_accounts" does not exist, skipping
NOTICE:  table "pgbench_branches" does not exist, skipping
NOTICE:  table "pgbench_history" does not exist, skipping
NOTICE:  table "pgbench_tellers" does not exist, skipping
creating tables...
generating data (client-side)...
vacuuming...
creating primary keys...
done in 0.26 s (drop tables 0.00 s, create tables 0.03 s, client-side generate 0.16 s, vacuum 0.03 s, primary keys 0.03 s).
```

Подключимся к базе:
```
postgres=# \c logs_test
psql (18.7, server 18.6 (Debian 18.6-1.pgdg13+2))
You are now connected to database "logs_test" as user "postgres".
```

Проверим и установим значение параметра `checkpoint_timeout`, который задает интервал времени между двумя контрольными точками:
```
logs_test=# show checkpoint_timeout;
 checkpoint_timeout
--------------------
 5min
(1 row)

logs_test=# alter system set checkpoint_timeout = '30s';
ALTER SYSTEM

logs_test=# select pg_reload_conf();
 pg_reload_conf
----------------
 t
(1 row)

logs_test=# show checkpoint_timeout;
 checkpoint_timeout
--------------------
 30s
(1 row)
```

Логирование контрольных точек уже включено:
```
logs_test=# show log_checkpoints;
 log_checkpoints
-----------------
 on
(1 row)
```

Сбросим накопленную статистику:
```
logs_test=# select pg_stat_reset_shared();
 pg_stat_reset_shared
----------------------

(1 row)
```

Запустим `pgbench`, в результате получим 902 tps:
```
$ pgbench -h localhost -U postgres -c 2 -P 60 -T 600 logs_test
Password:
pgbench (18.7, server 18.6 (Debian 18.6-1.pgdg13+2))
starting vacuum...end.
progress: 60.0 s, 875.0 tps, lat 2.283 ms stddev 0.921, 0 failed
progress: 120.0 s, 907.2 tps, lat 2.203 ms stddev 0.761, 0 failed
progress: 180.0 s, 906.4 tps, lat 2.205 ms stddev 0.608, 0 failed
progress: 240.0 s, 912.1 tps, lat 2.191 ms stddev 0.994, 0 failed
progress: 300.0 s, 935.9 tps, lat 2.135 ms stddev 0.377, 0 failed
progress: 360.0 s, 857.5 tps, lat 2.331 ms stddev 0.884, 0 failed
progress: 420.0 s, 907.0 tps, lat 2.203 ms stddev 0.811, 0 failed
progress: 480.0 s, 919.2 tps, lat 2.174 ms stddev 0.501, 0 failed
progress: 540.0 s, 913.8 tps, lat 2.187 ms stddev 0.468, 0 failed
progress: 600.0 s, 882.1 tps, lat 2.265 ms stddev 0.863, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 2
number of threads: 1
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 540985
number of failed transactions: 0 (0.000%)
latency average = 2.216 ms
latency stddev = 0.746 ms
initial connection time = 21.905 ms
tps = 901.664531 (without initial connection time)
```

Получим статистику по журналу предзаписи:
```
logs_test=# select * from pg_stat_wal \gx
-[ RECORD 1 ]----+------------------------------
wal_records      | 3334558
wal_fpi          | 40357
wal_bytes        | 542103049
wal_buffers_full | 316
stats_reset      | 2026-11-17 18:18:52.133262+00
```

Получим статистику по контрольным точкам:
```
logs_test=# select * from pg_stat_checkpointer \gx
-[ RECORD 1 ]-------+------------------------------
num_timed           | 39
num_requested       | 0
num_done            | 21
restartpoints_timed | 0
restartpoints_req   | 0
restartpoints_done  | 0
write_time          | 550993
sync_time           | 123
buffers_written     | 41170
slru_written        | 90
stats_reset         | 2026-11-17 18:18:52.133169+00
```

Проверим по логам, была создана 21 контрольная точка:
```sh
$ docker logs hw07-logs-postgres-1 2>&1 | grep "2026-11-17 18" | grep "checkpoint complete" | wc -l
      21
```

Все контрольные точки созданы по времени:
```sh
$ docker logs hw07-logs-postgres-1 2>&1 | grep "2026-11-17 18" | grep "checkpoint starting"
2026-11-17 18:22:25.127 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:22:55.912 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:23:25.922 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:23:55.889 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:24:25.857 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:24:55.906 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:25:25.055 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:25:55.097 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:26:25.953 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:26:55.977 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:27:25.893 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:27:55.921 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:28:25.974 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:28:55.887 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:29:25.915 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:29:55.924 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:30:25.953 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:30:55.954 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:31:25.955 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:31:55.970 UTC [72] LOG:  checkpoint starting: time
2026-11-17 18:32:25.961 UTC [72] LOG:  checkpoint starting: time
```

По статистике видим, что за время работы нагрузки было записано 542103049 байт (517 Мб) журналов предзаписи и выполнена 21 контрольная точка, что дает 24,6 Мб журнала предзаписи на одну контрольную точку. В статистике видим, что число запрошенных контрольных точек (`num_requested`) равно нулю, то есть контрольные точки создавались по расписанию. Значит, `pgbench` создавала не достаточную нагрузку для создания контрольных точек из-за размера журнала предзаписи.

Теперь проверим быстродействие при асинхронному режиме коммита. По умолчанию включен синхронный режим, запустим нагрузку, получим 990 tps:
```sh
$ pgbench -h localhost -U postgres -c 20 -j 2 -P 10 -T 60 logs_test
Password:
pgbench (18.7, server 18.6 (Debian 18.6-1.pgdg13+2))
starting vacuum...end.
progress: 10.0 s, 990.9 tps, lat 19.905 ms stddev 17.860, 0 failed
progress: 20.0 s, 982.2 tps, lat 20.353 ms stddev 18.454, 0 failed
progress: 30.0 s, 881.7 tps, lat 22.681 ms stddev 21.801, 0 failed
progress: 40.0 s, 1024.5 tps, lat 19.514 ms stddev 18.065, 0 failed
progress: 50.0 s, 1025.5 tps, lat 19.467 ms stddev 17.767, 0 failed
progress: 60.0 s, 1021.4 tps, lat 19.618 ms stddev 18.479, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 20
number of threads: 2
maximum number of tries: 1
duration: 60 s
number of transactions actually processed: 59284
number of failed transactions: 0 (0.000%)
latency average = 20.203 ms
latency stddev = 18.749 ms
initial connection time = 122.757 ms
tps = 989.554643 (without initial connection time)
```

Включим асинхронный режим:
```
logs_test=# ALTER SYSTEM SET synchronous_commit = 'off';
ALTER SYSTEM
logs_test=# select pg_reload_conf();
 pg_reload_conf
----------------
 t
(1 row)

logs_test=# show synchronous_commit;
 synchronous_commit
--------------------
 off
(1 row)
```

Повторим запуск нагрузки, получим 1014 tps:
```
$ pgbench -h localhost -U postgres -c 20 -j 2 -P 10 -T 60 logs_test
Password:
pgbench (18.7, server 18.6 (Debian 18.6-1.pgdg13+2))
starting vacuum...end.
progress: 10.0 s, 1006.8 tps, lat 19.626 ms stddev 17.195, 0 failed
progress: 20.0 s, 993.2 tps, lat 20.129 ms stddev 17.488, 0 failed
progress: 30.0 s, 999.8 tps, lat 20.009 ms stddev 19.743, 0 failed
progress: 40.0 s, 1025.0 tps, lat 19.491 ms stddev 16.417, 0 failed
progress: 50.0 s, 1028.4 tps, lat 19.462 ms stddev 17.595, 0 failed
progress: 60.0 s, 1024.4 tps, lat 19.477 ms stddev 17.802, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 20
number of threads: 2
maximum number of tries: 1
duration: 60 s
number of transactions actually processed: 60796
number of failed transactions: 0 (0.000%)
latency average = 19.709 ms
latency stddev = 17.779 ms
initial connection time = 101.869 ms
tps = 1014.153916 (without initial connection time)
```

Клиент получает подтверждение завершения транзакции сразу, до сброса журнала предзаписи на диск, что увеличивает производительность. Маленькая абсолютная величина роста производительности обусловлена, вероятно, достаточно хорошо оптимизированной дисковой подсистемой (проверка велась на MacOS).
