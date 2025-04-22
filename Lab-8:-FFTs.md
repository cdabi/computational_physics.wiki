#**Overview, 8.1**

Fourier transformations are used to find the sum of cosine and sine functions. This lab will dive into how they work and what they are by simply making a wave which sums up 3 seperate cosine functions. From the sum of these three, we will then take the Fourier transformation of this and analyze the resultant. After a basic understanding is established, we will then analyze the number of sunspots emitted using this same method. From the Fourier transformation we will be able to find frequencies and harmonics in which gives instruments the sound that they have. 

#**Lab 8: Part 1**

##**Parts 1 and 2: The Cosine Function**

To start, you will need 3 separate cosine waves with 3 different amplitudes and 3 different phase shifts. Then these three would be plotted on each other, along with the resulting sum of these three waves. This graph would look something like this:

![image](https://github.com/user-attachments/assets/395b05f4-cce0-4374-84a4-ed712ef4e7f4)

From this graph, or the sum of the 3 cosine waves specifically, you can take the Fourier transformation. This can be done using the fft module within numpy, imported as "from numpy.fft import fft". Then you would save the output of the FFT of the sum of the 3 cosine waves, and set frequency. In the code below is an example of this. 

``` python

# save the output into the variable Y

Y = np.fft.rfft(cos1+cos2+cos3)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n= len(tarr)

# calculate the time step between data points
dt = tarr[1]-tarr[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)```

Then a graph is created plotting power versus frequency: 

Figure 1
![image](https://github.com/user-attachments/assets/4f43024c-8f6e-4443-ad0e-4f4eb504372b)

The inverse of this FFT can also be taken using Yinv = np.fft.irfft(Y) and this is also shown below:

Figure 2
![image](https://github.com/user-attachments/assets/d843bdb1-9274-4a2a-96c8-7730038dc92d)

These two graphs show a significant amplitude of >0.1 and they show the phase change that the three different original cosine waves went through. These are shown in the FFT graph (Figure 1) While there are 3 different spikes in the graph, they show the 3 different peaks of the 3 individual cosine waves. 

##**Part 3: Analyzing the Periodicity in Sunspots** 

Now that we know how to use ffts and irffts, we can analyze real world data. In this example, we used sunspots. Once the data is loaded in from a csv using !wget, we graph the sunports versus months since 1749. Then, using the same processes from Part 2, we can graph the period of these sunspots versus their power. 

Figure 3
![image](https://github.com/user-attachments/assets/5ae2115c-9b95-49ba-8efc-b3c105b7cd57)

From this graph, we can estimate the period is around 11 years because of where the graph spikes. 

##**Part 4: Building a Square Wave from Cosine Functions** 

A square wave can be built by adding 50 sine waves together and then graphed. the code and graphs follow:

```python

T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

# try adding 50 sine functions together
sin_values = [a0 * np.sin(np.pi * T + w0) for _ in range(50)]
sumsin = np.sum(sin_values)

# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases
t = np.linspace(0, 10, 1000)
sumsin = np.zeros_like(t)
for i in range(1,100,2):
  # compute a new sine function
  newsine = (a0/i) * np.sin(i*w0*t)
  sumsin += newsine
  plt.plot(t,newsine)
```

Figure 4

![image](https://github.com/user-attachments/assets/6265de21-c7d7-43b1-a573-7b80e87f3c87)

##**Part 5: Analyzing Sound of Musical Instruments**

Given the amplitude of soundwaves from a piano and a trumpet, we take the Fourier transformation of the 2. Taking the fft of these will allow us to find the period of the 2 instruments, letting us find what note they are playing. At their peak, they both were emitting a 525 Hz frequency, thus meaning they were both playing a c5. 

```python

# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(waveforms_piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)

# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(waveforms_trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)
```

Figure 5
![image](https://github.com/user-attachments/assets/f6e2fe5a-fab5-4147-9b54-0876c267ec8d)

Figure 6
![image](https://github.com/user-attachments/assets/b8717065-ec74-499b-a7e1-6db1834586e5)

#**Lab 8: Part 2**

