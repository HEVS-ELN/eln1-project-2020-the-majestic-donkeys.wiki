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

## Rscope and Cscope adjustment

## LTSpice simulation

## Measure Result


