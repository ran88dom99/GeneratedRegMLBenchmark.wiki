[Many benchmarks have been run on common real world datasets](https://datascience.stackexchange.com/a/18380). This Benchmark is over generated extremes.

Second set. Basically everything from "7 to 10" folder. I was messing with the scoring mechanisms so results may be faulty. Only one complete cycle for MLR(3cv32hp) while 3 (6hp5cv,32hp7x5cv,3cv32hp) for caret. Caret's highest performance:
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/8th%20superlong%2016n32%2035adaptive%20rna%20nzv/8th%20superlong%2016n32%2035adaptive%20rna%20nzvPowerTask.png) 
MLR only surpasses Caret on two generators and is surpassed on two as well. Completely solves "ifs C2+C3 & C4+C5 on C1" and representations of missing data as outlier. a * b * c simply or as 2 layer ifs statement still unsolved. Same for needles in haystack. See [7 through 10 compare](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/7th%20through%2010th%20minnecc%20compare.ods).
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/10th%20lcv%20hhp%20first%20mlr/10th%20lcv%20hhp%20first%20mlrPowerTask.png?raw=true) 
"Random" of 12.5% is because of a fault that also inflates the other scores. When running MLR on simply random data with 25 test data points it generates 4x more scores over 4% than Caret.  MLR's best learners are cubist 8, 3 forms of SVM 6, Kriging (km) 5, model based recursive partitioning tree with fitted models at each leaf(mob)3, brnn, gamboost, glmnet 2. Blue dot at highest possible means algorithm was able to solve at least one problem as well as or better than any other algorithm.
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/10th%20lcv%20hhp%20first%20mlr/10th%20lcv%20hhp%20first%20mlrPowerReorder.png?raw=true)
Caret's again to compare:
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/8th%20superlong%2016n32%2035adaptive%20rna%20nzv/8th%20superlong%2016n32%2035adaptive%20rna%20nzvPowerReorder.png) 

## Best cross validation and CV for learners
Some learners need different amounts hyper-parameters and cross validation. Partly through [7 through 10 compare](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/7th%20through%2010th%20minnecc%20compare.ods) and partly through ![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/789%20low%20high%20cv%20hp%20with%209s%20extra/lhw%20vs%20hh%20and%20boxes%20per%20learnr%20combo.png?raw=true) I guess that the following learner hpcv combinations work best (and if - precedes worst). 

ll 6hp5cv: earth, BstLm, qrnn, -pcaNNet 

lhw 3cv32hp: Rborist, pcaNNet,  ?SBC  -fail: glm.nb, gamboost, ctree2,glmboost, leapSeq,ctree,svmLinear2,

hh 32hp7x5cv: gbm, krlsPoly, kknn, xgbLinear, RRF, cubist, rlm,  -SBC, 
-fail: bagearthgcv,gcvearth,lmStepAIC,glmStepAIC,bridge,lm,glm,bayesglm,blassoAveraged,treebag,rpart1SE,



Some learners benefit from specific pre-processing.

cns:msaenet, gam, bam, svmLinear2, BstLm, gbm

asis:"svmLinear3", "relaxo",  "superpc", "xgbTree",Rborist,

range:"avNNet", "nnet", "pcaNNet", "glm.nb" ,ppr,


## Correlation between Caret's variable importance.
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/ExpiramentsAnalyses/7%20to%2010%20range%20asis%20cvhp%20first%20mlr%20importance/pearson.png)
Diagonal is correlation between different pre-processing. Its often lower than neighbors. 