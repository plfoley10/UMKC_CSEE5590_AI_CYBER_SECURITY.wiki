1.0 Introduction

In this In Class Programming differential privacy was explored.

2.0 Objective

For ICP 3, the objective is to understand the following: what differential privacy is and how different queries on a database can affect the privacy of database.

3.0 Explanation

Privacy is a huge concern when using data. If information can be extracted from the database itself or information can be determined using the database and other resources the database is not private. In addition, depending on what query is used on the database can also have a larger or smaller impact on whether the data is secure. To demonstrate this database of zeros and ones was randomly generated and parallel databases were also generated. The parallel database consisted of removing a single entry from the database. When a query was performed on the original database and the parallel database resulted in the same output the data was secure. If the result was not the same the database was not secure. To generate the original database the following function was used:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/createdbfun.JPG)

To generate the parallel databases the following code was used:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/getparalleldbfun.JPG)

Another function was used to call the original database function and to call the parallel database function. The following code shows this function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/getbothfun.JPG)

Next the different query functions were created. The following shows the summation function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/sumfun.JPG)

The following shows the mean function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/meanfun.JPG)

The following shows the threshold function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/thresholdfun.JPG)

After the query functions were created the sensitivity was created. This function generates the original and parallel databases, queries the databases, determines the greatest difference between the original database query result and the parallel database query result. The maximum difference was called the sensitivity. The following shows the sensitivity function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/senfun.JPG)

The sensitivity results for the summation are shown below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/sumsenresult2.JPG)

The sensitivity results for the mean are shown below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/meansenresult.JPG)

The sensitivity results for the threshold are shown below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/senresultthresh.JPG)

The last part the 10th data point was removed and the threshold sensitivity was reevaluated. The following code shows the adjustments made to the sensitivity function:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/remove10fun.JPG)

The results for the 10th data point removal is shown below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/remove10result.JPG)
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP3/Photos/remove10result2.JPG)

4.0 Datasets

The dataset that was used for this in class programming was randomly generated. Zeros and ones were randomly selected for 5000 entries. The parallel datasets were the same as the original dataset except one entry was removed.

5.0 Evaluation

For ICP3, the sum function had a maximum sensitivity of one (1). This is large and indicates that the security of the database is poor. The reason why the privacy is poor is because when a one (1) is removed from the database the summation of the entire database will be one (1) less than the summation of the original database. The mean function on the other hand, had an improved sensitivity of around 0.5. The reason why this is because the mean is the summation of the entire database divided by the number of entries in a database. Therefore, the maximum difference between the mean of the original database and the parallel database will be the sum of the original database subtracted by 1 and then divided by the total number of entries in the database. Lastly, the threshold query resulted in the best possible security. The threshold query summed the database and then depending on if the sum was greater than a certain threshold the resulting sensitivity was one (1) and if the summation was less than the threshold the resulting sensitivity was zero (0). Therefore, the threshold could be adjusted so the resulting sensitivity would be zero for all possibilities which indicates the data was secure.
