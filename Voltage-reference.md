# Voltage reference
For the project we need a tension -1.5V to +1.5V but we have a battery 0V to 3V, so we must use  voltage reference.
![voltageRef](https://user-images.githubusercontent.com/56650282/81292881-af4abd00-906c-11ea-8cf0-82322bd95742.png)
In this diagramm the bloc "MAGIC" is our voltage reference. It will generate a 1.5V voltage that we'll use as an analog ground. then the input will be 1.5V and the ground will be -1.5V.


As current flows in and out of the component we need sinking and sourcing current.

In our case we use an [ISL21080CIH315Z-TK](https://www.mouser.ch/ProductDetail/Renesas-Intersil/ISL21080CIH315Z-TK?qs=sGAEpiMZZMuBck1X%252B7j9fFwPbcia6Fx8y2%252BaTW9SK8Y=) as voltage reference.This component generate  It consumes between 0.31 and 1.5 μA. It has between 0 and 7mA sourcing current and between 0 and -7mA sinking current wich is enough for our circuit.
![SinkSourc](https://user-images.githubusercontent.com/56650282/81302682-f475eb80-907a-11ea-866d-c2fb081152d8.PNG)
## Application
In the [datasheet](https://www.mouser.ch/datasheet/2/698/isl21080-1528852.pdf) we can find different types of application for the component. The following application is the closest to our circuit : 

![TypicallApplication](https://user-images.githubusercontent.com/56650282/81474203-1a7ac780-9204-11ea-83b1-b63aada40050.PNG)

Then we'll need to add some capacitor in our circuit like in this diagramm.
