 **Class-id: 5**

**Name: Borusu Vijaya lakshmi Meenakshi**

# Lab Assignment-5
# Question
1.Spark Programming: Write a spark program for the following Machine Learning Task. Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained. In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem 

2.Client Application using Spark API Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial. 

3.Google Conversion Actions API Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial. 

# Description

# Question 1

Here we perform image classification using Random Forest algorithm. we provide training samples first to make the algorithm learn about instances and after that, the evolved algorithm is tested by providing test instances. The model which gives the highest accuracy value is the best model fit for the data given.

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

### Question 2
In this assignment we add a dynamic web page to the application of image classification. The web page displays a few predefined images as an input to the image identification program and the selected image is classified between the three predefined classes. The identification is not always perfect and can be wrong sometimes. Accuracy of the prediction is based on the efficiency of the algorithm and the quality of the image.

This is the spark code for image identification.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%205/documentation/1.PNG?raw=true)

This is the code for starting a server. This SimpleServer program initiates a server on the localhost.

![](https://github.com/UdayKiranDora/Big-Data-Analytics-and-Apps/blob/master/Assignment%205/documentation/3.PNG?raw=true)

We initiate the code using superstatic -g 

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/superstatic.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/jetbrains.PNG)

These are the images that we are classifying using the algorithm. These images are given as the input and are identified by the program.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/data_1.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/data_2.PNG)

Here we see that bag is correctly classified as a bag.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/output1.PNG)

# Question 3
The application is a conversational application used for conversing about the summary of the image annotation program done in the tutorial 3. The application is made using API.ai service provided by google. 

Here we create a google assistant using api.ai for summary interaction.

This is the intents page used to create intents in api.ai 

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/intents.PNG)

The questions posed by the users are guessed and the prompt reply for the question is given as a input.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/vid%20summary_1.PNG)

These are the various answers that can be used as a reply.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/vid%20summary_2.PNG)

In this page we add annotations for the applictaion

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/annotation%20intent.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/annotation%20intent._1PNG.PNG)

This is the JSON file created.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/json_1.PNG)

This is the integration page for the application.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/json_2.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/actions.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/preview.PNG)

This is the page testing the applications on its conversational abilities.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/output2.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB5/DOCUMENTATION/annotations.PNG)
