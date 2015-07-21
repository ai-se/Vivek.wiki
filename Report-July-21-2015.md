# Data Compression

Training a learner can take up a lot of time and we beleive that most of the training samples are redundant. These results in a large training dataset which results in longer training time. To avoid this we have come up with **east-west WHERE** (WHERE is a hierarchical clusterer and east-west are poles in each cluster). The baseline for this experiment consists of 70% of the training dataset (sampled randomly).

Summary Result: east-west WHERE performs very close to the baseline (sometimes better-BDBJ)

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_BDBC.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_BDBJ.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_LLVM.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_SQL.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_X264.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Compression/cpm_apache_training_reduction.png)

# Performance Prediction
Once we found that east-west WHERE was seen to be effective we decided to use it to train CART(from scikit) and use various EAs to find the best configuration among the configurations using the datasets from [this](https://terapromise.csc.ncsu.edu:8443/!/#repo/view/head/performance-prediction/CPM).

Summary: The experiments shows GALE can find the optimal configuration faster than the learners like NSGA-II and DE.

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure01_CPM_APACHE_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure02_cpm_X264_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure03_CPM_SQL_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure04_CPM_LLVM_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure05_CPM_BDBJ_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July21/Searcher/figure06_CPM_BDBC_.png)
