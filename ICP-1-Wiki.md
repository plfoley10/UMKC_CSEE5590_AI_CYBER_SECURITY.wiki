1.0 Introduction

In this In Class Programming Pytorch was explored.

2.0 Objective

For ICP 1, the objective is to understand the following:
	What a Pytorch tensor is and how to convert it to and from a numpy array.
	How to load training and testing data. 
	How to build a neural network.
	How to train and test a neural network.

3.0 Explanation

Pytorch is a framework to easily build, train, and test neural network. The underlying data structure for Pytorch is tensors. To build a tensor the following code can be used:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part1/BuildingTensors.JPG)


Tensors are very similar to numpy arrays and therefore can be easily converted to and from each other. The following code demonstrates that:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part1/converttotensorfromnumpy.JPG)

One thing to keep in mind whenever multiplying any tensors together is making sure the sizes do not mismatch. For example, the features and weights have the same size of 1x5. However, to multiply them together the weights matrix will need to be reshaped. The following code shows how to accomplish this:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part1/Output.JPG)

In addition, the image above also demonstrates the fundamental building blocks to a network. Multiple outputs or nodes would be stacked together to form a neural network. Each node has a simple linear equation along with an activation function. The linear each in this case is output = weights x features + bias. The activation function determines if the node fires in a network. If the output is below a certain threshold the node will not fire.
To easily build a neural network the nn module in the Pytorch library can be used. The best method is to use both the sequential module to build the network. The follow code demonstrates a neural network:
![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part4/buildnetwork.JPG)

In this case the first layer will have 784 inputs and an output of 128. The output is then passed through a ReLu activation function. After going through the activation function the output is then passed to the input of the next layer. The output of this layer is then passed through another ReLu activation function before going to the final output layer. The output layer then passes the output to the LogSoftmax function which determines the probability for each class.

In addition to building the network the loss function and the optimizer need to be specified. The loss function determines the loss between the actual class of the image with generated class from the model. The optimizer is the type of function used to optimize the weights during the training of the model. See below to view the loss and optimizer function that were used in this example:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part4/buildlossandopt.JPG)

Prior to training and testing the data needs to be loaded. The following is how the data was loaded and normalized for this model:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part4/trainingandtestingdata.JPG)

The next step is to train the model. The loss should decrease during training, but the loss should not get too low or else the model will become overfit. To train the model the following code was used:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part4/trainnetwork.JPG)

Lastly, the model will need to be tested. When testing the model the data used should not have been used in the training phase. To test the model the following code was used:![](https://github.com/plfoley10/UMKC_CSEE5590_AI_CYBER_SECURITY/blob/master/ICP1/Photos/Part4/testnetwork.JPG)


4.0 Datasets

Two different datasets were used. The first dataset, the MNIST dataset, consisted of 64 handwritten digits zero through nine. Each digit was twenty-eight by twenty-eight image. The second dataset, the fashion MNIST dataset, consisted of training set of 60,000 images and a test set of 10,000 images. Similar to the MNIST dataset the fashion MNIST dataset only contains ten different images.

5.0 Evaluation

The neural network performed very well with both datasets. Prior to training the model the network randomly selected which category to classify the image. However, after training the neural accurately classified the image. For the fashion MNIST dataset the test data was also accurately classified. This means the model was not over trained on the training data.


