 **Class-id: 5**

**Name:Borusu Vijaya lakshmi Meenakshi**
# Lab Assignment-2

## Question:

##Spark Programming:

Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count)
 
# Description

* It implements the word count of the paragraph as an input provided by the user.

* It computes the frequency of words in the paragraph and they are represented in the word count and their frequency number.

* It sorts out the frequency of numbers in the descending order and their list is shown accordingly in output 2.

This is the input for the spark application. From this input, we map the words by using hash maps and also count the

frequency of the words in the paragraph.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Input.PNG)

This is how the output is shown where the words and by side of the word is the number which shows the frequency of that

word in the document.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Output1.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Output2.PNG)

This is the output obtained from the input document when we apply the sort by transformation in spark application. 

Because of the sort by function, the output is shown in descending order.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Output1_1.PNG)

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Output2_1.PNG)

The actions used are reduce, collect and saveastextfile in the spark application.

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Reduce.PNG)

The transformations used are map and flat map and sort by transformations. These are used for shuffling, reducing and 

producing the final output. 

![](https://github.com/BorusuMeenakshi/Big-Data-Analytics-LAB/blob/master/LAB2/documentation/Sort.PNG)






