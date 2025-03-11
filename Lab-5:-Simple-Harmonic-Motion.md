# **Lab Overview**

In this lab, you will go through 3 parts of simple harmonic motion. First you will start with visualizing a set of data provided and determining an analytical solution. Then, you will use that and model the motion utilizing the Euler method, which will be compared against the analytic solution. Finally, the motion will be then modeled again but this time with the Euler-Cromer method. 

## **Part 1: Visualize Data and Plot Solution for Simple Harmonic Oscillator**

After importing the necessary modules needed, and then using !wget importing the data table given to you, you will take this and visualize how this SHM model works. This is done as simply as graphing the "Time(s)" column against the "Position(m)" column. After you have this done, you will then find the analytic solution and plot this against the data itself.In finding the analytical solution, you will have to play around with what the value of your phase constant will be. When guessed correctly, the outcome will look something along the lines of:

```python 

plt.scatter(time,position, color = 'b')
plt.plot(time,analyticpos, color = 'c')
plt.xlabel('Time(s)')
plt.ylabel('Position(m)')
plt.title('Position vs Time')
```
![image](https://github.com/user-attachments/assets/69b99837-cf28-42e0-a660-15b1d9f5d9c5)

The blue dots are the data points itself, and the cyan line is the analytical solution graphed against it. 

## **Part 2: Model Motion with Euler Model**

Now that we have the basis down for the graph of the model, we can apply the Euler model. You will create a formula to find acceleration, an initialize function to create empty t, x, and v tables. After that, you will create a calculate function which will use the Euler model to create a graph that is similar to the graph of your initial data. When this is done, use the same code in the main program from part 1, change the inputs that need to be changed. Your graph should look something like this:

![image](https://github.com/user-attachments/assets/4a244cea-8230-4b29-a67a-8a3e123df616)

As shown in this graph, it can be shown that the Euler overlay starts out perfectly overlaid and then increasingly grows in amplitude per period.  

## **Part 3: Model Motion with Euler-Cromer Method**

In this last part, it may seem almost identical to part 2 with creating an initialize function and a calculate function. However, the difference is in the Euler-Cromer method, we will omit the V[i-1] for just V[i] when finding xi. The code follows below.

``` python

def euler_cromer_calculate(t,x,v,k,m,dt):
   for i in range(1,len(t)):
     t[i] = t[i-1] + dt    
     v[i] = v[i-1] + acceleration(k,m,x[i-1])*dt
     x[i] = x[i-1] + v[i]*dt
     return t, x, v
```



