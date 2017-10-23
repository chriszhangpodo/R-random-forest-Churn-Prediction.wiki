# Data Preparation
1. Looking for last 10 years data cross the database which will be in client contract level (not client Id level) 
2. data will be written in CSV format with approx. 400,000 rows with 50 variables 
3. Target feature is the "churn_flg"
4. Data contains categorical type / numeric type /Date type
5. Data contains NA 
6. Assume Data had no writing errors (except NAs, all other is valuable)
7. Assume all date is in just data format only

# Data feature analytics

Using R studio to pre-analyse the data feature  
Looking the summary of the data  
`summary(fulldata1)`  

And then we could get total 77 features summary: 
1. contract_life_year and month has negative value which is not valid and need to be cleaned
2. client attitude answer has a lot of NA, so we decided to change the feature to one hot encode  
3. call center data has a lot of NA, but we will regard all NA to 0 (as if there is no call from call center, the record will be marked as NA)  
4. In order to have the most accurate feature and optimize the learning, for one contract, we will use AVG / MIN / MAX / TOTAL to calculate the calling data (per one contract from one client, staff may run a lot of calls to the client, so we had to capture as much as possible calling data in the input)  
5. For a lot of the categorical data, if there is a NA, we will mark it as a new factor called "unknown"  

### with a lot of the data feature work, we did it in SQL server. we will think to use hadoop Map-reduce job to push the hard work if data volume is large enough. Actually, next episode we will discuss how to use hadoop to process the big data with Map-reduce  

### in the same time, by using 400,000 observations, we may not quickly train the sample data in the future (even we just use 20% portion of the total), we need to think distributed calculation in our cross validation in the training.

### By having 400,000 rows data, it is not realistic to use "leave one out" CV method, let's discuss this later   

