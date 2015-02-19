* Tried looking for features in the code

  * Collect code from repos

  * Build AST and get frequency of node types

  * Normalize values 

  * Calculate (max(feature_i) - min(feature_i))/max(feature_i). Any row with value 1 would mean that it was not used by one of the participants

![](https://raw.githubusercontent.com/vivekaxl/LexisNexis/master/ExtractFeatures/Feb19/Screenshot%202015-02-19%2013.39.40.png)

  * If feature vector is considered as a representation of skills, I used Euclidean distance

![](https://raw.githubusercontent.com/vivekaxl/LexisNexis/master/ExtractFeatures/Feb19/Screenshot%202015-02-19%2013.40.07.png)


* Things I want to look for into:
  * Know what is the programmer is doing in the file, by using library names and apis used - This would also talk about programmer expertise with a different techniques
  * This technique assumes that the code is only written by one author which is not the case in a lot of companies. How can we deal with it?