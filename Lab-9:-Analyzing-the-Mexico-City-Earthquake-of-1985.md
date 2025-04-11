# **Overview** 

Earthquakes are a phenomenon that occurs way more often than most people think. While most only think of earthquakes when the major ones hit, such as the Mexico City one in 1985, they are more common than that. Regularly, there are tiny ones happening as earth's tectonic plates are constantly shifting both into and apart from each other. One major focal point in studying earthquakes are their resonance in real world applications. The Mexico City earthquake absolutely crumbled buildings that were between 6 and 15 stories, buildings of other sizes were mostly untouched. The goal of this lab is to analyze the 'why' aspect of, well why this happened. 

# **The Lab** 

This lab was designed to analyze the data from the Mexico City Earthquake of 1985, and the seismic waves that were emitted from it. In this lab, utilizing the Fourier transformation, we will find the dominant frequencies in those surface waves. Those frequencies will be compared to the natural frequencies of buildings in order to better understand why the buildings between 6 and 15 stories collapsed. 

## **Part 1, Earthquakes from 1984-1986**

To start, you will simply read in the file using the !wget prompt in python. Then you will read in the file, and save the latitude and longitudes from the data in the file. Using this data saved, simply plot the latitudes against the longitude as such: 

``` python
plt.figure()
plt.scatter(longitude, latitude)
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
```

![image](https://github.com/user-attachments/assets/f58f7873-3ce4-4b7c-a46c-aa1f051a8e0a)


Then, using the magnitude and the quantity of earthquakes, save the data from the file and create a histogram of this data as well. 

![image](https://github.com/user-attachments/assets/a445169e-b726-4728-9d7a-60e8bb5574b3)

## **Part 2, Analyzing the Seismic Waves**

Using !wget aganin, upload the file with the data from the Mexico City earthquake, and read it in using the 'Table.read' function. Then, save the accelerations, velocity, displacement, and time data from the graph, and plot the first three categories against the time. they should look something like this:

```python
accel = mex['accel']
vel = mex['vel']
disp = mex['displ']
time = mex['time']
plt.subplot(3,1,1)
plt.plot(time, accel, label = 'acceleration')
plt.legend()
plt.xlabel('time')
plt.ylabel('acceleration (cm/s^2)')
plt.subplot(3,1,2)
plt.plot(time, vel, label = 'velocity')
plt.xlabel('time')
plt.ylabel('amplitude')
plt.legend()
plt.subplot(3,1,3)
plt.plot(time, disp, label = 'displacement')
plt.legend()
plt.xlabel('time')
plt.ylabel('displacement')
```

![image](https://github.com/user-attachments/assets/82b2541d-cce4-424b-8829-d6ec68eb8c77)

Then, using the fft and rfft function in the numpy module, take the 'np.fft.rfft' of acceleration, velocity, and displacement and graph these as well. Those results should look something like this:

![image](https://github.com/user-attachments/assets/9bf97ea8-0e3d-44f9-8f9b-6b17cd1ee0af)

Then, using Nyquist = N //2+1 and frequency is the fft of acceleration, you can graph what this looks like. 

## **Analyzing**

From the data you have graphed, and analyzed with the acceleration, velocity and displacement of the shock wave from the earthquake, conclusions can be drawn. It was found the most dominant frequency was between 0 and 0.1, with an acceleration on 60000 cm/s^2. This meaning that houses, when inverted, around 6 stories were most likely to be affected by the earthquake. When it comes to the building code of Mexico City, given that it is in an area prone to earthquakes, it should be updated to reflect that. In many earthquake prone areas, the buildings are designed to be resistant against them. Something as simple as cross bracing in a building can do wonders against a building crumbling and falling. 
