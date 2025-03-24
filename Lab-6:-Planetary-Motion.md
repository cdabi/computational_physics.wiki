## **Overview**

In this lab, our goal is to model the motion of a planet orbiting a star. This will start by modeling the earth's motion around the sun, which can then be applied to other two body systems. In this lab, assuming the sun is in a fixed position, and the earth revolves around it, using 1 AU as the distance between the two you will model this motion using python. 

## **Functions Needed**

To start, you will create 4 functions to execute the positions needed, and then combine all 4 into one smaller function. By now, you should confidently be able to write an initialize function. This time you will need input parameters of x0, y0, v0x, v0y, tmax, and dt. This will create a time, xpos, ypos, xvel, and yvel arrays. Then you will need to create a distance function. With an input of x and y position, it should calculate the distance between the earth and the sun (r=sqrt(x**2 + y**2)) and return the r value. 

```
python

def distance(x0,y0):
  r = np.sqrt(x0**2 + y0**2)
  return r
```

Next, you will need a calculate function which will fill the empty arrays from initialize. This code is as follows. 

```
python

def calculate(tarr,xarr,yarr,vxarr,vyarr,dt, cromer = True):
  for i in range(1,len(tarr)):
    r = distance(xarr[i-1],yarr[i-1])
    vxarr[i] = vxarr[i-1] + -(4*np.pi**2*xarr[i-1])/(r**3)*dt
    vyarr[i] = vyarr[i-1] + -(4*np.pi**2*yarr[i-1])/(r**3)*dt
    tarr[i] = tarr[i-1] + dt
    if cromer == True:
      xarr[i] = xarr[i-1] + vxarr[i]*dt
      yarr[i] = yarr[i-1] + vyarr[i]*dt
    elif cromer == False:
      xarr[i] = xarr[i-1] + vxarr[i-1]*dt
      yarr[i] = yarr[i-1] + vyarr[i-1]*dt
  return tarr, xarr, yarr, vxarr, vyarr
```

The final function you will need to make is the make_plots function, which will just create your plots for you. This function should plot x and y position versus time, time versus distance, x versus y position, and xvel and yvel versus time. 

## **The Main Function**

Your main function should call your initialize, calculate, and make_plots function in one sweep. With input parameters of x0, y0, v0x, v0y, tmax, dt, and optionally cromer = true, it should return tarr, xarr, yarr, vxarr, and vyarr, along with your 3 plots. The code should look something like this:

```
python

def main(x0,y0,v0x,v0y,tmax,dt,cromer = True):
  tarr,xarr,yarr,vxarr,vyarr = initialize(x0,y0,v0x,v0y,tmax,dt)
  tarr,xarr,yarr,vxarr,vyarr = calculate(tarr,xarr,yarr,vxarr,vyarr,dt, cromer = cromer)
  make_plots(tarr,xarr,yarr,vxarr,vyarr)
  return tarr,xarr,yarr,vxarr,vyarr

```

And this code should return the following graphs:

![image](https://github.com/user-attachments/assets/66b7b401-484b-4ca7-98df-9b297e3ef4ce)


## **Euler versus Euler-Cromer Method**

