Используем учебную базу данных "Авиаперевозки" с сайта компании PostgresPro. База имеет следующую схему:
![](schema.png)

## Обычный индекс

Построим индекс для запроса поиска посадочных талонов по дате посадки. Запрос:
```sql
select *
from boarding_passes bp
where bp.boarding_time > '2026-01-01' and bp.boarding_time < '2026-01-07'
```

Изучим план запроса с помощью команды `explain analyze`:
```
 Gather  (cost=1000.00..213265.00 rows=258449 width=33) (actual time=255.009..556.261 rows=251922.00 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   Buffers: shared hit=4979 read=101525
   ->  Parallel Seq Scan on boarding_passes bp  (cost=0.00..186420.10 rows=107687 width=33) (actual time=249.972..532.186 rows=83974.00 loops=3)
         Filter: ((boarding_time > '2026-01-01 00:00:00+00'::timestamp with time zone) AND (boarding_time < '2026-01-07 00:00:00+00'::timestamp with time zone))
         Rows Removed by Filter: 4177829
         Buffers: shared hit=4979 read=101525
 Planning:
   Buffers: shared hit=43
 Planning Time: 0.658 ms
 Execution Time: 562.462 ms
(12 rows)
```

Запрос выполняет последовательное сканирование таблицы (узел `Parallel Seq Scan`). Создадим индекс по полю `boarding_time`:
```
demo=# create index boarding_passes_boarding_time_idx on boarding_passes(boarding_time);
CREATE INDEX
```

Новый план использует индекс, время выполнение запроса сократилось более чем в 2 раза:
```
 Index Scan using boarding_passes_boarding_time_idx on boarding_passes bp  (cost=0.43..9956.20 rows=248712 width=33) (actual time=0.147..194.698 rows=251922.00 loops=1)
   Index Cond: ((boarding_time > '2026-01-01 00:00:00+00'::timestamp with time zone) AND (boarding_time < '2026-01-07 00:00:00+00'::timestamp with time zone))
   Index Searches: 1
   Buffers: shared hit=245961 read=729
 Planning:
   Buffers: shared hit=47 read=1
 Planning Time: 0.747 ms
 Execution Time: 207.507 ms
(8 rows)
```

## Индекс для полнотекстового поиска

Создадим индекс для поиска билетов по имени или фамилии пассажира. Сначала добавим в таблицу колонку с лексемами:
```
demo=# alter table tickets add column passenger_name_lexeme tsvector;
ALTER TABLE
demo=# update tickets set passenger_name_lexeme = to_tsvector(passenger_name);
UPDATE 10836563
```

Запрос для поиска по имени:
```sql
select *
from tickets t
where t.passenger_name_lexeme @@ to_tsquery('thomas')
```

Его план приводит к полному сканированию таблицы:
```
 Gather  (cost=1000.00..1461738.33 rows=62155 width=85) (actual time=230.556..7020.943 rows=57046.00 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   Buffers: shared hit=2085 read=266930
   ->  Parallel Seq Scan on tickets t  (cost=0.00..1454522.83 rows=25898 width=85) (actual time=217.314..6996.833 rows=19015.33 loops=3)
         Filter: (passenger_name_lexeme @@ to_tsquery('thomas'::text))
         Rows Removed by Filter: 3593172
         Buffers: shared hit=2085 read=266930
 Planning:
   Buffers: shared hit=51
 Planning Time: 0.782 ms
 Execution Time: 7024.689 ms
(12 rows)
```

Создадим индекс:
```
demo=# create index tickets_passenger_name_lexeme_idx on tickets using gin (passenger_name_lexeme);
CREATE INDEX
```

Новый план запроса использует индекс:
```
 Gather  (cost=1400.70..152357.96 rows=57310 width=85) (actual time=67.571..345.360 rows=57046.00 loops=1)
   Workers Planned: 2
   Workers Launched: 2
   Buffers: shared hit=58 read=32105 written=8143
   ->  Parallel Bitmap Heap Scan on tickets t  (cost=400.70..145626.96 rows=23879 width=85) (actual time=58.592..314.700 rows=19015.33 loops=3)
         Recheck Cond: (passenger_name_lexeme @@ to_tsquery('thomas'::text))
         Heap Blocks: exact=11531
         Buffers: shared hit=58 read=32105 written=8143
         Worker 0:  Heap Blocks: exact=10054
         Worker 1:  Heap Blocks: exact=10520
         ->  Bitmap Index Scan on tickets_passenger_name_lexeme_idx  (cost=0.00..386.37 rows=57310 width=0) (actual time=45.293..45.293 rows=57046.00 loops=1)
               Index Cond: (passenger_name_lexeme @@ to_tsquery('thomas'::text))
               Index Searches: 1
               Buffers: shared hit=18
 Planning:
   Buffers: shared hit=58 read=2
 Planning Time: 1.054 ms
 Execution Time: 351.233 ms
(18 rows)
```

## Индекс на часть таблицы

Индекс для поиска бронирований, стоимость которых превышает 20к единиц валюты:
```
demo=# create index bookings_total_amount_20k_idx on bookings(total_amount) where total_amount > 20000;
CREATE INDEX
```

## Индекс на несколько полей

Индекс для поиска посадочных талонов по номеру и месту:
```
demo=# create index boarding_passes_boarding_no_seat_no_idx on boarding_passes(boarding_no, seat_no);
CREATE INDEX
```
