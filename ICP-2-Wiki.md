1.0 Introduction

In this In Class Programming neural networks training and testing were explored.

2.0 Objective

For ICP 2, the objective is to understand the following: how to train and test a neural network, how to add dropout layers to a neural network to help the network not be overfit, how to save and load a neural network, and how to load data that is not a preexisting dataset in Pytorch.

3.0 Explanation

It is important to not only train your neural network but to also test the network as well. To test a network you'll want to have data that the network has not seen or was not used during the testing phase. The reason is because you want the network to be generalized enough that can handle real world data. To accomplish this you do not want your network to be trained to the point of overfitting. To begin the below code shows how to load both training and test data:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/loaddata.JPG)

The next part involves building the network. To begin with we will not have a dropout layer. See below code that shows the network:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/buildnetwork.JPG)

After building the network, the network was trained and also tested. This step is shown in the code below as well as the results from the training and testing:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/networkwithtesting.JPG)
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/results.JPG)

To help with overfitting one method that is used is called dropout. This randomly selects input units to be dropped. In this network anything with a probability of 0.2 will be selected. This is shown in the following code:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/dropout.JPG)

The following shows the results of training and testing of this new network:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%205/result2.JPG)

The next part of the ICP covers saving and loading of a network. After building, testing, and training a model it can be saved and loaded for a later time frame. To save the state of a network use the following code:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%206/savenetwork.JPG)

There are two steps to loading the network. The first step is to create a dictionary that contains all the weights, bias, etc. After the dictionary is created then using that dictionary to create a network:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%206/loadwithcheckpoint.JPG)
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%206/loaddict.JPG)

An issue that can occur when reloading a network is if the user forgets what the original architecture is and tries to specify a different architecture when loading the network. To fix this issue the architecture should be saved in the file as well as the network weights and biases. The following code demonstrates this:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%206/dict.JPG)


The last part of the ICP explored using dataset that wasn't apart of Pytorch datasets. The dataset that was used originally did not come in the form that was necessary to load the data properly. The images needed to be divided into a dogs folder and cats folder for both the training and testing sets. In addition, the naming convention for the images caused and error. Therefore, the images were renamed to generic names. After setting the folder up the way Pytorch requires it the following code was used to transform the images and load both the training and testing datasets:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%207/loaddata.JPG)

After the data was loaded Alexnet was used to classify the images. In this case the pretrained Alexnet was used and did not perform well since cats and dogs were not class Alexnet recognized. To get a better accuracy retraining the last couple layers would need to occur. The training, testing, and results for the pretrained Alexnet are shown below:

![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP2/Photos/Part%207/networkandtest.JPG)

4.0 Datasets

Two different datasets were used. The first dataset, the fashion MNIST dataset, consisted of training set of 60,000 images and a test set of 10,000 images. The fashion MNIST dataset only contains ten different images. The second dataset consisted of images of cats and dogs. The training set had over 25,000 images and the test set had over 12,000 images.

5.0 Evaluation

For the first part of ICP2, the network actually performed better without a dropout layer versus with a dropout layer. In this case, since the network is fairly simple a dropout layer might not be necessary. In a more complex system with more data and classes using a dropout layers would help decrease the overfitting. The third part of ICP3 did not have great results. However, instead of building a network from scratch alexnet was used. In this case since the output layer was not retrained to the correct number of outputs the accuracy was low. If the last layers were retrained the accuracy would increase.