# IN CLASS PROGRAMMING 3

## To create the matrix multiplication program using map reduce algorithm.

## MatrixMultiplication.java

### Map class
![](https://github.com/alekhyathangallapelly97/BDP/blob/master/ICP-3/Documentation/i1.PNG)

### Reduce class

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/ICP-3/Documentation/i2.PNG)

We have two classes that are the mapper and reduce classes and one main class for the matrix multiplication. 

Suppose we have  matrices as m and n in the mapper phase, each element of both the matrices are divided into key and value pairs so the tuples for m matrix is in the form of (i,j,mij) and n matrix tuples are (j,k,njk). In this phase the key and value pairs are generated in the form of (i,k)(m,j,mij). 

After this it goes to the reducer phase where the pre-processing is done which means the inner product of the first element in the first row and first element in the first column of the second matrix and this goes on and we get A*B matrix and each element in the result matrix is the unit of computation.

## Cmd

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/ICP-3/Documentation/cmd.PNG)

## Output

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/ICP-3/Documentation/O1.PNG)

![](https://github.com/alekhyathangallapelly97/BDP/blob/master/ICP-3/Documentation/o2.PNG)