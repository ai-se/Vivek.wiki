Part I:

Changes made since last meeting: **All the figures now have the same scale.** 
**Summary: WHERE technique for data compression works**

There are two aspects to this

- **Where the baseline training sample size is at a constant 70%**
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_apache_training_reduction.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_BDBC.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_BDBJ.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_LLVM.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_X264.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/BaseLine_is_always_70%25/cpm_SQL.png)


- **Where the baseline training sample size reduces wrt. to the size of the testing size (intuition is to minimize the overlap between training and testing samples).**
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_BDBC.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_BDBJ.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_LLVM.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_SQL.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_X264.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Baseline_varies/cpm_apache_training_reduction.png)

Part II:
**Changes since last time: **
**- Added 25, 50 and 75 percentiles of the population from generation 0**
**- Reporting only the minimum value that was observed till a particular point**

![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/Before_changing_stopping_condition/figure01_CPM_APACHE_.png)
![](https://github.com/ai-se/Vivek/blob/master/Results/July20/Before_changing_stopping_condition/figure02_cpm_X264_.png)
![](https://github.com/ai-se/Vivek/blob/master/Results/July20/Before_changing_stopping_condition/figure03_CPM_SQL_.png)
![](https://github.com/ai-se/Vivek/blob/master/Results/July20/Before_changing_stopping_condition/figure04_CPM_LLVM_.png)
![](https://github.com/ai-se/Vivek/blob/master/Results/July20/Before_changing_stopping_condition/figure05_CPM_BDBJ_.png)
![](https://github.com/ai-se/Vivek/blob/master/Results/July20/Before_changing_stopping_condition/figure06_CPM_BDBC_.png)

**Changed the stopping criteria:**
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure03_CPM_APACHE_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure04_cpm_X264_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure05_CPM_SQL_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure06_CPM_LLVM_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure07_CPM_BDBJ_.png)
![](https://raw.githubusercontent.com/ai-se/Vivek/master/Results/July20/After_changing_stopping_conditiion/figure08_CPM_BDBC_.png)