```SELECT * INTO Users```
```FROM```
```(```
	```SELECT 1 id,1 PARENTID, 'parent' name```
	```UNION ALL```
````	`SELECT 1 id,1 PARENTID, 'parent' name```
	```UNION ALL```
	```SELECT 1 id,1 PARENTID, 'parent' name```
	```UNION ALL```
	```SELECT 5,1, 'eldest' name```
	```UNION ALL```
	```SELECT 47894,5, 'middle' name```
	```UNION ALL```
	```SELECT 47897,47894 , 'youngest' name```
```)TAB```


```with cte as (```
```select ROW_NUMBER() over(partition by name order by name) as row, id, parentid, name from users where id=1```
```)```
```delete from cte where row>1```