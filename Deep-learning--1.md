### _**`Introduction:`**_

To implement a logistic regression which contains the below expression P(Y=1|x) = 1/1+exp (-w*x + b) similar to Y= MX+C which was implemented using MNIST data which contains 50,000 images.
Then finally to show the graphs using tensor board.

**_` Objective:`_**

The main goal of this assignment is to learn the concepts like
Logistic regression 
Plot the graph models using tensor flow
Changing the hyper parameters to compare the results.

`# _**Approaches:**_`

Same as linear regression but here the data which we used from MNIST is large so that to compensate it we are taking batch size and literally changing the values of x and y.

`_**# Parameters:**_`

The used parameters in the logistic regression are
 Learning Rate = 0.1
Number of Training  used = 80
Size of the batch = 80
Displaying step = 3

`_**WORK FLOW:**_`

MNIST data set work flow is shown in the Tensor flow.
![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/graph.png?raw=true)

     

`_**Dataset:**_`

MNIST data set
MNIST data which contains 50,000 images.
These data set Is mainly used for digital image processing data bases.
MNIST data image of shape 28*28=784 pixels.


`_**Configuration:**_`

Python 3.6.4 is used and the main part of the code is developed using PyCharm shell software.


`_**Evaluation & discussion:**_`


Code pieces are given assessing the strategic relapse performed on MNIST dataset. 
Initially, tensor stream should be transported in into the work space. 
To peruse the information from datasets 'input _data' should be transported in shape tensor stream instructional exercises. 
Presently parameters are characterized to characterize the model required for ascertaining the precision of the dataset.
Training _iteration refers to the number of iterations the output results and display _step means the difference between the output of second and first epoch rate.

(1)constant batch_ size and display_ step, as the learning _rate increases the accuracy of the model increases.

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/first.png?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/second.png?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/third.png?raw=true)

(2)Constant learning _rate and display _step, as the batch_ size increases the accuracy of the model decreases.

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/fourth.png?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%201/documenation/fifth.png?raw=true)

Conclusion:

Performing MNIST data set on tensor flow a graph can be plotted.
Accuracy for different values are noted by changing the batch size and learning rates.
finally,

With constant batch size and training number, as the learning rate increases the accuracy of the model increases.

With constant learning rate and training number, as the batch size increases the accuracy of the model decreases.

With constant learning rate and batch size, as the training number increases accuracy of the model increases.












