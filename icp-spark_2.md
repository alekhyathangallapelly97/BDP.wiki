# Big Data Programming ICP2 for Spark

## In Class Programming 2 for Spark

### Objective:

1.K-Means Clustering Algorithm
2.Create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark.
3.Implement Depth First Search in Graph in Apache Spark.
Tools Used:
Intellij IDE using the scala plugin

Algorithm:

## K-Means Clustering Algorithm
In k-NN classification, the output is a class membership. An object is classified by a plurality vote of its neighbors, with the object being assigned to the class most common among its k nearest neighbors (k is a positive integer, typically small). If k = 1, then the object is simply assigned to the class of that single nearest neighbor.
In k-NN regression, the output is the property value for the object. This value is the average of the values of k nearest neighbors.

### code snippet

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/1.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/2.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/3.JPG)
### output


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/4.JPG)

## Merge Sort Algorithm:
Merge Sort is Divide and Conquer method which divides the input array in two halves where it calls for the two halves. Then it merges sorted halves. The merge function is used for merging two halves and merge(arr, l, m, r) is key process which assumes that arr[l..m] and arr[m+1..r] are sorted and merges sorted sub-arrays into one. In this two functions are used for the sorting which are merge and mergesort. merge is used for merging several number of splitted array where mergesort is to sort array by splitting upon the mid-value.

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/7.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/8.JPG)


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/9.JPG)

Here array is given as input that is,

arr = Array( 5,71,2,667,325,50)

This array is sent to mergesort() where the mid value is found out by dividing the first and last value by 2. divison function is called and then the merge is also called where the lengths of each sub arrays are found in which left and right arrays are created temporarily. Loading and comparison on these two arrays are done. Here the elements which is less than the other one in another array that is put in the merged array. Below depicts the output for the following code.


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/10.JPG)

## Depth First Search Algorithm:
The depth first search is the algorithm for traversing tree and it starts with the tree root and the goes to all the neighboring nodes at the present depth to moving on to the nodes in the next level. In this method the visited node is marked so we do not come back to the visited node. In this code configurations are done and spark context is set.

###  Code Snippets:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/5.JPG)
In this code the graph is given in the form of the lists which are the sequence of elements which are implemented in the form of linked list and DFS function defined with several parameters. Then DFS function have the elements of list and also visited list which contains the vertices already visited. then, the graph is passed to flatmap and filternot function unfilters all the visited nodes. Here if the neighbors are found empty then it is visited or they are set to be visited. Below is the output for the following code.

### output:


![](https://github.com/alekhyathangallapelly97/BDP/blob/master/icp_spark%202/documentation/6.JPG)



