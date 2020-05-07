# Voltage reference
https://www.mouser.ch/ProductDetail/Renesas-Intersil/ISL21080CIH315Z-TK?qs=sGAEpiMZZMuBck1X%252B7j9fFwPbcia6Fx8y2%252BaTW9SK8Y=

//TODO
Mettre en évidence le tableau pour montrer que le composant est bien pour notre cas (courant,...)

ISL21080CIH315Z-TK


For the project we need a tension -1.5V to +1.5V but we have a battery 0V to 3V, so we must use  voltage reference.
![voltageRef](https://user-images.githubusercontent.com/56650282/81292881-af4abd00-906c-11ea-8cf0-82322bd95742.png)
In this diagramm the bloc "MAGIC" is our voltge reference. It will generate a 1.5V voltage that we'll use as an analog ground. then the input will be 1.5V and the ground will be -1.5V.


As current flows in and out of the component we need sinking and sourcing current.

In our case we use an [ISL21080CIH315Z-TK](https://www.mouser.ch/ProductDetail/Renesas-Intersil/ISL21080CIH315Z-TK?qs=sGAEpiMZZMuBck1X%252B7j9fFwPbcia6Fx8y2%252BaTW9SK8Y=) as voltage reference.This component generate  It consumes between 0.31 and 1.5 μA. It has between 0 and 7mA sourcing current and between 0 and -7mA sinking current wich is enough for our circuit.

