```python
df = pandas.read_table(
        data_file_path + data_file_name,
        sep=',',
        dtype={
                'SK_ID_CURR':'object',
                'TARGET':'int64',
                'NAME_CONTRACT_TYPE':'object',
                'CODE_GENDER':'object',
                'FLAG_OWN_CAR':'object',
                'FLAG_OWN_REALTY':'object',
                'CNT_CHILDREN':'float64',
                'AMT_INCOME_TOTAL':'float64',
                'AMT_CREDIT':'float64',
                'AMT_ANNUITY':'float64',
                'AMT_GOODS_PRICE':'float64',
                'NAME_TYPE_SUITE':'object',
                'NAME_INCOME_TYPE':'object',
                'NAME_EDUCATION_TYPE':'object',
                'NAME_FAMILY_STATUS':'object',
                'NAME_HOUSING_TYPE':'object',
                'REGION_POPULATION_RELATIVE':'float64',
                'DAYS_BIRTH':'float64',
                'DAYS_EMPLOYED':'float64',
                'DAYS_REGISTRATION':'float64',
                'DAYS_ID_PUBLISH':'float64',
                'OWN_CAR_AGE':'float64',
                'FLAG_MOBIL':'object',
                'FLAG_EMP_PHONE':'object',
                'FLAG_WORK_PHONE':'object',
                'FLAG_CONT_MOBILE':'object',
                'FLAG_PHONE':'object',
                'FLAG_EMAIL':'object',
                'OCCUPATION_TYPE':'object',
                'CNT_FAM_MEMBERS':'float64',
                'REGION_RATING_CLIENT':'object',
                'REGION_RATING_CLIENT_W_CITY':'object',
                'WEEKDAY_APPR_PROCESS_START':'object',
                'HOUR_APPR_PROCESS_START':'float64',
                'REG_REGION_NOT_LIVE_REGION':'object',
                'REG_REGION_NOT_WORK_REGION':'object',
                'LIVE_REGION_NOT_WORK_REGION':'object',
                'REG_CITY_NOT_LIVE_CITY':'object',
                'REG_CITY_NOT_WORK_CITY':'object',
                'LIVE_CITY_NOT_WORK_CITY':'object',
                'ORGANIZATION_TYPE':'object',
                'EXT_SOURCE_1':'float64',
                'EXT_SOURCE_2':'float64',
                'EXT_SOURCE_3':'float64',
                'APARTMENTS_AVG':'float64',
                'BASEMENTAREA_AVG':'float64',
                'YEARS_BEGINEXPLUATATION_AVG':'float64',
                'YEARS_BUILD_AVG':'float64',
                'COMMONAREA_AVG':'float64',
                'ELEVATORS_AVG':'float64',
                'ENTRANCES_AVG':'float64',
                'FLOORSMAX_AVG':'float64',
                'FLOORSMIN_AVG':'float64',
                'LANDAREA_AVG':'float64',
                'LIVINGAPARTMENTS_AVG':'float64',
                'LIVINGAREA_AVG':'float64',
                'NONLIVINGAPARTMENTS_AVG':'float64',
                'NONLIVINGAREA_AVG':'float64',
                'APARTMENTS_MODE':'float64',
                'BASEMENTAREA_MODE':'float64',
                'YEARS_BEGINEXPLUATATION_MODE':'float64',
                'YEARS_BUILD_MODE':'float64',
                'COMMONAREA_MODE':'float64',
                'ELEVATORS_MODE':'float64',
                'ENTRANCES_MODE':'float64',
                'FLOORSMAX_MODE':'float64',
                'FLOORSMIN_MODE':'float64',
                'LANDAREA_MODE':'float64',
                'LIVINGAPARTMENTS_MODE':'float64',
                'LIVINGAREA_MODE':'float64',
                'NONLIVINGAPARTMENTS_MODE':'float64',
                'NONLIVINGAREA_MODE':'float64',
                'APARTMENTS_MEDI':'float64',
                'BASEMENTAREA_MEDI':'float64',
                'YEARS_BEGINEXPLUATATION_MEDI':'float64',
                'YEARS_BUILD_MEDI':'float64',
                'COMMONAREA_MEDI':'float64',
                'ELEVATORS_MEDI':'float64',
                'ENTRANCES_MEDI':'float64',
                'FLOORSMAX_MEDI':'float64',
                'FLOORSMIN_MEDI':'float64',
                'LANDAREA_MEDI':'float64',
                'LIVINGAPARTMENTS_MEDI':'float64',
                'LIVINGAREA_MEDI':'float64',
                'NONLIVINGAPARTMENTS_MEDI':'float64',
                'NONLIVINGAREA_MEDI':'float64',
                'FONDKAPREMONT_MODE':'object',
                'HOUSETYPE_MODE':'object',
                'TOTALAREA_MODE':'float64',
                'WALLSMATERIAL_MODE':'object',
                'EMERGENCYSTATE_MODE':'object',
                'OBS_30_CNT_SOCIAL_CIRCLE':'float64',
                'DEF_30_CNT_SOCIAL_CIRCLE':'float64',
                'OBS_60_CNT_SOCIAL_CIRCLE':'float64',
                'DEF_60_CNT_SOCIAL_CIRCLE':'float64',
                'DAYS_LAST_PHONE_CHANGE':'float64',
                'FLAG_DOCUMENT_2':'object',
                'FLAG_DOCUMENT_3':'object',
                'FLAG_DOCUMENT_4':'object',
                'FLAG_DOCUMENT_5':'object',
                'FLAG_DOCUMENT_6':'object',
                'FLAG_DOCUMENT_7':'object',
                'FLAG_DOCUMENT_8':'object',
                'FLAG_DOCUMENT_9':'object',
                'FLAG_DOCUMENT_10':'object',
                'FLAG_DOCUMENT_11':'object',
                'FLAG_DOCUMENT_12':'object',
                'FLAG_DOCUMENT_13':'object',
                'FLAG_DOCUMENT_14':'object',
                'FLAG_DOCUMENT_15':'object',
                'FLAG_DOCUMENT_16':'object',
                'FLAG_DOCUMENT_17':'object',
                'FLAG_DOCUMENT_18':'object',
                'FLAG_DOCUMENT_19':'object',
                'FLAG_DOCUMENT_20':'object',
                'FLAG_DOCUMENT_21':'object',
                'AMT_REQ_CREDIT_BUREAU_HOUR':'float64',
                'AMT_REQ_CREDIT_BUREAU_DAY':'float64',
                'AMT_REQ_CREDIT_BUREAU_WEEK':'float64',
                'AMT_REQ_CREDIT_BUREAU_MON':'float64',
                'AMT_REQ_CREDIT_BUREAU_QRT':'float64',
                'AMT_REQ_CREDIT_BUREAU_YEAR':'float64'
                }
        )
```


