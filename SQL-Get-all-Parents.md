SELECT * INTO Users
FROM
(
	SELECT 1 id,1 PARENTID
	UNION ALL
	SELECT 5,1
	UNION ALL
	SELECT 47894,5
	UNION ALL
	SELECT 47897,47894
)TAB

;with name_tree as 
(
   select id, parentid
   from Users
   where id = 47897 -- this is the starting point you want in your recursion
   union all
   select C.id, C.parentid
   from Users c
     join name_tree p on C.id = P.parentid  -- this is the recursion
      AND C.id<>C.parentid 
) 
select * from name_tree
