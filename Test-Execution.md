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