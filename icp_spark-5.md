# Big Data Programming ICP5 for Spark



## In Class Programming 5 for Spark


## Objective:

Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created
Concatenate chunks into list & convert to DataFrame.
Remove duplicates
Name Columns
Output DataFrame
Create vertices
Show some vertices
Show some edges
Vertex in-Degree
Vertex out-Degree
Apply the motif findings
Apply Stateful Queries.
Subgraphs with a condition.

## BONUS:

Vertex degree
What are the most common destinations in the dataset from location to location
What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from
Save graphs generated to a file

## Part 1:

## IMPORT THE DATASET AND CREATE THE DATAFRAMES:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/1.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/2.JPG)


Here we are importing the stations.csv and trips.csv files and are creating the dataframes on the import statement and also printing the schema. We can see from the screenshot above.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/3.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/4.JPG)

## CONCATENATION:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/5.JPG)

In this code we are concatinating two columns of the station data that are the longitude and latitude and the output is shown as below.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/6.JPG)

## REMOVING DUPLICATES AND NAMING COLUMNS:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/7.JPG)

In this code for removing the duplicating we are using the distinct function on the id column of the station dataset. The distinct function here retrives the unique values for the particular column id and removes the duplicates present in the column. Whereas also we are renaming the columns in both the datasets. From above code we can see that the column 'name' of the station data is renamed to 'id' and from the trip table the columns of 'start station' and 'end station' is renamed into 'src' and 'dest'.

## OUTPUT DATAFRAME:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/8.JPG)


As we already created the dataframes for the datasets from the import statement itself, here in this code we are displaying the dataframes. Below is the output.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/9.JPG)


## CREATING VERTICES AND DISPLAYING THEM:



![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/10.JPG)

In this code we are first creating the vertices from station dataset and edges from the trips dataset. Then we are displaying the vertices and edges as you can see below.



![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/11.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/12.JPG)


## VERTEX IN DEGREE AND OUT DEGREE:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/13.JPG)


In this code we are getting the in and out degrees and we are ordering it by descending order and only displaying 5 values. Below is the output.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/14.JPG)


## MOTIF FINDINGS:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/15.JPG)


In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. We are displaying the possibilities here. The output is shown below.



![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/16.JPG)

## BONUS:


## VERTEX DEGREE AND COMMON DESTINATION:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/17.JPG)

In this code we are taking the column start station from station data and column name from the trip data and rename into id and we are performing the union function on them and bringing out the vertex degress and only displaying the first 5 of them. The output is shown below.


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/18.JPG)

## HIGH IN DEGREE AND FEW OUT DEGREE:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/19.JPG)


In this code we are creating the in and out degree views and selecting the indegree, outdegree and id and joining them with inclusion of ids. Then creating the bonus4 view and selecting the id from bonus4 as ordering indegree as ascending and outdegree as descending and displaying them.


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/20.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%205/Documentation/21.JPG)


