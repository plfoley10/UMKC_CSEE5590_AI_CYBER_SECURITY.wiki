1.0 Introduction

In this In Class Programming local differential privacy was explored.

2.0 Objective

For ICP 4, the objective is to understand the following: what local differential privacy is and how it affects the privacy of database.

3.0 Explanation

Data privacy is a major concern. One method to help with the privacy of data is by using local differential privacy. Local differential privacy is where noise is added to each individual data point. For the ICP4, noise is added by simulating two (2) coin flips. The first coin flip determines if the original data point is kept or not. If the data point is not kept the second coin flip determines what the data point is changed to. By doing this the original result can be recreated by removing the noise at the end. However, since not all data points are the original data points, the original data cannot be exactly determined. Thus, protecting the privacy of the data.

The first step was to create the coin flip function. The below code was used for that function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP4/Photos/coinflipfun.JPG)

The noise level stayed consistent, but the database size was changed. The following demonstrated this:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP4/Photos/coinflipdb10000.JPG)

In addition to testing the affects on varying database sizes, the amount of noise was also tested. The following code shows the modification to the coin flip function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP4/Photos/coinflipfunvaryingnoise.JPG)

The following shows the results of the largest dataset with the largest noise:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP4/Photos/noise0.8result2.JPG)

4.0 Datasets

The dataset that was used for this in class programming was randomly generated. Zeros and ones were randomly selected for varying sizes. The size ranged from 10 to 10,000. The parallel datasets were the same as the original dataset except one entry was removed.

5.0 Evaluation

For first part ICP4, the larger the dataset the better the closer the result was to the actual result of the original database. This was again demonstrated when changing the size of the database and a large amount of noise. However, when the database was significantly smaller the worst performance was when the noise level was large.

