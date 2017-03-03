 **Class-id: 5**

**Name: Borusu Vijaya lakshmi Meenakshi**

# Lab Assignment-6
# Question

Write a spark program for the following Machine Learning Task. Create your   own dataset   for   Image   Classification/Object   Detection   Problem.   Handle fuzzy classification/object detection  task using at least  two classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

I created my own dataset as shown in the image below and the objects that I added are cell, toy and sheriff. So, using the object detection code that used random forests and decision tree algorithm. Firstly, this model was trained with training images to identify what is the object that it was looking for and also knowing what object is that. After training phase is completed, a video was given as a test data output and throughout the video, if the desired object is found then that object is detected and highlighted with a red polygon around the object.

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/doc/data.PNG)

In these two pictures, we can see how the desired objects are identified and highlighted with red shapes around them.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/5.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/6.PNG)

This is the confusion matrix and accuracy rate obtained when trained the model using decision tree algorithm.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/0.PNG)

This is the confusion matrix and accuracy rate obtained when trained the model using random forests model. There is not much of a change but maybe when we use larger datasets we can see the difference among both the algorithms.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/0.PNG)

Write an Android application 

1)Image classification (fuzzy) and object detection through the Spark API  

2)Image classification/object detection using Clarifai API

This is done using spark API implementation and based on the amount of training data set input is given, the classification algorithm tries to predict in which class the object belongs into. So here we trained the model using two different inputs one is images of caps and the other is bags. In the first image as you can see it predicts correctly cap as cap.

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/doc/1.png)

But, as training data was not on the large scale the rate of prediction is low because and thus as you can see in this image a bag is predicted as a cap. So, for more clear and correct prediction we need to supply ample amount of training data. In spite, all of this our model is still good and has a prediction rate of 75%.

![](https://github.com/BorusuMeenakshi/ASE_TUTORIAL_LABS/blob/master/doc/2.png)

This is the output of image classification using Clarifai API. We give input of several images and as you can see annotations and their responding confidence values are displayed. So, tags are more suitable for the picture are displayed first in the list. The output is as shown below:

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/1.jpeg)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB6/Documentation/3.jpeg)




