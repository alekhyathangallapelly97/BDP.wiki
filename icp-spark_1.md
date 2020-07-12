# In Class Programming 1 for Spark
## Objective:
Write a spark program with an interesting use case using text data as the input and the program should have at least Two Spark Transformations and Two Spark Actions. present this for the word count using map reduce paradigm.

Secondary Sorting in Map Reduce Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

## Tools Used:


Intellij IDE with scala programming language

## Configurations:


The following libraries have been added to the build.sbt file.

## Approach:


## Word Count Program
In the above code it depicts that first, we give few words to the input file and then word wise count is made based upon the regular expression which is given in the above code. Then we generate the output for the input. Map and flatmap that is foreach and take() transformations are used in this. So when we run the code we get the following output which will be shown below showing the input file also.
### code snippet:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/code1.JPG)


### Input 1:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/input1.JPG)

### output 1:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/output1.JPG)



## Secondary Sort Program:
The secondary sorting is performed in the above code and it is the technique where all the keys and values both are stored in the map reduce phase and the splitting of the data in the code is done using ','. By the spliiting of the data the mapping, sorting of data and the partitioning is also done. Here grouping of data is done based on composite key and first the groupig is done and then sorting is followed. Below shows the input file and generated output files.

### Code Snippet:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/code2.JPG)

### Input:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/input%202.JPG)

### output:

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%201/documentation/output2.JPG)