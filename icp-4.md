# In Class Programming 4
## Objective
1.To create Hive Tables and to Perform the Queries for Petrol Data given.
2.To create Hive Tables and to Perform Queries for Olympics Data.
3.To create Hive Tables and Perform Queries on Movielens dataset which has 3 datasets as movies, users and ratings.
## Approach for Petrol dataset:
Initially we have to connect to hive and create a table "petrol" with respective column names and data types using the below command

create table petrol(distributer_id string, distributer_name string, amt_IN string, amt_OUT string, vol_IN int, vol_OUT int, year int) row format delimited fields terminated BY ',' stored as textfile;

The next step is to to load the required data that is present in "petrol.txt" which is been already downloaded using the below command.

load data local inpath '/home/cloudera/Downloads/petrol.txt' into table petrol;
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.1.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.2.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.3.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.4.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.5.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.6.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/1.7.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.1.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.3.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.4.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.5.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/2.6.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp4/Documentation/3.1.JPG)
