1. Parameter tuned for Random Forest. [Results](https://github.com/vivekaxl/sbse-icse2014/blob/master/de2.pdf)
Parameters tuned are:
Datasets: nasa93,coc81
Configurations:

opti12:         mss=23,msl=14,n_estimators=584,max_features=13        
          
opti24:         mss=4,msl=7,n_estimators=671,max_features=7

opti50:         mss=16,msl=6,n_estimators=288,max_features=19         --same

opti100:        mss=16,msl=6,n_estimators=288,max_features=19        --same

opti200:        mss=2,msl=2,n_estimators=1000,max_features=22

***

de12:           mss=2,msl=4,n_estimators=536,max_features=11      
            
de24:           mss=2,msl=4,n_estimators=536,max_features=11

de50:           mss=2,msl=4,n_estimators=536,max_features=11

de100:          mss=16,msl=6,n_estimators=288,max_features=19

de200:          mss=16,msl=6,n_estimators=288,max_features=19


Note: the trailing numbers in the configuration name indicates time spent to find the configuration.

***

Description of the parameters:

msl:                 The minimum number of samples in newly created leaves

mss:                The minimum number of samples required to split an internal node

n_estimators:  The number of trees in the forest

max_features: The number of features to consider when looking for the best split

***

2. LexisNexis. [Collection](https://docs.google.com/document/d/1k-PKCBkDW__S9ECpBwOeEfhlTaIleJC_AtPMEm5pSO0/edit?usp=sharing) of best practices 