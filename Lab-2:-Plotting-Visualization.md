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