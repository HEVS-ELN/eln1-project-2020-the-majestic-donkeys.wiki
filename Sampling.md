In the Datasheet of the uC we find that the AD converter work at a maximum frequency of 200000 samples per second. The conversions are done on 2 channels then our maximum frequency is 100000 samples per second. With the 5kHz frequency we can choose 50000 samples per second to make 10 measures on the signal during one period.

So we're going to generate a 5kHz square wave signal using a timer.

![Test3_2](https://user-images.githubusercontent.com/56650282/81262550-57955d00-903e-11ea-8e71-c59d423f3c26.png)


With input voltage v1 and output voltage v2 (v1 and v2 have a factor 3 due to the amplis op)

|Humidity|Voltage|
|---|---|
|1|         0 < v2 < 0.15 * v1|
|2| 0.15 * v1 < v2 < 0.4 * v1|
|3|  0.4 * v1 < v2 < 0.65 * v1|
|4| 0.65 * v1 < v2 < 0.8 * v1|
|5|  0.8 * v1 < v2 < v1|

