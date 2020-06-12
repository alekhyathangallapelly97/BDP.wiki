Objective 1
Counting the frequency of words in the given input text file using map reduce algorithm

Approach
A new java project is created in Eclipse of Cloudera and all the external jars are imported. Then a java class WordCount is created in which the code is written to count the frequency of word
# Hadoop MapReduce and Hadoop Distributed File System(HDFS)

### We use 

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/code.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/code1.JPG)
This part of the code is called reducer which takes key value pairs as input and groups the like words together and increments the count of each word depending on the number of key value pairs for each word.

Once the code is written successfully then the jar file is exported.

Initially a directory is created in Hadoop File System (HDFS) to store our input file using the below command

[cloudera@quickstart ~]$ hadoop fs -mkdir input

The input text file is stored in input directory of HDFS using the below command.

[cloudera@quickstart ~]$ hadoop fs -put /home/cloudera/wordcount.txt input/

Finally the Map reduce job is performed using the below command.

$ hadoop jar /home/cloudera/WordCount.jar WordCount input/wordcount.txt output

Here our output file that contains our word count is stored in output directory of HDFS.

It's time to visualize our output which is done in Hue. Please find the below screenshot of output.
Objective 2
Counting the frequency of words in the given input text file that starts with letter 'a' using map reduce algorithm

Approach
The mapping logic for this objective remains same and the logic for counting the words that starts with 'a' is implemented in the reducer block. The reason behind this is that if the logic is implemented in the mapper then the performance is degraded. By this approach the load is almost evenly distributed between mapper and reducer so that performance is improved.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/o1.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/o2.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/o3.JPG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp2/Documantation/o4.JPG)