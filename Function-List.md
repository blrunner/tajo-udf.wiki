## greatest

Returns the greatest value in the list.
```
SELECT greatest(2, 5, 12, 3) FROM src;
12;
```

## last_day

Returns the last day of the month based on a date string with YYYY-MM-DD HH24:MI:SS pattern
```
SELECT last_day(current_date()) FROM src;
SELECT last_day(cast('2016-03-29 17:10:00' as date)') FROM src;
```

## nvl

If expr1 is null, then NVL returns expr2. If expr1 is not null, then NVL returns expr1.
```
SELECT nvl(dept, 'Not Applicable') FROM src;
Not Applicable' if dept is null
```

## nvl2

Returns the first of its arguments that is not null.
Like a CASE expression, NVL2 only evaluates the arguments that are needed to determine the result; that is, arguments to the right of the first non-null argument are not evaluated.
```
SELECT nvl2(null, null, date '2014-01-01');
2014-01-01
```

## replace

returns char with every occurrence of search_string replaced with replacement_string
```
select replace('tajo1234', 'jo', 'abc');
taabc1234
```

## sysdate

Returns the current date and time as a value in 'yyyy-MM-dd HH:mm:ss' format.
```
SELECT sysdate();
2016-04-01
SELECT sysdate('yyyyMMdd') FROM src LIMIT 1;
20160401