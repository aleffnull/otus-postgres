Используем учебную базу данных "Авиаперевозки" с сайта компании PostgresPro. База имеет следующую схему:
![](schema.png)

Используем прямое соединение для отображения всех номеров мест самолета "Airbus A320neo":
```sql
select
	s.fare_conditions,
	s.seat_no
from
	airplanes_data ad
	join seats s on ad.airplane_code = s.airplane_code
where
	ad.airplane_code = '32N'
order by
	1, 2;
```

Используем левостороннее соединение для поиска самолетов, не имеющих назначенных маршрутов:
```sql
select
	ad.airplane_code,
	ad.model
from
	airplanes_data ad
	left join routes r on ad.airplane_code = r.airplane_code
where
	r.airplane_code is null;
```

Используем кросс соединение для подсчета возможного количества маршрутов между всеми аэропортами:
```sql
select
	count(*)
from
	airports a1
	cross join airports a2
where
	a1.city <> a2.city;
```

Используем полное соединение таблиц, чтобы проверить, есть ли в базе самолеты, не назначенные на маршруты, или маршруты без назначенных самолетов:
```sql
select
	a.airplane_code,
	a.model,
	r.route_no
from
	airplanes a
	full join routes r on a.airplane_code = r.airplane_code
where
	a.airplane_code is null
	or r.airplane_code is null;
```

Используем несколько типов соединений, чтобы найти все аэропорты, из которых летают самолеты без мест класса "Комфорт":
```sql
select distinct
	r.departure_airport 
from
	airplanes_data ad
	left join seats s on ad.airplane_code = s.airplane_code and s.fare_conditions = 'Comfort'
	join routes r on r.airplane_code = ad.airplane_code 
where
	s.airplane_code is null;
```
