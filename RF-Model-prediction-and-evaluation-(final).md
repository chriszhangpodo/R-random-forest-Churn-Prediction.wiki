# Continuing on the Model confusion matrix
```
      N     Y class.error
N 24383  1153  0.04515194
Y   880 24656  0.03446115
```
From the confusion matrix, we could see that:  
the the precision of the model on N is  
Precision(N) = tp / (tp+fp) = 24383/25536 = 0.9548481 (which is the 1 - class.error on N)  
Recall(N) = tp / (tp+fn) = 24383/25263 = 0.96517 

the the precision of the model on Y is  
Precision(Y) = tn / (tn+fn) = 24656/25536 = 0.96554 (which is the 1 - class.error on Y)  
Recall(Y) = tn / (tn+fp) = 24656/25809 = 0.95533

As this confusion matrix is from the oob data validation on model training, so it just give us a idea of how well it performs in the validation or how well it performs by using our parameter setting. 

We still need using unseen data to test the model for the performance. 

# Prediction on the Model
First we need to make sure the testing data is unseen data. 