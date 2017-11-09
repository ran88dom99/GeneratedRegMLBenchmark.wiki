Second set. Basically everything from "7 to 10" folder. I was messing with the scoring mechanisms so results may be faulty. Only one complete cycle for MLR(3cv32hp) while 3 (6hp5cv,32hp7x5cv,3cv32hp) for caret. MLR only surpasses Caret on two generators and is surpassed on two as well. See [7 through 10 compare](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/7th%20through%2010th%20minnecc%20compare.ods). MLR's best learners are cubist 8, 3 forms of SVM 6, Kriging (km) 5, model based recursive partitioning tree with fitted models at each leaf(mob)3, brnn, gamboost, glmnet 2.
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/10th%20lcv%20hhp%20first%20mlr/10th%20lcv%20hhp%20first%20mlrPowerReorder.png?raw=true)




Red is max. Blue & Black is mean and median. Green is number of successful runs.


Correlation between Caret's variable importance.
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/pearson.png)
Diagonal is correlation between different pre-processing. Its often lower than neighbors. 