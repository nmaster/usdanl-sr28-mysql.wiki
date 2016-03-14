# Typical Queries

As suggested by some visitors, this wiki is intended as collection of typical queries against the USDA Nutrient Database. All queries assume that the USDA Nutrient Database is the used database. You can achieve that with a preceding `use usdanlsr28;` in your SQL query editor.

**Query for a specific food (in this case _Marshmallow_), including nutrient data and food group information.**
```
select * 
from FOOD_DES
left join NUT_DATA using(NDB_No)
left join NUTR_DEF using(Nutr_No)
left join FD_GROUP using(FdGrp_Cd)
where Long_Desc like "%Marshmallow%";
```
**Query for the whole data set in one wide table.**
```
select *
from FOOD_DES
left join NUT_DATA using(NDB_No)
left join WEIGHT using(NDB_No)
left join LANGUAL using(NDB_No)
left join FD_GROUP using(FdGrp_Cd)
left join NUTR_DEF using(Nutr_No)
left join LANGDESC using(Factor_Code)
left join DERIV_CD using(Deriv_Cd)
left join DATSRCLN using(NDB_No)
left join DATA_SRC using(DataSrc_ID)
left join SRC_CD using(Src_Cd)
left join FOOTNOTE on(FOOTNOTE.NDB_No = FOOD_DES.NDB_No
       and NUTR_DEF.Nutr_No = FOOTNOTE.Nutr_No)
```