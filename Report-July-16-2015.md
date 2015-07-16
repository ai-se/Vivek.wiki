Part I:

The data set under consideration is split into two parts, training and testing. The size of the training set is varied from 50% of the total data to 90% of the total data.

Different schemes of training data reduction:
Below there are two schemes. They both use WHERE clustering algorithm
- EastWest : two poles from each cluster is used.
- Exemplar : best of each cluster is used to train

Others which can be explored are mean and median. 
- *Question*: I am not sure how to deal with mean and median in a discrete space. How do I deal with it?

Data sets explored are:
1. Apache

2. BDBC

3. LLVM

4. SQL

5. x264

Summary: East west does way better than exemplar but worse that the baseline, where all the data points are used.
Some of the graphs are really CPM SQL, CPM_BDBC, CPM_BDBJ  where the east west is better than the default. 
- *Question*: Is this a case of over fitting?

Picture:

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/CPM_BDBC.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/CPM_BDBJ.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/CPM_LLVM.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/CPM_SQL_100.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/CPM_X264.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/cpm_apache_training_reduction.png)


Part II:
This is the part where we compare the performance of GALE, NSGA-II and DE with a subset of the dataset (from EastWest). 

Summary: GALE does as good as NSGAII and DE but, the variability of the results is very high. I think since the number of evaluations is so low, we can actually have an history of solution and have a new stopping criteria.

- *Action Item*: Check if the stopping criteria works

Pictures:
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure01_CPM_APACHE_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure02_cpm_X264_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure03_CPM_SQL_4553_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure04_CPM_SQL_100_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure05_CPM_LLVM_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure06_CPM_BDBJ_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/SameData/figure07_CPM_BDBC_.png)

PartIII: Let DE and NSGAII use the full data and GALE uses less(compressed) data. Less data and less number of evaluations (what else can an engineer desire?)

Summary: The performance of none of the algorithms change, which means that the data compression really works.

Datasets where there are some visible changes (wrt to same data) are Apache, SQL-4553, BDBJ.

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure01_CPM_APACHE_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure02_cpm_X264_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure03_CPM_SQL_4553_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure04_CPM_SQL_100_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure05_CPM_LLVM_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure06_CPM_BDBJ_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July16/DiffData/figure07_CPM_BDBC_.png)