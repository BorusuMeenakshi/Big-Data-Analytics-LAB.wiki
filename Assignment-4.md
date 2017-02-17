 **Class-id: 5**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-4

## Question:

##Spark Programming:


Write a spark program for the following Machine Learning Tasks.Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained. In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem

#Image Classification using decision tree algorithm and also calculating the accuracy of the model obtained and displaying the confusion matrix plotting actual versus observed values. 
 
## Description

Here we perform image classification using decision tree algorithm. we provide training samples first to make the algorithm learn about instances and after that, the evolved algorithm is tested by providing test instances. The model which gives the highest accuracy value is the best model fit for the data given.

Here the data that I provided is images of several Pokemon and these Pokemon should be classified correctly. We distribute our whole set of images likewise two-thirds of data is set as training data and the remaining one-third is set as testing data.

No matter what the data is these are the various classes that will be present for the data set Pokemon and these are the 10 classes present in the data.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot6.PNG)

Let's take Pikachu for instance, for this class below is the training data. As we want more accuracy on the test data we need to have an abundance of training data. Hence we have more training data instances than test data instances. Using these instances the model tries to learn and adapt accordingly so that it can make the right classifications.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot8.PNG)

Below images are the test data instances. Based on the training instances the evolved model tries to classify the test images. Some predictions are correct and some are wrong for each class.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot7.PNG)

The model learns and tries to correctly classify the instances into their respective classes. The model can classify the instances correctly or wrongly into their respective classes. Histograms are also maintained to know how many records were correctly classified and how many records got wrongly classified. 

Below are two such cases:

1. Correctly Classifying Pikachu as Pikachu:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot3.PNG)

2. Wrongly Classifying Pikachu as Bulbasaur:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot4.PNG)

The various categories of the Pokemon image dataset can be seen in the code:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot5.PNG)

This is the whole image data set:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot10.PNG)

This is model directory structure and you can see the group of clusters and the histograms for correct and wrong classifications. Everything is recorded well and maintained in this directory:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot9.PNG)

The final output obtained is the confusion matrix plotted for actual versus observed values. Thus, from this matrix, we can understand how correctly the classifications are made and also in the end after the confusion matrix we can see the accuracy rate for the model:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot1.PNG)


