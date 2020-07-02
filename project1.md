
# PROJECT BASED EXAM-1
NAME: ALEKHYA THANGALLAPELLY


CLASS ID: 16
## INTRODUCTION
* This project deals with Hadoop mapreduce,Hive,Hiveql, Apache solr.
## Tools:
* Cloudera
* Hive
* Apache solr

## INPUT
The dataset used in this project is found [here](https://umkc.box.com/s/oiagnrbmolxzc0tdkjw5jxbcfecis0un).

* This Dataset has 10 columns.
* Column 1 has Video ID(11 characters).
* Column 2 has Uploader of video.
* Column3:Interval.
* Column4:Category of video.
* Column5:video length
* Column6:video views in number
* Column7:video rating
* Column8:Number of ratings given for video
* Column9:Number of comments done on videos.
* Column10:Related video ids with uploaded video.
## APPROACH

  In this problem set main task is to find the top 10 rated videos in youtube.So the mapper should associate the rating with video ID and reducer created list of top 10 highest rated videos.
   In Mapping stage,we need to split each row into video data and then we have to seperate each data entry and then we pass key value pait to the reducer.
In reducer class,to hold the keyvalue pair we use dynamic array.By using it top 10 videos are rated in order.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/project1/Documentation/9.PNG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/project1/Documentation/10.PNG)


## EXECUTION





![](https://github.com/alekhyathangallapelly97/BDP/blob/master/project1/Documentation/4.PNG)

## OUTPUT

* Output was printed on console

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/project1/Documentation/5.PNG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/project1/Documentation/7.PNG)

# QUESTION 4
## 1  Idea of your project briefly
* In task1 we have to apply map reduce to find the common friends

* we have 3 phases. Mapper,reducer and main class.
 Main class has main method and object is created in this reducer class we use string tokenizer to split input into keyvalue pairs in reducer class we combine all the results and reduce the output of mapper class output

* In MapReduce algorithm is applied, each video category is applied as key with value 

 

* Reduced algorithm is developed with dynamic array

In this mapping is done.
## 2.Explain the usage of the project in today’s World.
* The task is to find mutual friends.

* This helps to improve our network.We use facebook instagram everyday we receive many requests we can get to know them by checking mutual friends.

* In the next task we find the top 10 rated videos which is most liked video.

* In the third task perform queries on given dataset retrieve data from the tables based on conditions.




## 3. Mention the portion of the project clearly which you have worked.

* In this problem set main task is to find the top 10 rated videos in youtube.

* So the mapper should associate the rating with video ID and reducer created list of top 10 highest rated videos.

*  In Mapping stage,we need to split each row into video data and then we have to seperate each data entry and then we pass key value pait to the reducer.

* In reducer class,to hold the keyvalue pair we use dynamic array.By using it top 10 videos are rated in order.

## 4 What challenges you faced during the development process.
The main challenges:
 * while creating jar files i have not included .

*  class files which resulted in error while running jar files while applying mapreduce on dataset.

## 5 Explain the milestones of your project
* We partitioned the work similarly and begin working cooperatively. Any issue looked by bunch part is talked about by us all. Everybody needed to add to the venture similarly. 

* Initial two errands were a greater amount of like conveying a similar thought of MapReduce so that took parcel cooperating. The third errand is somewhat unique contrasted with other two. Besides the three undertakings are individual doesnot require an incorporation. We examined the issues we are confronting and the others where sufficiently kind to help.







