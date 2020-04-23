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

![loglogRpr](https://user-images.githubusercontent.com/56650282/80098118-a4703280-856c-11ea-817e-7c6837559c9c.png)

<p align="center">
<strong>Cpr</strong>
</p>

![loglogCpr](https://user-images.githubusercontent.com/56650282/80098034-8276b000-856c-11ea-801d-8549da9c4481.png)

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

There are some little differences between the actual values and the simplified values, but they are insignificant.

## LTSpice simulation

## Measure Result


