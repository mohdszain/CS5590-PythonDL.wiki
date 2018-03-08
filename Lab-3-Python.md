**Author:** Shajee Uddin Zain Mohammed

**Objective:** To learn the concepts of Linear regression, Support vector machine, Natural Language Processing in python language.

**Features:**Linear Regression, Tokenization,Lemmatization, Linear Kernel and Rbf Kernel. 

**Configuration:** Python 3.6.4, PyCharm version 2017.3.3

**Input/Output:** 
1) Applying Linear Discriminant Analysis on a dataset

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/LDA.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/LDA_op.JPG)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/LDA.png)

2) Support Vector Machine

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/SVM.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/SVM_op.JPG)

3) Natural Language Processing

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/Lem1.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/lem2.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/lem_op1.JPG)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/lem_op2.JPG)

4) K-Nearest Neighbours

Yes, the accuracy will be effected because when you consider k=1 then we are restraining the region and making the classifier more blind to the large set of neighbours.
Since the region is small we get more accurate results. It will have low bias but high variance. 

When we use large values of k then we explore the large regions which have smooth decision boundaries which means, it will have low variance and high bias 

**Implementation:**
1)Linear Discrimination Analysis:

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/LDASn.JPG)

Here I have defined the model as the linear model and assigned the two variables of the dataset to the X and Y axis to plot the Linear graph.
2)Support Vector Machine:

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/LDASn.JPG)

In this analysis I have taken a predefined dataset and applied the two different kernels to find out which one suits the best for this dataset. Here even we are trying to find what is the reason for the difference.

Here accuracy of the linear kernel is more than the Rbf because linear kernel is easy and fast to train the model as I have used 80% data as the train dataset and 20% as the test  dataset the accuracy of the Rbf does not improves. Since the dataset I’m using is more suitable for linear as it does not have multi-dimensions. Rbf will be more accurate when we have more training data for observation than the number of features.

3)Natural Language Processing:

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/lemSn.JPG)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab3/Documentation/lemsn1.JPG)

Here you can see that first we are reading a text file and tokenization the sentences and these sentences are again tokenized into word.Then we are lemmatizing the words i.e, grouping Nouns, verbs, adjectives and adverbs are grouped into sets of cognitive synonyms.Then we are applying the bigram to the text file and finding out the top 5 most repeated bigrams. Using this bigram I'm extracting the sentences with these words and grouping the sentences with the most frequent bigrams.

**Deployment:**

Clone the file on your computer. Download Python 3.6.4 and PyCharm IDE on your PC. Open PyCharm, click on file,open,files location of the cloned file. Select a file you want to execute. Right click on mouse then select run "filename". Enter the input and check the results.

**Limitation**

The Clusters cannot be divided in more than 3 since they overlap for more than 3 clusters.
The accuarcy of the rbf kernel doesnot increase for this dataset used in the program. We need large dataset.
The text file must be punctuation free as the punctuation are repeated constantly so we get most bigrams with the punctuations. 

**References** www.stackoverflow.com; www.python.org.
