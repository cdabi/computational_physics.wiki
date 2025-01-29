# **Lab Goals:**

A simple python review that allows you to properly utilize the coding language to fully understand the basics. In this lab you will review:
- python syntax
- markdown
- formatted printing
- loops
- conditionals
- functions
- basic plotting

## **What Was Done**

First, very basic codes were brought to jog the memory. Fill in a simple variable, and create a print statement that includes a statement and your variable. The code below shows this simple intro. 
``` python

myage = 20 
print("My age is",myage)
```
From this simple memory jog, there were functions being involved that utilized a variety of different methods. From functions, we went over loops, lists, conditionals, plotting, and other basic things that are needed to be successful for using python for complex situations. 

### **Functions**

To build a basic function, we first utilized information from a dataset. In this case, we were using "math" in python. Simple variables were called from math, to solve equations as such:
``` python

from math import pi,cos
angle = pi/4.0
print(cos(angle))
```

From this simple understanding of how operants work in an equation, more complex situations and equations were introduced. Such as the following, which creates the function feet2miles, by calling 'def'. This function allows you to accurately convert feet into miles by being able to call in the function 'feet2miles', and simply inputting how many feet you need to convert. An example follows:
``` python
def feet2miles(feet):
  miles = feet/5280
  return miles

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```
### **Loops and Lists**

From creating basic lists, such as 'list = [a,b,c,d]', we then were able to start implementing loops. In this example, the list fib contained a set of random numbers. I chose 21 as the point in which there would be 2 answers outputted: numbers over 21 and numbers under 21. This was accomplished with a basic "if/else" statement, and a "for" statement also containing an "if/else" statement. In the for statement, it sets a range up to the highest number in the list 'fib'.

```python
fib = [1,2,3,5,8,13,21,34,55,84]

# Loop over this list and print out the entries 2 ways:
# * Just iterating over each entry in the list
# * Using "range" and referencing the entries by index

if i in fib >= 21:
  print("yay")
else:
  print("boo")

for i in range (len(fib)):
  print(fib[i])
  if fib[i] >= 21:
    print("yay")
  else:
    print("boo")
```

### **Plotting**

Starting by importing the library 'matplot' just to be able to plot, the code then was introduced for what to plot. A problem was given in the description about a ball being thrown up from a 50 m tall cliff, and then falling to 0m. Through hand problem solving, equations were found to find velocity, acceleration, and height of as ball; all in relation to the time period it took for the ball to fall to 0m (the ground). These 3 relations were then plotted using python. This combined the use of a basic operant and function, and created a list for the variable time. 

Below is code and example for the height versus time plot. 
```python
import matplotlib.pyplot as plt

time= np.linspace(0,5.07,100)
y= 50+15*time-4.9*time**2
plt.figure()

plt.title("Height vs Time")
plt.xlabel("Time (s)")
plt.ylabel("Height (m)")
plt.plot(time,y)
plt.show()
```

![image](https://github.com/user-attachments/assets/f1f21982-6763-4054-8725-46116b7f5ab8)

