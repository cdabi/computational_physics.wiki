# **Lab Overview** 

The end goal of this lab is to show how the Euler Method can be used to model systems that change overtime. Once you can describe how a system changes with time, it can be found how the system can change using tiny steps of time. This is the basic idea behind the Euler method. In this lab, the Euler method will be used to show a basic decay over different time steps from a certain starting point. 

## **Background**

Before diving into the lab, an understanding of the basics to the Euler method needs to be understood first. A regular differential equation finds, roughly, the change of one variable in relativity to another. From this, the Taylor expansion can be used to find an approximation of a number, where the larger the sampling is the more accurate the Taylor expansion becomes. Moving along, the main focus of this lab is around the Euler method. As described above, since it is used to find decay, in this lab it will be used to find decay of radioactive substances. It is as follows, the initial sampling decays by means of the rate of change of "e" to the negative time divided by tau (Tau being the half-life of the element). 
 
## **How This Was Used in Lab: Euler Method**

### **The Basic Definition**

To start in this lab, the function to find the radioactive decay of uranium was needed to proceed. To do this, we first had to describe a function to start, or initialize. This is the starting point, with N0, the initial number of nuclei, tau = decay half-life of the nuclei
tmax = how long to calculate N and time, and dt = the time step to use for advancing the system. This was accomplished with the following code:

```python

def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```

Next, a function to find the Euler calculation was needed. This function would find the decay of the initial number of nuclei over a set time. This includes the variables, t the time array, n_nuclei the array containing the number of surviving nuclei at each time step, dt from the previous code and tau also from the previous code. This function is as follows: 

```python

def calculate(t,n_nuclei,dt,tau):
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t,n_nuclei
```

### **Used in an Example Situation**

Utilizing this code seems daunting but it simply isn't. Say you start with a sample of 100 nuclei with a decay half-life of 1 second. When using a time-step of 0.05s and a max time array of 5 seconds, these can simply be inputted as the following:

```python

# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05
```

Then once the assigned value of these basic variables are established, you can then use the initialize and calculate functions created before to find the number of nuclei left in each 0.05 time step

```python

# call initialize function
t, n_nuclei = initialize(N0,tau,tmax,dt)

# call your calculate function
calculate(t,n_nuclei,dt,tau)
```

Once these values are calculated and shown, you can then plot them to visualize this data. In conjunction with the data you plot, the analytical expression can also be plotted to show the decay line of the hard formula itself as well.

```python

# plot the number of nuclei versus time using black squares
plt.plot(t,n_nuclei,"ks")

# plot the analytic solution using a solid black line
plt.plot(t,N0*np.exp(-t/tau),"k")
plt.xlabel("Time(s)")
plt.ylabel("Number of Nuclei")
plt.title("Number of Nuclei vs Time")
```

And the graph of this looks like:
![image](https://github.com/user-attachments/assets/8d9c333e-d3f3-45a4-928c-464670ebc241)

### **Showing How Timesteps can Affect the Accuracy of the Euler Approximation**

Now just to play around with the time steps, it can show how accurate a higher and/or lower timestep value can affect your data. Using three timestep values, of 0.5s, 0.2 and the original 0.05s, create 3 values for each of these that can be called later. This is done by utilizing your calculate and initialize functions, but just replace the "dt" in each with the new time step value you want. Set this equal to tp'insert timestep' and np'insert timestep'. Then when this is plotted along side of the analytical formula, it shows how the larger the timestpe is, the less accurate it becomes. 

```python

# code to plot the 3 different results
plt.plot(tp05,np05,"ks")
plt.plot(tp2,np2,"bs")
plt.plot(tp5,np5,"rs")
# code to plot the analytic solution
plt.plot(t,N0*np.exp(-t/tau),"g")
# include a legend
plt.legend(["dt=0.05","dt=0.2","dt=0.5","analytic"])
# label your axes
plt.xlabel("Time(s)")
plt.ylabel("Number of Nuclei")
# add a title
plt.title("Number of Nuclei vs Time")
```
![image](https://github.com/user-attachments/assets/5d7d0de5-7012-48e8-8308-9024da2dca0a)

## **Euler Method for Cyclist with Air Resistance** 