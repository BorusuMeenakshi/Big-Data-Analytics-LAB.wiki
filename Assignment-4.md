 **Class-id: 5**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-4

## Question:

##Spark Programming:


Write a spark program for the following Machine Learning Tasks.Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained. In  the  Wiki  Page,  include  a  brief  description  of  your  dataset  and  purpose  behind  image  classification problem

#Image Classification using decision tree algorithm and also calculating the accuracy of the model obtained and displaying the confusion matrix plotting actual versus observed values. 
 
## Description

Here we perform image classification using decision tree algorithm. we provide training samples first to make the algorithm learn about instances and after that, the evolved algorithm is tested by providing test instances. The model which gives the highest accuracy values is the best model fit for the data given.

Here the data that I provided is images of several Pokemon and these Pokemon should be classified correctly. We distribute our whole set of images likewise two-thirds of data is set as training data and the remaining one-third is set as testing data.
No matter what the data is these are the entities that will be present in the data sets. These are the 10 entities present in the data.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot6.PNG)

This here is the training data. as we want more accuracy on the test data we need to have an abundance of training data. Hence we have more training data than test data.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot8.PNG)

These images are the test data.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot7.PNG)

This is the code for the decision tree. 
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot2.PNG)

The calculations for the histogram data can be seen here.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot3.PNG)
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot4.PNG)

The categories of the images can be seen in the code.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot5.PNG)

The following are the operations performed on the data.
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot9.PNG)
This is the confusion matrix obtained. The accuracy of the model is 94%
![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB4/documentation/screenshot1.PNG)
