1.0 Introduction

In this In Class Programming global differential privacy was explored.

2.0 Objective

For ICP 5, the objective is to understand the following: what global differential privacy is and how it affects the privacy of database.

3.0 Explanation

Data privacy is a major concern. One method to help with the privacy of data is by using global differential privacy. Global differential privacy is where noise is added after the original dataset is queried. For the ICP5, noise was added to the dataset based on the Laplacian distribution. By using Laplacian noise is based on beta and epsilon. Epsilon is a variable the user chooses, and beta is calculated based on the sensitivity and epsilon. 

The following code shows the Laplacian noise function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP5/Photos/lapfun.JPG)

Both the summation query and mean query were used. The following summation query and the resulting sum are showing below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP5/Photos/sumfun.JPG)
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP5/Photos/sumresult.JPG)

The following mean query and the resulting sum are showing below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP5/Photos/meanfun.JPG)
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP5/Photos/meanresult.JPG)

4.0 Datasets

The dataset that was used for this in class programming was randomly generated. Zeros and ones were randomly selected for 100 data points. The parallel datasets were the same as the original dataset except one entry was removed.

5.0 Evaluation

By adding the noise after the query, the result was very close to the original dataset result. The one negative with the global differential privacy is the individual providing data has to trust the research to actually add the noise. Overall, if the research or whoever is using the data does add the noise the result will be close to the original and the privacy of the individual will be protected.


