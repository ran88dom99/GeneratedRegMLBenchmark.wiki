First pass; cpuZ3735F v3.2.2 dp100 repcv5x2 hp16 os.W
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/First%20332v100dp5n3n16/First%20332v100dp5n3n16PowerTask.png)
![](https://github.com/ran88dom99/GeneratedRegMLBenchmark/blob/master/First%20332v100dp5n3n16/First%20332v100dp5n3n16Power.png)
Red is max. Blue & Black is mean and median. Green is number of successful learnings.
* basic latent features,114,0.95,bagEarth,bagEarthGCV,bayesglm,blasso,....
* polynomial C1 ^ 2,7,0.92055,bagEarth,cubist,gamSpline,ppr,RRF,RRFglobal,xgbLinear
* polynomial C1 ^ .5,4,0.93955,cubist,ppr,Rborist,xgbLinear
* polynomial C1 ^ -2 ,21,0.45315,avNNet,BstLm,bstTree,cforest,ctree,ctree2,cubist,dnn,earth,elm,foba, gbm,glmboost,icr,kknn,knn,lars,lars2,leapBackward,leapSeq,msaenet
* polynomial C1 t C2,1,0.86545,bagEarth
* polynomial C1 ^ C2,10,0.43225,avNNet,cubist,kknn,neuralnet,nnet,pcaNNet,qrf,svmLinear2, svmLinear3,xgbLinear
* polynomial C1 t C2 t C3^1d3,2,0.58425,bagEarth,earth
* mean subtraction in each row,1,0.24605,svmLinear2
* switches between 1 & -1 based on C1,4,0.95,cforest,ctree,ctree2,qrf
* switches between C2 & -C2 based on C1,1,0.95,cubist
* switches between C2+C3 & C4+C5 based on C1,2,0.47595,bagEarth,cubist
* switches between -C2-C3 & C2+C3 based on C1,1,0.35625,cubist
* randomly switches between C1 & C2,1,0.4389,svmLinear2



Only 49 learners did not crash more than 30%.