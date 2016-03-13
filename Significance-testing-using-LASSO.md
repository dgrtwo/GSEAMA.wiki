## Using cross validation ##

The current strategy we use to select gene sets that strongly predict the response variable is cross validation. Mean squared error is determined across values of lambda. non-zero betas at a lambda one standard error above the minimum are chosen as significant predictors.

## Using covariance test statistics ##

[covariance test statistics](http://www.ncbi.nlm.nih.gov/pubmed/25574062) for LASSO implemented in [covTest](https://cran.r-project.org/web/packages/covTest/index.html)

`
a_covTest <- covTest::covTest(lars::lars(as.matrix(m@matrix), y, type = "lasso"), as.matrix(m@matrix), y)
        m@colData$p.value = a_covTest$results[,3]
`        