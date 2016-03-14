# Typical Queries

As suggested by some visitors, this wiki is intended as collection of typical queries against the USDA Nutrient Database. All queries assume that the USDA Nutrient Database is the used database. You can achieve that with a preceding `use usdanlsr28;` in your SQL query editor.


1. Query for a specific food (in this case _Marshmallow_), including nutrient data and food group information.
```
select * 
from FOOD_DES
join NUT_DATA using (NDB_No)
join NUTR_DEF using (Nutr_No)
join FD_GROUP using (FdGrp_Cd)
where Long_Desc like "%Marshmallow%";
```

2. Query for the whole data set in one wide table.
```
SELECT *
FROM FOOD_DES
LEFT JOIN NUT_DATA USING(NDB_No)
LEFT JOIN WEIGHT USING(NDB_No)
LEFT JOIN LANGUAL USING(NDB_No)
LEFT JOIN FD_GROUP USING(FdGrp_Cd)
LEFT JOIN NUTR_DEF USING(Nutr_No)
LEFT JOIN LANGDESC USING(Factor_Code)
LEFT JOIN DERIV_CD USING(Deriv_Cd)
LEFT JOIN DATSRCLN USING(NDB_No)
LEFT JOIN DATA_SRC USING(DataSrc_ID)
LEFT JOIN SRC_CD USING(Src_Cd)
LEFT JOIN FOOTNOTE ON(FOOTNOTE.NDB_No = FOOD_DES.NDB_No
    AND NUTR_DEF.Nutr_No = FOOTNOTE.Nutr_No)
```