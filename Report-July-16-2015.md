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
One thing that is interested is CPM SQL where the east west is better than the default. 
-*Question*: Is this a case of over fitting?

Picture:

