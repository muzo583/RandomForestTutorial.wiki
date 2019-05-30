# Random forests
Random forests is an algorithm that constructs a multitude of decision trees for the
model of the data and selects the best of the lot as the final result. We can use the
randomForest function in the kernlab package for this function. The randomForest
function looks like this:

`randomForest(formula, data=NULL, ..., subset, na.action=na.fail)`

The various parameters of the randomForest function are described in the
following table:

## Parameter Description
   & formula    & This is the formula of model                 &

   & data       & This is the dataset to be used               &

   & subset     & This is the subset of the dataset to be used &

   & na.action  & This is the action to take with NA values    &

For an example of random forest, we will use the spam data, as in the section
Support vector machines.

First, let's load the package and library as follows:

 `install.packages("randomForest")`
 `library(randomForest)`
Now, we will generate the model with the following command (this may take a while):

` fit <- randomForest(type ~ ., data=spam)`

Let's look at the results to see how it went:

 `fit`

Call:
randomForest(formula = type ~ ., data = spam)
Type of random forest: classification
Number of trees: 500
No. of variables tried at each split: 7
OOB estimate of error rate: 4.48%
Confusion matrix:
nonspam spam class.error
nonspam
 2713
 75 0.02690100
spam
 131 1682 0.07225593

We can look at the relative importance of the data variables in the final model, as
shown here:

` head(importance(fit))`
 
MeanDecreaseGini

make  7.967392

address  12.654775

all  25.116662

num3d  1.729008

our  67.365754

over  17.579765


Ordering the data shows a couple of the factors to be critical to the determination.
For example, the presence of the exclamation character in the e-mail is shown as a
dominant indicator of spam mail:

charExclamation 256.584207

charDollar 200.3655348

remove 168.7962949

free 142.8084662

capitalAve 137.1152451

capitalLong 120.1520829

your 116.6134519

# Reference:
@book{Toomey2014,
author = {Toomey, Dan and Gondaliya, Reviewers Amar and Rafi, Mohammad and Yin, Tengfei},
file = {:home/mustafa/.local/share/data/Mendeley Ltd./Mendeley Desktop/Downloaded/Toomey et al. - 2014 - R for Data Science Learn and explore the fundamentals of data science with R R for Data Science Credits.pdf:pdf},
isbn = {978-1-78439-086-0},
keywords = {www.it-ebooks.info},
title = {{R for Data Science Learn and explore the fundamentals of data science with R R for Data Science Credits}},
url = {www.it-ebooks.info},
year = {2014}
}