The current strategy we use to select gene sets that strongly predict the response variable is cross validation. mean squared error is determined at \lambda 


a_covTest <- suppressWarnings(
          covTest::covTest(lars::lars(as.matrix(m@matrix), y, type = "lasso"),
                           as.matrix(m@matrix), y))
        m@colData$p.value = a_covTest$results[,3]
        