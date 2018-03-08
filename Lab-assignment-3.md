`# Objective:`

To Perform different tasks utilizing machine learning components. 

Task 1: To perform direct discriminant examination on our preferred dataset 

Task 2: To execute SVM order with straight and Rbf portion. 

Task 3: To tokenize, lemmatize content from an info document and to discover top five bigrams from them and furthermore discover the sentences that contain the main 5 bigrams. 

Task 4: Analysis over K-closest neighbours calculation.

`# Features:`

In this task we get to both python inbuilt highlights and by introducing required bundles 
1.Access scikit figure out how to import direct discriminant examination bundle to create the model 
2.Access scikit learn bundle to fit svm classifier 
3.Access nltk bundle to perform different tasks like tokenization, lemmatization, producing bigrams. 
4.Access sklearn to perform K implies closest calculation analysis.

`# Configuration:`

Software used: Python 3.4
IDE: PyCharm

`**Input / Output: **`

1. Program for performing linear discriminant analysis on the Data set we choose: 

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/1stque.PNG?raw=true)


![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/1st%20ans.PNG?raw=true)

2. Program to perform support vector classification on linear kernel and rbf kernel: 

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/2ndque.PNG?raw=true)
 
![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/2ANS.PNG?raw=true)
 
3. Program to take input text file and perform lemmatization, tokenization, generating bigrams and searching for the sentences with top 5 bigrams. 

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3stqu.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3stque2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.1.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.3.PNG?raw=true)

4. Program to perform K Nearest Neighbours to generate accuracy for one cluster and 50 clusters over the given data set: 

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.1que.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.2que.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.1ans.PNG?raw=true)

`**Implementation: **`

1)Analysis over LDA and Logistic regression:

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/1stque.PNG?raw=true)

Result:


![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/1st%20ans.PNG?raw=true)

On account of both strategic relapse and LDA I.E., Linear discriminant investigation, two of them are from the linear_model. Them two have likenesses, yet their genuine distinction tolls up when we play out the bit and the way we get to the parameters. Frequently, Logistic relapse is favored over LDA as it is especially strong in nature. In any case, for the situation, when we have every one of the necessities to perform grouping LDA performs better finished Logistic relapse.

2)Analysis over rbf and liner kernel accuracies:
The accuracy of SVM classification over linear kernel:
The accuracy of SVM classification over RBF kernel:

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/2ndque.PNG?raw=true)

Result:

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/2ANS.PNG?raw=true)

From the information above, it recommends that straight portion is preferable appropriate over rbf bit to anticipate the information display for the iris informational index. However, we may not affirm the same for the other informational collections. By and large we realize that, when the highlights are increasingly, straight bit beats over rbf piece as there is no need of high dimensional space to foresee the highlights. In any case, this doesn't imply that it turns out to be valid in every one of the cases as an appropriately tuned rbf piece can never beat direct portion also.

3)lemmatization, tokenization, generating bigrams and searching for the sentences with top 5 bigrams. 

RESULT:

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.1.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.2.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/3st.3.PNG?raw=true)

Here in this program, we utilize different parts of nltk bundle to perform tasks on the info record. For instance, we utilize nltk.tokenize to perform tokeinization of words. Similarly, perform lemmatization and afterward produce bigrams from the lemmatized words. At that point we discover the most well-known best 5 bigrams from them and contrast and each sentence of the yield record and afterward print out the sentences that contain the best five bigrams.

4)K Nearest Neighbours to generate accuracy for one cluster and 50 clusters over the given data set:


![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.1que.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.2que.PNG?raw=true)

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/Assignment%203/documentation/4.1ans.PNG?raw=true)


Name itself recommends what k-implies is. Information at n focuses is grouped in k bunches, in which every one of the information thing has a place with the group with the closest mean. Here we have thought about various number of bunches to keep an eye on the precision. Right off the bat, we considered 1 bunch and later we considered 50 groups and performed k-implies grouping to check the execution of precision. 


`### Deployment & Limitations: `



•In the initial segment of the task, we have composed a program in Pycharm, performing direct discriminant investigation on the considered iris dataset. The significant constraint here is that we are playing out the investigation by considering a little informational collection with respect to the ongoing datasets. At the point when the examination is performed on huge informational indexes, the outcomes may differ considering the execution on the informational collection that is thought about at this point. 

•In the second part, we have composed program to perform Support vector characterization for this situation. I have taken the case as specified in the inquiry i.e., 20%test information and 80% preparing information. SVM arrangement is performed on both straight portion and non-direct bit i.e., rbf bit. For the informational index considered here, straight part based svm grouping beats over the non-direct rbf piece based svm arrangement. The fundamental confinement may be the considered informational index. Here we see that we have considered iris dataset which has four highlights like sepal length, width and so on. For this situation, where the highlights are obliged to a specific number, direct part may have beated in precision for svm characterization. Be that as it may, it might fluctuate amid other informational collections with bigger measures of information. 

•In the third part, we have composed program to perform different activities utilizing nltk bundle on the record taken as information. The info document comprises of content information. From nltk bundle we import different capacities to tokenize the information, lemmatize the tokens and after that likewise to discover bigrams from the lemmatized information and play out a counter task to discover the recurrence of every bigram. After that we check for the main 5 bigrams and restore the sentences that contain them. I for one don't see confinement on this program. One restriction may be the measure of the content record. On the off chance that the content document is of huge size, say 20gb, it may make a computational test to the framework because of it unnatural size of gigantic information. 

•In the fourth part, we are planned to perform K-implies bunching on the thought about dataset. We perform K-implies grouping with various bunch sizes, say 1 and 50. And after that note the different changes that happen when the quantity of bunches change. We locate an extraordinary change in precision in both the instances of various number of bunches. Precision changes radically here when the quantity of bunches change. In any case, it doesn't have any significant bearing to each datum set. As this execution is restricted to this dataset. This may be an impediment. At the point when the dataset transforms, we can't ensure a similar change in the exactness when we think about such number of bunches.

References: 

•http://scikitlearn.org/stable/modules/generated/sklearn.cluster.KMeans.ht ml •https://stackoverflow.com/questions/19145332/nltk-countingfrequency-of-bigram 
•https://scikitlearn.org/0.16/modules/generated/sklearn.lda.LDA.html




