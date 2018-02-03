## ASSIGNMENT 1:

``AUTHOR``
# Author:Lakshmi Mrudula Chamala(16253401)
# Class ID-11
``OBJECTIVE``

The main objective of these lab assignment is to learn all the key basics of the python i.e., using conditional statements and loops and tuples ,lists and strings to execute code in an better way with desired output.


``FEATURES``
The features involved in the assignment are
`Validate password:`

In any web application the client needs to login utilizing a legitimate secret word. For the UMKC Web application, the accompanying are prerequisites for substantial secret key. 
a) secret word length must be in the vicinity of 6 and 16 characters in length. 
b) it ought to have no less than one numeric esteem. 
c) watchword ought to contain an extraordinary character in the rundown of $, @, !, * 
d) secret key ought to contain no less than one upper and lower case letter. 
The errand to python work utilizing circles to set a substantial secret word for client login.

`Reversing sentence:`

The following task involves
a)Finding middle word
b)Reversing the sentence
c)Finding the big word of the sentence.

`Triplet sum to 0`

IN the given task in an array it gives the numbers of sum of triplets which equals to zero.
`Finding the common students and uncommon students in both of them individually`
Easy understanding.
usage of inbuilt keywords. 

`CONFIGURATION:`
IDE: pycharmCE2017
Language: python 3.6.4

``INPUT/OUTPUT``

# Task 1:

For UMKC web application, the password should meet some requirements to be accepted. A desired password is entered by the user and code iterates itself until the desired password meets the requirements of the valid password and prints it if it is a success.
The screenshot shows the input being entered by the user in green and the modifications are given. The output is shown with a Success message and printing the valid password which meets the given details.

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/1st%20ques.PNG?raw=true)

`RESULT:`

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/first%20ques%20ans.PNG?raw=true)

#Task 2
Python function that accepts a sentence of words from user and display the following:
a)Middle word
b)Longest word in the sentence
c)Reverse all the words in sentence 

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/second%20ques.PNG?raw=true)

`result`

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/second%20ques.PNG?raw=true)

# Task 3:
This task takes input a list of numbers separated by “,”. List of numbers who sum gives a zero are printed as output.

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/ques%20triplets.PNG?raw=true)

`Result`

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/triplets%20ques%20answer.PNG?raw=true)

# Task 4:

Python and Web classes student list are given as an input for this task. The output comprises of two lists.
One of them printing the list of students who have common classes in both the courses mentioned.
While the other list is to print remaining students who does not have any common between the courses.

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/last%20que.PNG?raw=true)

`Result`

![](https://github.com/lakshmic6/CSEE5590-490-Python-and-Deep-Learning-Programming/blob/master/assignment%201/documentation/last%20que%20ans.PNG?raw=true)

``# IMPLEMENTATION``

# TASK 1:

In this program, we implement password authorization to check whether the password meets the security requirements or not. 
Initially we declare the special symbols list. Later we call a variable and input the password into it. Now we check for various conditions to match with the security requirements. We use isdigit() function to verify whether there are numbers in password, islower() function to verify whether there are any lowercase letters, isupper() function to verify whether there are any uppercase letters, len() function to get the length and check for the required length. 

# TASK 2:
At first we would pronounce a capacity to perform different tasks on strings. To turn around the string that we have taken as info, we utilize '::- 1' which would make us the framework to peruse the string from the last list of each word in the string till the primary list of each word in the string. This would print the turn around if the entered string. 

Presently to print longest word, we would perform straight correlation utilizing the lengths of each word in the string. We would at first proclaim a variable and afterward continue putting away the lengths of the words and contrasting it and the later ones and afterward refresh if the word length is more noteworthy than the past one. At that point print the word relating to the word with the longest length. 

Presently in this part, we have to print the center words in the string. We make the code basing on the rationale that, if the quantity of words in the string are even, at that point the quantity of center words will be two and if the quantity of words in the string are odd, at that point the quantity of center words is one. For recognizing this, we first include the quantity of words the string and after that contrast it and either odd or even and afterward print the center words utilizing if/else condition.

# TASK 3:
Here we look for triplets that would entirety up to zero in the entire rundown of numbers. At first we would pronounce a rundown with numbers. Introduce three factors to store three numbers. Presently use for circles to scan for each number over the other in the rundown which would whole up to zero shaping triplets. We utilize inbuilt genuine/false incentive to keep repeating over the circles and find if some other triplets exist.

# TASK 4:
Presently we announce two rundown with understudy names of python  and understudy names of web development Presently we have to contrast both the rundowns with print the understudies who have taken both python and web development classes. We use for circle to contrast each understudy in one rundown and each other understudy in the other rundown and after that print basic understudies in both the rundowns. 

Presently we have to print the rundown of understudies who have taken just a single of the both python or web development classes. Presently we perform odd out picking look by contrasting both the rundown and afterward printing the understudies who are not in both the rundowns.

``### DEPLOYMENT:``

In the initial segment of the task, we have composed a program in Pycharm, for approving the secret word, regardless of whether it meets the security prerequisites or not. When we finish composing the program, we would then run the content. Python to the greater part of the point takes after best down approach. Dislike aggregation based dialect, but rather translator dialect. After that capacity is called and input is taken, it would run every one of the tenets through each approval run and confirm whether the secret word meets security necessities or not. 

In the second part, we have composed program to perform different activities on strings and get the required outcomes. When we take the string input, at that point we would pass the string as info at that point perform tasks to turn around the string, print center expressions of the string and to print the longest word in the string. 

In the third part, we have composed program to discover the triplets from the rundown that would entireties up to zero. When we run the program, the rundown of numerical passages is passed on to the capacity and each number is added to some other two numbers in the rundown and is confirmed whether the rundown entireties up to zero or not. 

In the fourth part, we would think about two individual records and afterward cross them in like manner for client ask for based outcomes. We pronounce two records with understudies of two unique classes and after that pass them on to the capacity to analyze both the rundowns. After examination, it would produce the arrangement of understudies who are in both the classes and furthermore understudies who have taken just a single class.

``### LIMITATIONS:``

speed
version compatibility
In task 3 it is not accepting float values.

In the initial segment of the task, we have composed a program in Pycharm, for approving the secret word, regardless of whether it meets the security prerequisites or not. When we finish composing the program, we would then run the content. Python to the greater part of the point takes after best down approach. Dislike aggregation based dialect, but rather translator dialect. After that capacity is called and input is taken, it would run every one of the tenets through each approval run and confirm whether the secret word meets security necessities or not. 

In the second part, we have composed program to perform different activities on strings and get the required outcomes. When we take the string input, at that point we would pass the string as info at that point perform tasks to turn around the string, print center expressions of the string and to print the longest word in the string. 

In the third part, we have composed program to discover the triplets from the rundown that would entireties up to zero. When we run the program, the rundown of numerical passages is passed on to the capacity and each number is added to some other two numbers in the rundown and is confirmed whether the rundown entireties up to zero or not. 

In the fourth part, we would think about two individual records and afterward cross them in like manner for client ask for based outcomes. We pronounce two records with understudies of two unique classes and after that pass them on to the capacity to analyze both the rundowns. After examination, it would produce the arrangement of understudies who are in both the classes and furthermore understudies who have taken just a single class.

``## REFERENCES:``
stackoverflow - password check & tuplets
geek for geeks - middle word & Reverse string 
javapoint - tuplets
Tutorial point - reverse program









