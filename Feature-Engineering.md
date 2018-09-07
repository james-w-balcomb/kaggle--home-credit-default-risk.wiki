# Ratios / Percentages


Income per Child  
Ratio of Income to Amount Borrowed  
Rank of Income per Job Type  
Percentage of Price that was Financed  


```python
# ... [1]
df['ratio__AMT_CREDIT__ANNUITY_RATIO'] = df['AMT_CREDIT'] / df['AMT_ANNUITY']

#
df['ratio__AMT_INCOME_TOTAL__AMT_CREDIT'] = df['AMT_INCOME_TOTAL'] / df['AMT_CREDIT']

# How much of the price of the good was financed?
df['ratio__AMT_CREDIT_AMT_GOODS_PRICE'] = df['AMT_CREDIT'] / df['AMT_GOODS_PRICE']

# ... [2]
df['ratio__DAYS_EMPLOYED__DAYS_BIRTH'] = df['DAYS_EMPLOYED'] / df['DAYS_BIRTH']

# ... [2]
df['ratio__DAYS_ID_PUBLISH__DAYS_BIRTH'] = df['DAYS_ID_PUBLISH'] / df['DAYS_BIRTH']

# ... [2]
df['ratio__DAYS_LAST_PHONE_CHANGE__DAYS_BIRTH'] = df['DAYS_LAST_PHONE_CHANGE'] / df['DAYS_BIRTH']

# ... [2]
df['ratio__DAYS_REGISTRATION__DAYS_BIRTH'] = df['DAYS_REGISTRATION'] / df['DAYS_BIRTH']
```

# References
[1]
https://www.kaggle.com/c/home-credit-default-risk/discussion/62707


[2]
https://www.kaggle.com/kailex/tidy-xgb-all-tables-0-796


[3]
https://www.kaggle.com/willkoehrsen/introduction-to-manual-feature-engineering

