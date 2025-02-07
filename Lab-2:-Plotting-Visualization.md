# **Lab Overview**

In this lab, we are introduced to basic plots. However these basic plots will be the basis of all the plots that will be used throughout this course. The purpose of introducing them in simple ways is to allow you to learn how the root functions work, and why certain commands carry-out the processes that they do. These basic plots will allow us to visualize a multitude of information and see different aspects of data sets. All of these plots will be used using 'matplot', a built in software to Google's Colaboratory. 

## **Getting Started**

To execute most functions in python, numpy will be used. Regarding anything plotting related, matplot will be used. Before starting any notebook, it is highly recommended to import any of the libraries you will use. This eliminates any worry later on about importing again. See the example below of how importing libraries work. 
``` python

import numpy as np                                        #imports the numpy library
from matplotlib import pyplot as plt                      #imports the pyplot function from the matplot library
from astropy.table import Table                           #imports Table from the astropy library

from matplotlib import image                              #imports the ability to load images in python from the matplot library
```

## **Basic Functions Review**

It's always a good idea to know how basic functions work. Such as the '%' symbols showing the remainder of a division problem (ex: (9%2 = 1). But it is an even better idea to create basic functions that can do more complex things! Below is an example of creating a function that can return statements about any number you can think of input. 
```python
def oddeven(n):                             #Creates the function's name (can be called at anytime now)   
  if type(n) != int:                        #Saying to enter a number for 'n' when calling the function as oddeven(n)
    print('please enter an integer')        #If an integer is number entered for n, it will tell you to input a number
  elif n%2 == 0:                            #The python math way of saying "if there is no remainder in this division, it is an even integer"
    print("even steven")                    #Will say that the number inputted is even
  else:
    print("that's odd...")                  #If the number inputted, when divided by 2, has a remainder, this means it is odd and will say so
```
