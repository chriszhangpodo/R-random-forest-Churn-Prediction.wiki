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
you probably know it is quite handy to do the CV via `trainControl`, while caret RF is quite slow as it tunes the model automatically by using tuneLength or tuneGrid  

This time we will use our own repeated CV by using R script and combing with the rfcv method

 `rfcv(data[,predictors],data[,outcomenames] , cv.fold=5, step=2, recursive=FALSE)`

Then we could get the plot by using `with(result, plot(n.var, error.cv, log="x", type="o", lwd=2))`
Then you could get the best range of mtry is from 16-40 and let's cut it to 30 (by experiences)  

Then we will use the CV to find out the best mtry and ntree pairs  
`cv <- 5  
trainSet <- training1.1set5.2     
cvDivider <- floor(nrow(training1.1set5.2)/(cv+1))    

for (mtry1 in c(20,24,28,30)){    
  for (ntree1 in c(600,700,1000)){   
     indexCount <-1    
     for (cv in seq(1:cv)){    
    #assign data chunk to data set      
      datatestIndex <- c((cv*cvDivider):(cv*cvDivider +cvDivider))    
      dataTest <- trainSet[datatestIndex,]    
    #Other Chunks into Train   
      dataTrain <- trainSet[-datatestIndex,]    
    #train    
    rf.cv.1 <- randomForest(x=dataTrain[,predictors1],y=dataTrain[,outcomename1], ntree = ntree1,mtry = 
  mtry1,importance=TRUE)    
    gc()    
    #predict      
    predictions <- predict(rf.cv.1,dataTest[,predictors1],type="prob")
    
    #accuracy by ROC and AUC   
    predictions.y <- predictions[,2]   
    pred.1 <- prediction(predictions.y,dataTest[,outcomename1])   
    auc <- performance(pred.1,"auc")   
    auc <- unlist(slot(auc,"y.values"))    
    
    #print(auc)   
    print(paste(mtry1,ntree1,cv,auc))   
     }
  }
}`






