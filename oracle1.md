# Заполнение таблицы полным набором тестовых данных на основе Constraints.

Иногда необходимо проверить логику работы приложения на известном наборе данных, но сами реальные данные отсутствуют. В таком случае можно заполнить таблицы тестовыми значениями.
Часто подобные задачи решаются генерацией тестовых значений с помощью DBMS_RANDOM. В этой статье основной упор делается на заполнении таблицы набором всех возможных значений на основе заданных для каждого столбца ограничений (constraints).


### Обоснование введения в таблицу перечислений

Перечисления (enumerations), это набор текстовых строк, которые задают возможный набор значений для столбца. Других значений принимать такое поле не может.

С помощью перечисления задаются ограничения на значения столбцов. Если исходя из логики проектируемой системы данные не могут принимать никаких других значений кроме перечисленных, желательно не просто ввести текстовое поле, а задать перечисление, чтобы защитить данные, поскольку всегда нужно полагать, что данные вставляет некая внешняя программа.


### Способ создания в Oracle таблицы с полями ENUM.

Напрямую перечисления в Oracle, в отличие от Mysql, не существуют. Реализовать в Oracle enum можно двумя способами: 
* 	через constraint на текстовые поля varchar
* 	через subtype и константы.

С точки зрения того, что данные могут проходить через несколько информационных систем, более наглядным является первый способ.
```
create table
	some_goods(
		stock_date date not null,
		param_size varchar(6),
		param_color varchar(5),
		param_material varchar(6),
		quantity int);
alter table some_goods add check (param_size in ('small','medium','large')) enable;
alter table some_goods add check (param_color in ('white', 'red', 'black')) enable;
alter table some_goods add check (param_material in ('wooden', 'metal')) enable;
```

&mdash; создаётся таблица для ежедневного учёта движения товаров на складе.

 

### Исходные данные для генерации значений.

Источником данных для генерации будут две системные таблицы Oracle:

```
select  from user_tab_columns where table_name='SOME_GOODS';</code></pre>
```

&mdash; хранит данные о колонках таблиц

```
select * from user_constraints where table_name='SOME_GOODS';
```

&mdash; хранит данные об ограничениях (constraints), заданных для колонок таблиц

Поле search_condition таблицы user_constraints не текстового типа VARCHAR, а LONG - текстовые функции не действуют. Напрямую преобразование типов в данном случае не работает. Для преобразования в текстовый тип поля рекомендуется использовать временную таблицу, но в этом решении применяется курсор, что даёт нужный результат.


### Некоторые моменты в реализации

#### Извлечение constraints

На первом этапе из таблицы user_constraints извлекаются данные о колонках с ограничениями на значения и преобразовываются в пары "наименование колонки" - "возможное значение" во временной таблице. Для этого динамически формируется запрос, главной частью которого является получение из строки вида ` color in('white','red','black') ` готовых пар значений для выполнения insert ` ('color','white'),('color','red'),('color','black') `

На каждой итерации цикла производятся следующие действия: 

```
-- create table some_goods_aux (pname varchar(20), pval varchar(20));
define col_constraint_esc ="color in (''red'',''blue'')";
insert into
	some_goods_aux
		(pname,pval)
	select
		substr('&col_constraint_esc',1,instr('&col_constraint_esc',' ')-1),
		regexp_substr('&col_constraint_esc','''([^'']+)''',1,level,'',1) as paramvalue
	from
		dual
	connect by
		instr('&col_constraint_esc',',',1,level-1)>0 and
		level<=10;
```

&mdash; этот код можно выполнить непосредственно в командной строке. Косметически, он отличается от того, что динамически формируется и выполняется в процедуре. 

#### Окончательный запрос

В конце программы динамически сформирован и выполняется запрос следующего вида:
```
insert into SOME_GOODS(
	STOCK_DATE,
	p_size,
	p_style,
	p_color,
	QUANTITY)
select
	to_date('2020-01-01','YYYY-MM-DD'),
	t_p_size.pval as p_size,
	t_p_style.pval as p_style,
	t_p_color.pval as p_color,
	round(DBMS_RANDOM.Value(1, 10)) as val1
from
	GOODS_AUX t_p_size,
	GOODS_AUX t_p_style,
	GOODS_AUX t_p_color
where
	t_p_size.pname='p_size' and
	t_p_style.pname='p_style' and
	t_p_color.pname='p_color';
```

###