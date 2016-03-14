# Welcome to the usdanl-sr28-mysql wiki!

As suggested by some visitors, this wiki is intended as collection of typical queries against the USDA Nutrient Database.

## Query Collection

Query for a specific food (in this case _Marshmallow_), including nutrient data and food group information.
```
select * 
from FOOD_DES
join NUT_DATA using (NDB_No)
join NUTR_DEF using (Nutr_No)
join FD_GROUP using (FdGrp_Cd)
where Long_Desc like "%Marshmallow%";
```
--
