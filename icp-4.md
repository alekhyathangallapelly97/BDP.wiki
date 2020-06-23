# In Class Programming 4
## Objective
1.To create Hive Tables and to Perform the Queries for Petrol Data given.

2.To create Hive Tables and to Perform Queries for Olympics Data.

3.To create Hive Tables and Perform Queries on Movielens dataset which has 3 datasets as movies, users and ratings.

## Approach for Petrol dataset:
Initially we have to connect to hive and create a table "petrol" with respective column names and data types using the below command

create table petrol(distributer_id string, distributer_name string, amt_IN string, amt_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated BY ',' stored as textfile;

The next step is to to load the required data that is present in "petrol.txt" which is been already downloaded using the below command.
### Query 1:
In this query we display the total petrol in volume which sold by the each distributer and output is as follows:

load data local inpath '/home/cloudera/Downloads/petrol.txt' into table petrol;
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.1.JPG)
### Query 2:
In this query we display the top 10 distributors ids for selling the petrol and also the total amount of petrol sold in volume by each distributor. The command and output is:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.2.JPG)
### Query 3:
In this query we display the 10 distributor ids who sold the petrol in lease amount. The commands and output is:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.3.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.4.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.5.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.6.JPG)
### Query 4:
In this query we display the distributors which have the difference of petrol sold in volume in and out and the difference should be greater than 500. The command and the output is:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.7.JPG)
## 2)Perform Queries for Use Case based on Olympics Data. See the Slides for details.
 
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.1.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.3.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.4.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.5.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.6.JPG)
## 3)Perform Queries for Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings.

### List all movies with genre of movie is “Action” and “Drama”
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
### List movie ids of all movies with rating equal to 5.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
### Find top 11 average rated "Action" movies with descending order of rating.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
