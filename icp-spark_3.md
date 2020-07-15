# Big Data Programming ICP3 for Spark

## In Class Programming 3 for Spark
### Objective:
Perform DataFrames & SQL in Scala/Pyspark by Considering the dataset given.

Import the dataset and create data frames directly
Save data to file
Check for Duplicate records in the dataset
Apply Union operation on the dataset and order the output by Country name
Use Groupby Query based on treatment. 6.Apply the basic queries related to Joins and aggregate functions
Write a query to fetch 13th Row in the dataset
### Tools Used:
Intellij with the scala plugin
### Tools Used:
https://umkc.box.com/s/xaaz45tnk2k1j51gnm2f7zt9vin9v12b

### Approaches:
IMPORT, SAVE, UNION AND GROUP
Code Snippet:








![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/12.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/13.JPG)

In the above code you can see that first we download the dataset into our system and then using sqlcontext we read and then load the data which is in the format of csv file. After that the loaded data is saved into a file and tablename is specified. 
Output:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/21.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/22.JPG)


code snippet:

In this code we are checking the duplicate records for the dataset. here we are selecting count and the column 3which is grouped by column 3 and the count should be greater than 1. Below is the output for the query.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/15.JPG)
output:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/24.JPG)
In this union query we take the care optics column which contains yes,no and not sure data in it and when we apply union on it first the union is done on yes and no and gives out the common ones in them and the it is ordered by another column. Whereas in the group by query it done on the treatment column. The outputs for the queries are shown below.


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/14.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/23.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/16.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/25.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/17.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/18.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/26.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/19.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/27.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/31.JPG)




![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/29.JPG)




![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%203/documentation/28.JPG)



