Самый большой размер имеет таблица `tickets`, поэтому будем работать с ней:
![](tables_size.png)

В таблице нет поля с какой-либо датой, чтобы использовать секционирование по диапазону, и нет поля с небольшим количеством допустимых значений, чтобы использовать секционирование по списку. Поэтому будем выполнять секционирование по хешу, используя поле с номером бронирования.
![](table_schema.png)

Создадим новую таблицу:
```
demo=# create table bookings.tickets_part (
        ticket_no text not null,
        book_ref character(6) not null,
        passenger_id text not null,
        passenger_name text not null,
        outbound boolean not null,
        primary key (ticket_no, book_ref)
) partition by hash (book_ref);
CREATE TABLE
```

Создадим секции:
```
demo=# create table bookings.tickets_part_0 partition of bookings.tickets_part for values with (modulus 4, remainder 0);
create table bookings.tickets_part_1 partition of bookings.tickets_part for values with (modulus 4, remainder 1);
create table bookings.tickets_part_2 partition of bookings.tickets_part for values with (modulus 4, remainder 2);
create table bookings.tickets_part_3 partition of bookings.tickets_part for values with (modulus 4, remainder 3);
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
```

Заполним таблицу данными:
```
demo=# insert into bookings.tickets_part
select * from bookings.tickets;
INSERT 0 10836563
```

Создадим индекс как в старой таблице:
```
create unique index tickets_part_book_ref_passenger_id_outbound_key
	on bookings.tickets_part (book_ref, passenger_id, outbound);
```

Проверим, что все данные на месте:
```
demo=# select count(*) from tickets;
  count   
----------
 10836563
(1 row)

demo=# select count(*) from tickets_part;
  count   
----------
 10836563
(1 row)
```

План запроса поиска бронирования по номеру для старой таблицы:
```
explain analyze
select * from tickets
where book_ref = '1M8VM0';

----------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using tickets_book_ref_passenger_id_outbound_key on tickets  (cost=0.56..68.84 rows=16 width=52) (actual time=2.002..2.009 rows=2.00 loops=1)
   Index Cond: (book_ref = '1M8VM0'::bpchar)
   Index Searches: 1
   Buffers: shared hit=1 read=4
 Planning:
   Buffers: shared hit=7
 Planning Time: 0.273 ms
 Execution Time: 2.063 ms
(8 rows)
```

План такого же запроса для новой таблицы:
```

explain analyze
select * from tickets_part
where book_ref = '1M8VM0';

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Index Scan using tickets_part_1_book_ref_passenger_id_outbound_idx on tickets_part_1 tickets_part  (cost=0.43..16.48 rows=3 width=52) (actual time=0.295..0.299 rows=2.00 loops=1)
   Index Cond: (book_ref = '1M8VM0'::bpchar)
   Index Searches: 1
   Buffers: shared hit=1 read=3
 Planning:
   Buffers: shared hit=11
 Planning Time: 0.533 ms
 Execution Time: 0.342 ms
(8 rows)
```

Запрос ускорился в 6 раз.
