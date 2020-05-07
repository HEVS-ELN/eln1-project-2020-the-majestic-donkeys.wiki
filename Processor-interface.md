# Processor interface

## Square signal generator
We use the output of the microprocessor to generate a square wave signal from Vdd to Vcc. Then we are going to modify it to have a square signal of 0.2V of amplitude without offset with the ground. Because we need to avoid an offset that could damage the probe.

For this we use a voltage divider and a capacitor to center the voltage to ground. A voltage follower must be used so as not to change the measurement of the probe.

![alt text](https://i.imgur.com/8pRkadK.png)

For the capacitor the value of 47nF work well in the simulation. For the voltage divider,we decide R2 = 10k so :
<!-- R_1 = R_2(\frac{Vin}{2*ampFinale}-1) = 65k\Omega  -->
![alt text](http://chart.apis.google.com/chart?cht=tx&chl=R_1%20%3D%20R_2(%5Cfrac%7BVin%7D%7B2*ampFinale%7D-1)%20%3D%2065k%5COmega)

