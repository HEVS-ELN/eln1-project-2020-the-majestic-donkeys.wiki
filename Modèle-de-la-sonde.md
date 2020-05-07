## Goal
The goal of this part is to determine the model of the probe so that it can be used later.

## Model
The model of this probe is represented by the diagram below

![image](https://user-images.githubusercontent.com/50163923/77628686-ab455e80-6f48-11ea-98d1-52dd30701579.png)

We can therefore find the transfer function of this system:

<!-- \frac{R_{pr}}{R_{pr}R_1Cs+R_1+R_{pr} -->
<p align="left">
<img hspace="20" src="http://chart.apis.google.com/chart?cht=tx&chs=50&chl=%5Cfrac%7BV_2%7D%7BV_1%7D%3D%5Cfrac%7BR_%7Bpr%7D%7D%7BR_%7Bpr%7DR_1Cs%2BR_1%2BR_%7Bpr%7D">
</p>

Due to the value of A and ![](http://chart.apis.google.com/chart?cht=tx&chl=%5Cvarphi) (Amplitude and phase shift of the transfer fct), we can deduce the values of Rpr and Cpr:

<!-- R_{pr}=\frac{R_1*A\tan(\varphi)}{-\sqrt{1-A^2}-A\tan(\varphi)} -->
<p align="left">
<img hspace="20" src="http://chart.apis.google.com/chart?cht=tx&chs=50&chl=R_{pr}=\frac{R_1*A\tan(\varphi)}{-\sqrt{1-A^2}-A\tan(\varphi)}">
</p>

<!-- C_{pr}=\frac{-\tan(\varphi)*(R_1+R_{pr})}{R_1*R_{pr}*2\pi f} -->
<p align="left">
<img hspace="20" src="http://chart.apis.google.com/chart?cht=tx&chs=50&chl=C_%7Bpr%7D%3D%5Cfrac%7B-%5Ctan(%5Cvarphi)*(R_1%2BR_%7Bpr%7D)%7D%7BR_1*R_%7Bpr%7D*2%5Cpi%20f%7D">
</p>

## Plot Rpr and Cpr
We have plot the values of Rpr and Cpr in a [Matlab file](https://github.com/HEVS-ELN/eln1-project-2020-the-majestic-donkeys/blob/master/MATLAB/PlotRprAndCpr.m) with the two expressions we found previously.
We got these curves:

<p align="center">
<strong>Rpr</strong>
</p>

![RprtotFinale](https://user-images.githubusercontent.com/56650282/80685555-ad5e8800-8ac7-11ea-9fa1-3438bc657411.png)

<p align="center">
<strong>Cpr</strong>
</p>

![CprtotFinale](https://user-images.githubusercontent.com/56650282/80685539-a768a700-8ac7-11ea-82b2-db8ad6c9528d.png)

We can see that the green Cpr curve is noisy above 10kHz. Then we'll use a smaller frequency:

## Rscope and Cscope adjustment
For this part we need to add Rscope and Cscope in the diagramm
![SchemaWithScope](https://user-images.githubusercontent.com/56650282/80102387-f0be7100-8572-11ea-92ad-f408ea2725c1.PNG)

Now we can use the formula for parallel inpedances to find the actual values of Rpr and Cpr.
We put these calculs in the previous Matlab file and made graphs to compare the values.

<p align="center">
<strong>Rpr</strong>
</p>

![RprAndRprtot](https://user-images.githubusercontent.com/56650282/80106881-b658d200-857a-11ea-95dc-1605fd034289.png)

<p align="center">
<strong>Cpr</strong>
</p>

![CprAndCprtot](https://user-images.githubusercontent.com/56650282/80106895-ba84ef80-857a-11ea-81c7-f11156cbb21e.png)

There are some little differences between the actual values and the simplified values, then we'll use the actual values:

<p align="center">
<strong>Rpr</strong>
</p>

![loglogRpr](https://user-images.githubusercontent.com/56650282/80098118-a4703280-856c-11ea-817e-7c6837559c9c.png)

<p align="center">
<strong>Cpr</strong>
</p>

![loglogCpr](https://user-images.githubusercontent.com/56650282/80098034-8276b000-856c-11ea-801d-8549da9c4481.png)

## LTSpice simulation
For the simulation, we simulate the model with a square signal of -0.2V to 0.2V. We copy the model 5 times to view all cases.

![eln_1](https://user-images.githubusercontent.com/50163923/80591091-5dc38200-8a1d-11ea-88ef-5d631e89ae5c.PNG)

With matlab we can extract the values of all the resistors and capacitors (in relation to the entry frequence and the R1 value). Like this :

```
.params freq=5.011872e+03 R1=1.000000e+03 Rpr0=4.589478e+04 Rpr1=1.592863e+03  Rpr2=7.065933e+02  Rpr3=4.238603e+02  Rpr4=5.656294e+01  Cpr0=7.259148e-10  Cpr1=1.223036e-08 Cpr2=1.714436e-08  Cpr3=3.991084e-08 Cpr4=1.749944e-07
```

### Simulation with freq = 2kHz and R1 = 1kOhms :

![eln_3](https://user-images.githubusercontent.com/50163923/80592101-2b1a8900-8a1f-11ea-97e8-070ff5a9807d.PNG)

In this case, the simulation was very good. But we measure this case in the real life and this failed (see the next part). So we test another case.
### Simulation with freq = 5kHz and R1 = 1kOhms :

![eln_2](https://user-images.githubusercontent.com/50163923/80591087-5bf9be80-8a1d-11ea-868f-1a57ff921f5c.PNG)

In this case, the simulation was very good too. 

## Measure Result
In relation to the tests made on LTSpice we have made a first request for measures with 
<strong>R1 = 1kΩ and f = 2kHz</strong>
![Mesures1](https://user-images.githubusercontent.com/56650282/80591987-f1e21900-8a1e-11ea-8d31-06e82f34dc3d.png)
![Mesures1_1](https://user-images.githubusercontent.com/56650282/80591985-f0b0ec00-8a1e-11ea-8c05-1a42d6a2b6ff.png)
We can see that the three curves with the biggest magnitude are very close. Then we decided to make another measure request for the values <strong>R1 = 1kΩ and f = 5kHz</strong>.
![test2](https://user-images.githubusercontent.com/56650282/81171722-2d3f9300-8f9d-11ea-8cbb-6a413b73aab0.png)
with those measures we have the same problem that we had at the first request. As a result, we discovered that the problem was due to a miscalculation for Rpr values. For each of the resistor calculations we used the new value of R1 and not the one used for the basic calculations. 
Then we made a third and last test with the values <strong>R1 = 1kΩ and f = 5kHz</strong>.
![Test3](https://user-images.githubusercontent.com/56650282/81262547-56643000-903e-11ea-8954-71cd2c55ff69.png)
We can see that those measures are good and we can use those values for R1 and f.

In the Datasheet of the uC we find that the AD converter work at a maximum frequency of 200000 samples per second. The conversions are done on 2 channels then our maximum frequency is 100000 samples per second. With the 5kHz frequency we can choose 50000 samples per second to make 10 measures on the signal during one period.

![Test3_2](https://user-images.githubusercontent.com/56650282/81262550-57955d00-903e-11ea-8e71-c59d423f3c26.png)



