# Big Data Programming ICP4 for Spark

## In Class Programming 4 for Spark

## Objective:

Spark Streaming using Log File Generator: Spark Streaming using log file generator.
Spark Streaming for TCP Socket: Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
Spark Streaming for Character Frequency using TCP Socket.

## Tools Used:
Pycharm with Spark

Algorithms:

### 1. Log File Generator:

Code Snippet:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/1.PNG)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/2.PNG)


In this code above it shows the log file generation in data streaming. In file code when we run it it creates 30 files one after the other in a interval of 5 seconds and these files are stores the content from lorem.txt using the code and all the files created under the log folder. Whereas in the streaming code it creates the streaming of data from the txt files that are created from the file.py code. streaming will execute each in 3 seconds of time and here we are finding the word count from each file we are reading. First we run the file.py code and the log txt files creation continues and at the same time the streaming.py code also executes where we see the word count. Below are the screenshots which show the output.

Output:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/5.PNG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/10.PNG)

### 2. TCP Socket:

code snippet:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/3.PNG)
In the above code first we create the streaming context with 2 threads and batch interval of 5 and a dstream is created which connect to hostname and port number. First here the lines are divided into words then we count each word in each batch and we print them. First we execute the tcp.py in pycharm while on the same side we need to open the command prompt and use netcat. for that first we need to install netcat. after installing while running the program we need to type the nc -l -p port number command then type some words. These words will be shown as the output in the execution part. Below you can see the outputs screenshot.

Output:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/7.PNG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/9.PNG)
### 3.Bonus
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/4.PNG)
Spark Streaming for Character Frequency using TCP Socket:

Character count
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%204/documentation/8.PNG)