```python
df['CODE_GENDER'] = df['CODE_GENDER'].astype('category')  
df['EMERGENCYSTATE_MODE'] = df['EMERGENCYSTATE_MODE'].astype('category')  
df['FLAG_CONT_MOBILE'] = df['FLAG_CONT_MOBILE'].astype('category')  
df['FLAG_DOCUMENT_10'] = df['FLAG_DOCUMENT_10'].astype('category')  
df['FLAG_DOCUMENT_11'] = df['FLAG_DOCUMENT_11'].astype('category')  
df['FLAG_DOCUMENT_12'] = df['FLAG_DOCUMENT_12'].astype('category')  
df['FLAG_DOCUMENT_13'] = df['FLAG_DOCUMENT_13'].astype('category')  
df['FLAG_DOCUMENT_14'] = df['FLAG_DOCUMENT_14'].astype('category')  
df['FLAG_DOCUMENT_15'] = df['FLAG_DOCUMENT_15'].astype('category')  
df['FLAG_DOCUMENT_16'] = df['FLAG_DOCUMENT_16'].astype('category')  
df['FLAG_DOCUMENT_17'] = df['FLAG_DOCUMENT_17'].astype('category')  
df['FLAG_DOCUMENT_18'] = df['FLAG_DOCUMENT_18'].astype('category')  
df['FLAG_DOCUMENT_19'] = df['FLAG_DOCUMENT_19'].astype('category')  
df['FLAG_DOCUMENT_2'] = df['FLAG_DOCUMENT_2'].astype('category')  
df['FLAG_DOCUMENT_20'] = df['FLAG_DOCUMENT_20'].astype('category')  
df['FLAG_DOCUMENT_21'] = df['FLAG_DOCUMENT_21'].astype('category')  
df['FLAG_DOCUMENT_3'] = df['FLAG_DOCUMENT_3'].astype('category')  
df['FLAG_DOCUMENT_4'] = df['FLAG_DOCUMENT_4'].astype('category')  
df['FLAG_DOCUMENT_5'] = df['FLAG_DOCUMENT_5'].astype('category')  
df['FLAG_DOCUMENT_6'] = df['FLAG_DOCUMENT_6'].astype('category')  
df['FLAG_DOCUMENT_7'] = df['FLAG_DOCUMENT_7'].astype('category')  
df['FLAG_DOCUMENT_8'] = df['FLAG_DOCUMENT_8'].astype('category')  
df['FLAG_DOCUMENT_9'] = df['FLAG_DOCUMENT_9'].astype('category')  
df['FLAG_EMAIL'] = df['FLAG_EMAIL'].astype('category')  
df['FLAG_EMP_PHONE'] = df['FLAG_EMP_PHONE'].astype('category')  
df['FLAG_MOBIL'] = df['FLAG_MOBIL'].astype('category')  
df['FLAG_OWN_CAR'] = df['FLAG_OWN_CAR'].astype('category')  
df['FLAG_OWN_REALTY'] = df['FLAG_OWN_REALTY'].astype('category')  
df['FLAG_PHONE'] = df['FLAG_PHONE'].astype('category')  
df['FLAG_WORK_PHONE'] = df['FLAG_WORK_PHONE'].astype('category')  
df['FONDKAPREMONT_MODE'] = df['FONDKAPREMONT_MODE'].astype('category')  
df['HOUSETYPE_MODE'] = df['HOUSETYPE_MODE'].astype('category')  
df['LIVE_CITY_NOT_WORK_CITY'] = df['LIVE_CITY_NOT_WORK_CITY'].astype('category')  
df['LIVE_REGION_NOT_WORK_REGION'] = df['LIVE_REGION_NOT_WORK_REGION'].astype('category')  
df['NAME_CONTRACT_TYPE'] = df['NAME_CONTRACT_TYPE'].astype('category')  
df['NAME_FAMILY_STATUS'] = df['NAME_FAMILY_STATUS'].astype('category')  
df['NAME_HOUSING_TYPE'] = df['NAME_HOUSING_TYPE'].astype('category')  
df['NAME_INCOME_TYPE'] = df['NAME_INCOME_TYPE'].astype('category')  
df['NAME_TYPE_SUITE'] = df['NAME_TYPE_SUITE'].astype('category')  
df['OCCUPATION_TYPE'] = df['OCCUPATION_TYPE'].astype('category')  
df['ORGANIZATION_TYPE'] = df['ORGANIZATION_TYPE'].astype('category')  
df['REG_CITY_NOT_LIVE_CITY'] = df['REG_CITY_NOT_LIVE_CITY'].astype('category')  
df['REG_CITY_NOT_WORK_CITY'] = df['REG_CITY_NOT_WORK_CITY'].astype('category')  
df['REG_REGION_NOT_LIVE_REGION'] = df['REG_REGION_NOT_LIVE_REGION'].astype('category')  
df['REG_REGION_NOT_WORK_REGION'] = df['REG_REGION_NOT_WORK_REGION'].astype('category')  
df['SK_ID_CURR'] = df['SK_ID_CURR'].astype('category')  
df['TARGET'] = df['TARGET'].astype('category')  
df['WALLSMATERIAL_MODE'] = df['WALLSMATERIAL_MODE'].astype('category')  
df['WEEKDAY_APPR_PROCESS_START'] = df['WEEKDAY_APPR_PROCESS_START'].astype('category')  

df['NAME_EDUCATION_TYPE'] = df['NAME_EDUCATION_TYPE'].astype(
        'category',
        ordered=True,
        categories=[
                'Academic degree',
                'Higher education',
                'Incomplete higher',
                'Secondary / secondary special',
                'Lower secondary'
                ]
        )
df['REGION_RATING_CLIENT'] = df['REGION_RATING_CLIENT'].astype(
        'category',
        ordered=True,
        categories=[
                3,
                2,
                1
                ]
        )
df['REGION_RATING_CLIENT_W_CITY'] = df['REGION_RATING_CLIENT_W_CITY'].astype(
        'category',
        ordered=True,
        categories=[
                3,
                2,
                1
                ]
        )
```