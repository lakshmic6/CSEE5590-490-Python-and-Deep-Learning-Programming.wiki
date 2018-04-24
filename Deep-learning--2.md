**`# Introduction: `**
To implement a content arrangement and portraying it utilizing tensor stream for the characterization performed over convolution neural systems.Finally,requested to perform content characterization with CNN over another informational index that isn't already utilized as a part of the class. 
 
`**objective:**`
The main goal of this assignment is to learn the concepts like 
Text classification 
Convolution of neural networks 
Work flow in tensor board 
Changing the hyper parameters to compare the results. 

`**Approach**`

The approach for the assignment can be defined as simple steps given below:
Importing Data from Data set
Assigning X and Y Placeholders
Variable Weights and Bias Collection
Construction of prediction model
Optimize model for less errors
Train model for the training data
Compare the prediction and actual model variables
Compute the accuracy of the model
Change hyper parameters to get the results

`**Parameters**`

Below are the parameters set for the assignment:
ALLOW_SOFT_PLACEMENT=True
BATCH_SIZE=64
CHECKPOINT_EVERY=100
DEV_SAMPLE_PERCENTAGE=0.1
DROPOUT_KEEP_PROB=0.5
EMBEDDING_DIM=128
EVALUATE_EVERY=100
FILTER_SIZES=3,4,5
L2_REG_LAMBDA=0.0
LOG_DEVICE_PLACEMENT=False NUM_CHECKPOINTS=5
NUM_EPOCHS=200
NUM_FILTERS=128

`**Workflow:**`
The work flow of cnn is

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/work.jpeg?raw=true)

`**Data set:**`

Kaggle Consumer Finance Complaint Dataset.
The dataset contains of complaints given by everyone represented in rows.
The CSV file contains 17 columns listing the reasons for the complaints from about 5 lakh customers to the Financial sector.
The figure below shows the preview of the dataset obtained from the website.

`**Configuration:**`


python 3.6.4 code is built in pycharm
Tensor flow

`**Evaluation & Discussion**`:



![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/cnn_1.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/cnn_3.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_3.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_4.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_5.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_6.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/train_7.PNG?raw=true)


`**Results:**`



![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/op1.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/op2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/1.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/3.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/4.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/op3.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/5.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/6.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/7.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/deep%20learning%20-2/documentation/8.PNG?raw=true)

`**Conclusion:**`

By increasing the sample percentage, the accuracy value increases.
By increasing the sample percentage, the cross-entropy loss value decreases.
