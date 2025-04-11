# ** Overview ** 

Earthquakes are a phenomenon that occurs way more often than most people think. While most only think of earthquakes when the major ones hit, such as the Mexico City one in 1985, they are more common than that. Regularly, there are tiny ones happening as earth's tectonic plates are constantly shifting both into and apart from each other. One major focal point in studying earthquakes are their resonance in real world applications. The Mexico City earthquake absolutely crumbled buildings that were between 6 and 15 stories, everything else was mostly untouched. The goal of this lab is to analyze the 'why' aspect of, well why this happened. 

# ** The Lab ** 

This lab was designed to analyze the data from the Mexico City Earthquake of 1985, and the seismic waves that were emitted from it. In this lab, utilizing the Fourier transformation, we will find the dominant frequencies in those surface waves. Those frequencies will be compared to the natural frequencies of buildings in order to better understand why the buildings between 6 and 15 stories collapsed. 

## ** Part 1, Earthquakes from 1984-1986 **

To start, you will simply read in the file using the !wget prompt in python. Then you will read in the file, and save the latitude and longitudes from the data in the file. Using this data saved, simply plot the latitudes against the longitude as such: 

``` 
python
plt.figure()
plt.scatter(longitude, latitude)
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
```

![image](https://github.com/user-attachments/assets/f58f7873-3ce4-4b7c-a46c-aa1f051a8e0a)


Then, using the magnitude and the quantity of earthquakes, save the data from the file and create a histogram of this data as well. 

![image](https://github.com/user-attachments/assets/a445169e-b726-4728-9d7a-60e8bb5574b3)

## ** Part 2, Analyzing the Seismic Waves **