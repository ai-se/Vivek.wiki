Classifier Accuracy:
- Vary the training data from 50% to 99% 
- mean MRE is calculated over 10 runs

Observation:
- The MRE doesn't vary by a lot
- Average MRE has a decreasing trend, with an exception of CPM_SQL_4553

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_APACHE.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_BDBC.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_BDBJ.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_SQL_100.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_LLVM.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/CPM_SQL_4553.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/cpm_X264.png)

Comparisons:

Parameters Used:
- No of generations: 20
- No of lives: 3
- No of repeat: 10
- Properties of DE
* * -- F = 0.75 # extrapolate amount
* * -- CF = 0.3 # prob of cross over
- Properties of GALE
* * -- GAMMA   = 0.15  #Constrained Mutation Parameter
* * -- EPSILON = 1.00  #Continuous Domination Parameter

Algorithms used to benchmark:
- DE
- NSGAII

Observation:
- GALE has a poor performance in CPM_BDBC and CPM_BDBJ(the score dips in the last generation)
- GALE's performance is very similar to other algorithms in CPM_LLVM, CPM_SQL_100, CPM_SQL_4553
- GALE's performance is little worse in CPM_APACHE and CPM_X264


![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure02_CPM_APACHE_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure03_cpm_X264_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure04_CPM_SQL_4553_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure05_CPM_SQL_100_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure06_CPM_LLVM_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure07_CPM_BDBJ_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July7/figure08_CPM_BDBC_.png)