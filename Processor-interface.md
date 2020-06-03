# Processor interface

## Square signal generator
We use the output of the microprocessor to generate a square wave signal from Vss to Vcc. Then we are going to modify it to have a square signal of 0.2V of amplitude without offset with the ground. Because we need to avoid an offset that could damage the probe. The input voltage must be adapted so that it does not exceed 250mV in order to avoid water eletrolysis which would affect the measured values.

For this we use a voltage divider and a capacitor to center the voltage to ground. A voltage follower must be used so as not to change the measurement of the probe.

![alt text](https://i.imgur.com/8pRkadK.png)

For the capacitor the value of 47nF work well in the simulation. For the voltage divider,we decide R2 = 10k so :
<!-- R_1 = R_2(\frac{Vin}{2*ampFinale}-1) = 65k\Omega  -->
![alt text](http://chart.apis.google.com/chart?cht=tx&chl=R_1%20%3D%20R_2(%5Cfrac%7BVin%7D%7B2*ampFinale%7D-1)%20%3D%2065k%5COmega)

For the op amplifier we use the [MAX9911](https://www.mouser.ch/ProductDetail/Maxim-Integrated/MAX9911EXT%2bT?qs=sGAEpiMZZMtCHixnSjNA6JBSnh8Ewq94ye7DLsDfXnI%3D). It has a shutdown pin. it allows to use only 1nA per channel when the channel is shut. And the consumption when the chip is enabled is max 4uA. The slew rate is 0.1V/us is a little bit low but for our application it fits well.

## Amplifier

For the processor input, we must have a voltage of 0.6V to -0.6V max. So we amplify the signal by a factor of 3 (0.2V to 0.6V).

![](https://i.imgur.com/vqt9zVv.png)

The op amplifier is the [MAX9913](https://www.mouser.ch/ProductDetail/?qs=1eQvB6Dk1vj8CWNHxPLUkw%3D%3D) (like the MAX9911 but with 2 channels)

So for a gain of 3, we have to set R11 = 10k and R12 :

<!-- R_12 = R_11(gain-1) = 20k\Omega  -->
![alt text](http://chart.apis.google.com/chart?cht=tx&chl=R_{12}%20%3D%20R_{11}(gain-1)%20%3D%2020k%5COmega)

## Final schema
So we have a +- 0.2V voltage which feeds the probe as well as 2 amplifiers to have a signal of +-0.6V max at the output (differential analog input of the processor).

![alt text](https://i.imgur.com/8d1iDmb.png)


### C = 47nF
![alt text](https://i.imgur.com/3SiloKV.png)
![alt text](https://i.imgur.com/d17FRvj.png)

In this case, the 47nF capacitor provides an accurate square-wave signal. But the time to stabilize the signal is at least 15ms. This increases the power consumption of the circuit.

### C = 10nF
![alt text](https://i.imgur.com/ZY0IleJ.png)
![alt text](https://i.imgur.com/pAIh4mN.png)

In this case, the 10nF capacitor provides an lower accurate square-wave signal. But the time to stabilize the signal lower (4ms). This decrease the power consumption of the circuit.

In our case we'll use the 10nF capacitor.