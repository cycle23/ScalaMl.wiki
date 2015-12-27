Note, before testing, I had to work out the items in [[Touch up and Bugs]]

The system is driven by test execution by chapters, but that makes it difficult to study results in the current form.

ScalaTest is being executed with a 50s timeout, so setting debug points is difficult. It can be done, but it then interferes with the test results. 

Executing one test at a time can be performed via the IDE via Edit Configuration on one of the test suites, ie: Chap1.

I changed the **Test kind** field to **Test name** and then set **Test Name** to:

"Chapter 1 Simple binomial logistic regression".

Or with sbt, simply:
```
sbt "test:test-only *Chap1 -- -t \"Chapter 1 Simple binomial logistic regression\""
```

The results are not matching what Chapter 1 text indicates: 
https://github.com/prnicolas/ScalaMl/issues/9

I was able to add a bit of extra code to create line graphs using the Count monitors to show the learning curve for the error rate, with a direct call to **display** from within **LogisticBinRegression.scala**. 

Experimented with various learning rates but was unable to reproduce the classification of 1 for the first data point in the test set.