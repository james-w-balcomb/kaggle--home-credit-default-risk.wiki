There is one Categorical-Dichotomous variable that has more than two unique/distinct values.  
It is 'CODE_GENDER.  


There are three Categorical-Dichotomous variables that are not coded as {0,1}.  
They are CODE_GENDER, FLAG_OWN_CAR, and FLAG_OWN_REALTY.  


There are three categorical variables where the values are all numbers.
They are HOUR_APPR_PROCESS_START, REGION_RATING_CLIENT, and REGION_RATING_CLIENT_W_CITY.

There are two cyclical variables.
They are HOUR_APPR_PROCESS_START and WEEKDAY_APPR_PROCESS_START.


Q: "XNA" means missing value?  
A: Yes, for CODE_GENDER and ORGANIZATION_TYPE  

Q: 365243 means missing value?  
A: Yes, for DAYS_EMPLOYED, but NOT for SK_ID_CURR  


Q: AMT_REQ_CREDIT_BUREAU_YEAR > AMT_REQ_CREDIT_BUREAU_QRT > AMT_REQ_CREDIT_BUREAU_MON > AMT_REQ_CREDIT_BUREAU_WEEK > AMT_REQ_CREDIT_BUREAU_DAY > AMT_REQ_CREDIT_BUREAU_HOUR?  
A: Nope. Counts are exclusive per time-frame.  

Q: FLAG_OWN_CAR vs. OWN_CAR_AGE?  
A: There are no records indicating a lack of car ownership, but having an entry for the age of a car.  
A: There are five records indicating ownership of a car, but lacking an entry for the age of said car.  
> df[(df['FLAG_OWN_CAR'] == 0) & (df['OWN_CAR_AGE'].notnull())]  
#> 0 rows  
> df[(df['FLAG_OWN_CAR'] == 1) & (df['OWN_CAR_AGE'].isnull())]  
#> 5 rows  

Q: FLAG_OWN_REALTY vs. HOUSETYPE_MODE?  
A: There are 45,433 records indicating a lack of realty ownership, but having an entry for the type of housing.  
A: There are 105,531 records indicating ownership of realty, but lacking an entry for the type of housing.  
> df[(df['FLAG_OWN_REALTY'] == 0) & (df['HOUSETYPE_MODE'].notnull())]  
#> 45433 rows  
> df[(df['FLAG_OWN_REALTY'] == 1) & (df['HOUSETYPE_MODE'].isnull())]  
#> 105531 rows  

Q: REGION_RATING_CLIENT vs. REGION_RATING_CLIENT_W_CITY?
A: ?


EXT_SOURCE_1 & EXT_SOURCE_2 & EXT_SOURCE_3
Presumable, EXT_SOURCE_1, EXT_SOURCE_2, and EXT_SOURCE_3 are the FICO scores from Equifax, Experian, and TransUnion.

EXT_SOURCE_1  
distribution looks GOOD  

EXT_SOURCE_2  
distribution looks BAD  

EXT_SOURCE_2  
distribution looks BAD  

CODE_GENDER  
There are 4 unknowns for GENDER.  
Otherwise, there are 202,448 Female (0.6584) and 105,059 (0.34165) Male.  
Can we just randomly assign 3 of the unknowns to be female and 1 to be male?  
(Is there a name for this kind of methodology?)  
application_train.loc[application_train.SK_ID_CURR == 141289, 'CODE_GENDER'] = 'F'  
application_train.loc[application_train.SK_ID_CURR == 319880, 'CODE_GENDER'] = 'F'  
application_train.loc[application_train.SK_ID_CURR == 196708, 'CODE_GENDER'] = 'F'  
application_train.loc[application_train.SK_ID_CURR == 144669, 'CODE_GENDER'] = 'M'  


NAME_CONTRACT_TYPE  
Description:  
Identification if loan is cash or revolving  
Value Counts:  
Cash loans      278,232 (0.9048)  
Revolving loans  29,279 (0.0952)  
Handling:  
Transform to NAME_CONTRACT_TYPE__Cash_loans, where 1 is "Cash loans" and 0 is "Revolving loans"  


DAYS_LAST_PHONE_CHANGE  
0.0       37672  
Hard to believe the highest count is people that changes their phone number the day of their application


OWN_CAR_AGE  
64.0    2443
Not sure how I feel about the 18th highest value being 64 years old, considering the distribution of the other counts.  


EMERGENCYSTATE_MODE  
Description:  
Normalized information about building where the client lives, What is average (_AVG suffix), modus (_MODE suffix), median (_MEDI suffix) apartment size, common area, living area, age of building, number of elevators, number of entrances, state of the building, number of floor  
Value Counts:  
No     159,428  
NaN    145,755  
Yes      2,328  
"I don't get it."  
"What don't you get, Josh?"  
It's a modus of Yes, No, and NULL?  
Q: NaN?  
A: Unknown?  


FLAG_CONT_MOBILE  
Description:  
Was mobile phone reachable (1=YES, 0=NO)  
Value Counts:  


FLAG_EMAIL  
Description:  
Did client provide email (1=YES, 0=NO)  
Value Counts:  


FLAG_EMP_PHONE  
Description:  
Did client provide work phone (1=YES, 0=NO)  
Value Counts:  


FLAG_WORK_PHONE  
Description:  
Did client provide home phone (1=YES, 0=NO)  
Value Counts:  


FLAG_PHONE  
Description:  
Did client provide home phone (1=YES, 0=NO)  
Value Counts:  


FLAG_MOBIL  
Description:  
Did client provide mobile phone (1=YES, 0=NO)  
Value Counts:  
1    307,510  
0          1  
This data point does not provide any additional information.  
PS. (1 / 307510) = 0.000003251926766609216  


NAME_EDUCATION_TYPE  
Description:  
Level of highest education the client achieved  
Value Counts:  
Secondary / secondary special  218,391  
Higher education                74,863  
Incomplete higher               10,277  
Lower secondary                  3,816  
Academic degree                    164  
This looks to be based on the [International Standard Classification of Education (ISCED)](http://uis.unesco.org/en/topic/international-standard-classification-education-isced).  
Based on the descriptions and the percenatges compared to international averages, I estimate the order of the levels in this ordinal variable to be as follows:  
Academic degree                   0.05%  
Higher education                 24.35%  
Incomplete higher                 3.34%  
Secondary / secondary special    71.02%  
Lower secondary                   1.24%  

REGION_RATING_CLIENT  
Description:  
Our rating of the region where client lives (1,2,3)  
Value Counts:  
2    226984 (0.738133)  
3     48330 (0.157165)  
1     32197 (0.104702)  
This should be treated as a Categorical - Ordinal variable.  
Check this relationship between this and REGION_RATING_CLIENT_W_CITY.  

REGION_RATING_CLIENT_W_CITY  
Description:  
Our rating of the region where client lives with taking city into account (1,2,3)  
Value Counts:  
2    229,484 (0.7463)  
3     43,860 (0.1426)  
1     34,167 (0.1111)  
This should be treated as a Categorical - Ordinal variable.  
Check this relationship between this and REGION_RATING_CLIENT.  