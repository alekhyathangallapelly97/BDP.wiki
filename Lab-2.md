# Lab 2: Spark Streaming Task

## Overview
Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards.

Internally, it works as follows. Spark Streaming receives live input data streams and divides the data into batches, which are then processed by the Spark engine to generate the final stream of results in batches.

## Objectives
Perform Word-Count on Twitter Streaming Data (any topic) using Spark.

## Count Hashtags in a Twitter Stream Using Windows.
We can implement word count algorithm on Twitter messages with static and dynamic approaches. The static approach is to pass all the tweets and perform the word count from the beginning of the time we started the Spark application. However, this would approach is not most accurate one since Twitter messages are time-bounded and they have a trend. The other approach is to use window operations in order to find the trends in Twitter messages. Here we will implement the second approach.

First of all, we connect to a socket where Twitter messages are streamed in. For doing that we need to create a Twitter Developer account and have the credentials to use the streaming. Then we used the following code which makes use of tweepy library to stream the Twitter messages to the console. We also filtered data by only English language.

Twitter offers two APIs.
One search API that essentially allows us to retrieve tweets based on search terms.
Twitter offers a live streaming API which allows to ingest tweets as they are emitted in the blogosphere.


### Here we are creating a Twitter developer account to get authorize the twitter data.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/7.jpeg)
### On successful account creating we will receive Access token, access secret, consumer key and consumer secret key to authorize the Twitter data.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/8.jpeg)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/9.jpeg)

We connect to a socket where the Twitter messages are streamed in. I would like to emphasis that we are also interested in the timestamp of the Twitter messages, since we will implement window operations on the messages.

In order to count hashtags, we'll tokenize every Twitter message in order to get the hashtags. All the words that do not start with a hashtag are marked as nonTag. Then we add these tags to the dataframe. Finally we perform the following transformations to get the hashtags using window

* We filter out all rows that are nonTag words.
* We group by window and count the hashtags within the window interval. We use a window size of 50 secs and sliding interval of 30 seconds so that we will see the trends at 50 second interval.
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/10.jpeg)
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/1.jpeg)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/2.jpeg)
### Output:
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/3.jpeg)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/4.jpeg)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/PROJECT2/Documentation/5.jpeg)

