# **Lab 4: Two-Dimensional Motion with Air Resistance**

## **Overview**

The goal of this lab is to utilize the Euler method in order to model systems which change over time. Once it is able to describe the way in which a system changes with time, it can then be determined how the system is changing by utilizing tiny time intervals. 

## **Part 1: Projectile Motion**

Utilizing abilities to create a calculate function, you first need to find B2. B2 is simply the product of 1/2 of C * rho * A, where C is the constant, rho is air density, and A is the cross-sectional area of the cannonball. Once you have found rho, you can create 2 calculate functions.

### **Acceleration in the y Direction** 

To create the function for y acceleration, you will need v, vy, m, and B2 calculated in the last step. From this it will return ay. 

``` 
python

def ay(v,vy,m,B2):
  ay = -g-(B2/m)*v*vy
  return ay
```

### **Acceleration in the x Direction** 

To create the function for x acceleration, you will need v, vx, m, and B2 calculated in the last step. From this it will return ax. 

``` 
python

def ax(v,vx,m,B2):
  ax = -(B2/m)*v*vx
  return ax
```

### **Calculate** 

You will need to create a final calculate function, which will tell the function to stop calculating once the cannonball hits the ground. This function will use the parameters: x0, y0, v0x, v0y, dt, B2, and m. This code will look like:

```
python

def calculate(x0,y0,v0x,v0y,dt,B2,m):
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  i = 1
  t = [0]
  while (y[i-1]>=0):

    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)

    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)
    vx.append(vx[i-1] + ax(v,vx[i-1],m,B2)*dt)
    vy.append(vy[i-1] + ay(v,vy[i-1],m,B2)*dt)

    t.append(t[i-1] + dt)
    i = i+1
  return t,x,y,vx,vy
```

### **Plotting Your Results**

Once all of your setup is complete, you can simply graph your results. Below is an example of the y position of the cannonball versus the x position. 

![image](https://github.com/user-attachments/assets/9f38f2ce-44a5-42c3-94af-3bbc2d723832)

This graph shows that the cannonball was launched from an initial height of 100 meters. 

## **Part 2: Exploring Range**

Since you have all of the basics needed to model the motion of this cannonball, you can then explore the range of how what angle the cannon is launched at will effect the trajectory of the cannonball. Utilizing a simple formula, setting v0y = v0*sin(theta) and v0x = v0*cos(theta), you can then model this range of launch angles. 

![image](https://github.com/user-attachments/assets/a8549389-7f4e-4afe-a7e6-8b82bd18324c)

### **Questions**

As you can see, from initial launch, the furthest ranges are from a launch angle of 15 and 30 degrees. Then from an angle of 45 and higher, the range of the projectile decreases. This would imply that, the furthest ranges are 15 and 30 degrees, and then from an angle of 45 and higher, the range of the projectile decreases.

## **Part 3: No Air-Resistance**

What if we tried modeling this same problem, but without air resistance?

### **Plotting without Air**

Setting B2=0, and resetting the calculate function, we can simply model the trajectory of the cannonball. 

![image](https://github.com/user-attachments/assets/7b1c1e78-5a08-405d-b8fd-abbe57b43e0b)

And as it is shown, the cannonball travels much further and higher without air. 