## Подготовка схемы и данных

В отдельной пустой базе создадим таблицу для хранения товаров и заполним ее данными:
```
sales=# create table goods
(
    goods_id    integer primary key,
    good_name   varchar(63) not null,
    good_price  numeric(12, 2) not null check (good_price > 0.0)
);
CREATE TABLE
sales=# insert into goods (goods_id, good_name, good_price)
values
    (1, 'Спички хозяйственные', 0.50),
    (2, 'Автомобиль Ferrari FXX K', 185000000.01);
INSERT 0 2
```

Подготовим таблицу с продажами:
```
sales=# create table sales
(
    sales_id    integer generated always as identity primary key,
    good_id     integer references goods (goods_id),
    sales_time  timestamp with time zone default now(),
    sales_qty   integer check (sales_qty > 0)
);
CREATE TABLE
sales=# insert into sales (good_id, sales_qty)
values
    (1, 10),
    (1, 1),
    (1, 120),
    (2, 1);
INSERT 0 4
```

Проверим запрос формирования отчета:
```
sales=# select  
    g.good_name,
    sum(g.good_price * s.sales_qty)
from
    goods g
    inner join sales s on g.goods_id = s.good_id
group by
    g.good_name;
        good_name         |     sum      
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозяйственные     |        65.50
(2 rows)
```

Создадим таблицу для хранения отчета:
```
sales=# create table good_sum_mart
(
    good_name   varchar(63) not null,
    sum_sale    numeric(16, 2)not null
);
CREATE TABLE
```

Выполним первоначальное заполнение отчета данными и проверим его:
```
sales=# insert into good_sum_mart(
    good_name,
    sum_sale
)
select
    g.good_name,
    sum(g.good_price * s.sales_qty)
from
    goods g
    inner join sales s on g.goods_id = s.good_id
group by
    g.good_name;
INSERT 0 2
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Автомобиль Ferrari FXX K | 185000000.01
 Спички хозяйственные     |        65.50
(2 rows)
```

## Обработка новых продаж

Для обновления отчета при добавлении новых продаж создадим триггер, который будет выполняться на каждый insert,
так как за один раз могут добавляться несколько записей о продаже одного и того же товара, нет смысла вычислять
для отчета промежуточные значения.
Учтем, что новая продажа может относиться как к уже проданному, там и впервые продаваемому товару:
```sql
create or replace function sales_insert()
returns trigger as $$
begin
	merge into good_sum_mart as dst
	using (
		select
			g.good_name,
			sum(g.good_price * s.sales_qty) sum_sale
		from
			goods g
			inner join inserted_rows s on g.goods_id = s.good_id
		group by
			g.good_name
	) as src
	on src.good_name = dst.good_name
	when matched then
		update set sum_sale = dst.sum_sale + src.sum_sale
	when not matched then
		insert (good_name, sum_sale) values (src.good_name, src.sum_sale);
	return null;
end;
$$ language plpgsql;

create or replace trigger trg_insert_sales
after insert on sales
referencing new table as inserted_rows
for each statement
execute function sales_insert();
```

Зарегистрируем продажу уже проданного товара и проверим отчет, сумма продаж по товару увеличилась:
```
sales=# insert into sales (good_id, sales_qty)
values (2, 1);
INSERT 0 1
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Спички хозяйственные     |        65.50
 Автомобиль Ferrari FXX K | 370000000.02
(2 rows)
```

Создадим новый товар и зарегистрируем его продажу, новый товар появился в отчете:
```
sales=# insert into goods (goods_id, good_name, good_price)
values (3, 'Яблоки', 2);
INSERT 0 1
sales=# insert into sales (good_id, sales_qty)
values (3, 10);
INSERT 0 1
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Спички хозяйственные     |        65.50
 Автомобиль Ferrari FXX K | 370000000.02
 Яблоки                   |        20.00
```

## Изменение существующих продаж

Для обновления отчета при редактировании существующих продаж создадим триггер, который будет выполняться на
каждый update. Будем исходить из предположения, что при обновлении продажи запись, относящаяся к соответствующему
товару, уже присутствует в таблице отчета.

```sql
create or replace function sales_update()
returns trigger as $$
begin
	merge into good_sum_mart as dst
	using (
		select
			o.good_id,
			sum((n.sales_qty - o.sales_qty) * g.good_price) as delta
		from
			old_rows o
			join new_rows n on o.good_id = n.good_id
		group by
			o.good_id
	) src
	on src.good_name = dst.good_name
	when matched then
		update set sum_sale = dst.sum_sale + delta;
	return null;
end;
$$ language plpgsql;

create or replace trigger trg_update_sales
after update on sales
referencing old table as old_rows new table as new_rows
for each statement
execute function sales_update();
```

Изменим продажа товара, отчет изменился корректно:
```
sales=# update sales set sales_qty = 5 where good_id = 3;
UPDATE 1
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Спички хозяйственные     |        65.50
 Автомобиль Ferrari FXX K | 370000000.02
 Яблоки                   |        10.00
(3 rows)
```

## Удаление продаж

Для обновления отчета при удалении продаж создадим триггер, который будет выполняться на каждый delete.
Необходимо учитывать, что может быть удалена как часть продаж какого-то товара, так и все продажи.

```sql
create or replace function sales_delete()
returns trigger as $$
begin
	merge into good_sum_mart as dst
	using (
		select
			g.good_name,
			sum(dr.sales_qty * g.good_price) as delta
		from
			deleted_rows dr
			join goods g on dr.good_id = g.goods_id
		group by
			g.goods_id,
			g.good_name
	) src
	on src.good_name = dst.good_name
	when matched and dst.sum_sale - delta > 0 then
		update set sum_sale = dst.sum_sale - delta
	when matched and dst.sum_sale - delta <= 0 then
		delete;
	return null;
end;
$$ language plpgsql;

create or replace trigger trg_delete_sales
after delete on sales
referencing old table as deleted_rows
for each statement
execute function sales_delete();
```

Удалим одну из продаж товара, значение в отчете уменьшилось:
```
sales=# select * from sales;
 sales_id | good_id |          sales_time           | sales_qty 
----------+---------+-------------------------------+-----------
       13 |       1 | 2026-12-26 11:20:11.9355+00   |        10
       14 |       1 | 2026-12-26 11:20:11.9355+00   |         1
       15 |       1 | 2026-12-26 11:20:11.9355+00   |       120
       16 |       2 | 2026-12-26 11:20:11.9355+00   |         1
       17 |       2 | 2026-12-26 11:22:08.106306+00 |         1
       18 |       3 | 2026-12-26 11:22:33.53714+00  |         5
(6 rows)

sales=# delete from sales where sales_id = 17;
DELETE 1
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Спички хозяйственные     |        65.50
 Яблоки                   |        10.00
 Автомобиль Ferrari FXX K | 185000000.01
(3 rows)
```

Удалим все продажи товара, запись о товаре удалена из отчета:
```
sales=# delete from sales where good_id = 3;
DELETE 1
sales=# select * from good_sum_mart;
        good_name         |   sum_sale   
--------------------------+--------------
 Спички хозяйственные     |        65.50
 Автомобиль Ferrari FXX K | 185000000.01
(2 rows)
```