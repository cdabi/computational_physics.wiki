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
