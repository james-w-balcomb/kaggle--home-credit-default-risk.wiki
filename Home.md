Welcome to the kaggle--home-credit-default-risk wiki!!


### Dependent Variable (DV)
The target outcome is 1, in the target variable 'TARGET', in the application_train.csv file.  
Description:  
Target variable (1 - client with payment difficulties: he/she had late payment more than X days on at least one of the first Y installments of the loan in our sample, 0 - all other cases)  


### Evaluation
Submissions are evaluated on the Area Under the ROC Curve (AUC) between the predicted probability and the observed target.  


### Submission File
For each SK_ID_CURR in the test set, you must predict a probability for the TARGET variable.  
The file should contain a header and have the following format:  
SK_ID_CURR,TARGET  
100001,0.12  
100005,0.90  
100013,0.23  


### Data-Sets
Data-Set 1 (DS1): application_train (application_train.csv)  
Data-Set 2 (DS2): application_test (application_test.csv)  
Data-Set 3 (DS3): bureau (bureau.csv)  
Data-Set 4 (DS4): bureau_balance (bureau_balance.csv')  
Data-Set 5 (DS5): credit_card_balance (credit_card_balance.csv)  
Data-Set 6 (DS6): installments_payments (installments_payments.csv)  
Data-Set 7 (DS7): POS_CASH_balance (POS_CASH_balance.csv)  
Data-Set 8 (DS8): previous_application (previous_application.csv)  


### Baseline Values for Variables:  
CODE_GENDER: "F" {"F", "M", "XNA"}  
EMERGENCYSTATE_MODE: "No" {"No", "Yes", NaN}  
NAME_CONTRACT_TYPE: "Cash loans" {"Cash loans", "Revolving loans"}  
