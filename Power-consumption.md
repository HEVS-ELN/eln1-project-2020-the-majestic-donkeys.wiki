## Operational strategy
We decided to make two background communication periods  of 30 minutes every days. For each background communication period we'll use an advertising interval of 600 miliseconds. For the rest of the time it will be 9,7 seconds so that the user can connect freely with the application. With those 9,7 seconds the user will need to wait a bit next to the probe for the connection but with this we don't need to add a button on the probe for the free connection. 
The two communication periods will be choose by the user with the application. The user will be obliged to log in once on the application and he will be able to choose at what time he wants to program them.
Measurements will be taken every 5 minutes throughout the day so that the user can have an up-to-date value if he connect manually on the application.

## Consumption
In the microprocessor's datasheet and the Online Power Profiler we found the values for the consumption.

Bluetooth and sleep (Advertising interval = 9.7s)

![cons1](https://user-images.githubusercontent.com/56650282/81906888-4365d880-95c7-11ea-80bd-5bd105346664.PNG)

Bluetooth and sleep (Advertising interval = 600ms)

![cons3](https://user-images.githubusercontent.com/56650282/81906891-43fe6f00-95c7-11ea-968a-a2cede3534ac.PNG)

![](https://i.imgur.com/PwXqK4Y.png)

![](https://i.imgur.com/ucdMVc5.png)

![](https://i.imgur.com/599UzHj.png)

With this information we made an Excel file to calculate the consumption of our probe during a day:

![cons](https://user-images.githubusercontent.com/56650282/81905748-727b4a80-95c5-11ea-8cca-6cb441d8eb3f.PNG)

## Battery
We take the battery CR2025. This is a 3V battery and it has a capacity of 170mAh. We choose this battery due to its autonomy(4.41 years with our probe) and it facilitates routing on altium thanks to its battery holder.

To consume less we also used some ampli op that we can disable during the period in which no measurements are made.




