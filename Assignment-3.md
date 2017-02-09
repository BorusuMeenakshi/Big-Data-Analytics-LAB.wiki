 **Class-id: 5**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-3

## Question:

##Spark Programming:


Write a spark program for the following Machine Learning Tasks. A group of primatologists wants to study the details of the daily movement, activities, and interactions of a group of 6 chimpanzees living on "chimp island" - a natural, though somewhat open habitat about 50 meters in diameter, bounded on all sides by water, in the San-Diego zoo. Since they don't want to sit all day every day recording the second-by-second positions and activities of the chimps, they have come to you, a computer vision expert, for automated assistance. They are interested in both compiling statistics about the movement and location of individuals and in the frequency and locations of different interactions and activities (feeding, sleeping, grooming, fighting, etc.) They are willing to help in labelling relevant activities, even to the point of answering a few hundred quick questions per day of data (what's she doing here?), but they don't want to sit through 24 hours of video to do it. Ultimately they want an automated database that they can use to find out how many hours a day chimp Jane sleeps and where histogram preferred eating locations, obtain statistics on who grooms whom, etc. 

#Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets. 
 
## Description

For the given problem we build a linear regression model as follows with two parameters i.e. coefficient of location
and coefficient of activity. So, basing on the coefficient values we iterate the model regressively until you find that the best model which predicts the test data with more precision. The no of iterations are made that many times until where comes a stage where classification matrix of the current matrix is equal to classification matrix of the previous iteration.

Continuously, regressing the data we have two coefficients as shown in the diagram. Two-thirds of data is used as training data and one-third of the data is used as test data. We have training and test errors as shown below. The test error is almost similar to training error rate which implies that we attained a suitable model for classifying our data aptly.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/linear.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/testtra1_in.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/testtra1.PNG)

#Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.

## Description

This is finding the model using K-Means clustering and here we take the datasets and find the centroids for the data points. Basing on the distance of each point from the centroids chosen we classify the points into clusters. The iterations are done until the clusters are correctly formed and clusters formed in the current iteration is same as 
clusters formed in the previous iteration.

The error and data sets are as shown below in the diagram. clustering on training data clusters are formed as
shown in the diagram. There are two clusters formed in class 1 and class 2. This is all about k-mean regression model to given problem.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/kmeans.png)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/input3.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/output3.PNG)

#Video Annotation: 

#Build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API.

## Description

In this simple application we pass video as an input, divide the video into frames and Clarifai API basing on the knowledge it has annotates the frames accordingly with confidence values associated with each tag given to the frame.

This is how the input video is given into the application!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/input.PNG)

When keyframeDetection is run the main keyframes in the video are segmented and stored as images as follows!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/keyframes.png)

When ImageAnnotation is run the created keyframes are chosen and out of them main frames are picked up which are significantly different to that of other key frames present and these main frames are annotated and shown in the ouput!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/frames.png)

This is where we add in the clarifai API credentials so as that video annotations can be made from the sample input!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/keycred.PNG)

This is the output for the simple video annotation application that we have created!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/output.PNG)

This is the mainframe1 output!! 

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/image0.PNG)

This is the mainframe2 output!! 

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/image1.PNG)

This is summary of the mainframe 1 output!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/summary1.PNG)

This is summary of the mainframe 2 output!!

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB3/Documentation/summary2.PNG)

### Summary:

The image is an ** illustration** or a **sketch** of **child**ren having **fun** **outdoors** with a 
beautiful **sky** in the background. One on them is in a wheel**chair**. This feels like it is a 
**family christmas celebration** in **winter vacation**.








