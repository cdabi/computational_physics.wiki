# **Lab Overview** 

The end goal of this lab is to show how the Euler Method can be used to model systems that change overtime. Once you can describe how a system changes with time, it can be found how the system can change using tiny steps of time. This is the basic idea behind the Euler method. In this lab, the Euler method will be used to show a basic decay over different time steps from a certain starting point. 

## **Background**

Before diving into the lab, an understanding of the basics to the Euler method needs to be understood first. A regular differential equation finds, roughly, the change of one variable in relativity to another. From this, the Taylor expansion can be used to find an approximation of a number, where the larger the sampling is the more accurate the Taylor expansion becomes. Moving along, the main focus of this lab is around the Euler method. As described above, since it is used to find decay, in this lab it will be used to find decay of radioactive substances. It is as follows, the initial sampling decays by means of the rate of change of "e" to the negative time divided by tau (Tau being the half-life of the element). 
 
## **How This Was Used in This Lab**

### **The Basic Definition**

To start in this lab, the function to find the radioactive decay of uranium was needed to proceed. To do this, we first had to describe a function to start, or initialize. This is the starting point, with N0, the initial number of nuclei, tau = decay half-life of the nuclei
tmax = how long to calculate N and time, and dt = the time step to use for advancing the system. This was accomplished witht he following code:

```python

def initialize(N0,tau,tmax,dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```


