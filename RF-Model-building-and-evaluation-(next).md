# Before Cross Validation 

As we know in the earlier page, before building the RF model, you need to know the mtry ,the Ntrees and the maxnodes. 

Usually we could do a CV to find out these parameters and choose the best. 

There are several ways to do the CV (not considering the maxnodes as we did not want the tree to be pruned): 
1 Using repeated CV to build the for loop and loop will contain 3 levels; 1 is the mtry loop, 2 is the Ntree loop, 3 is the CV folds
   1.1 For each mtry, ntree and CV loop, print the AUC (Area under the curve, refer to ROC curve)
   1.2 The highest Average AUC will be the best pair of (mtry and ntree)

2 Using the rfcv function in the RandomForest package to get the best mtree range  
3 Combining the 1 & 2 together

# Cross Validation  
If you are familiar with `library(caret)` 



