# Schematic
For the schematic, the main component (the nRF52810 from NordicSemi) has a typical application for our case. We use the  QFN32 with DC/DC regulator setup : 

![](https://i.imgur.com/Sc6NwNV.png)

We don't need the optional part. It's only for the internal LDO and we don't use it.

We add a programming connector for the nRF52810. And some decoupling capacitors for all amplifier . And we connect all the amplifier like explained in the simulation part. We connect the Vout1 and Vout2 signal to the analog inputs. But we had to connect the AGND too. This is used for the analog differential mode. We use 2 outputs, one for the signal generator and the other for the amplifiers enable.

![](https://i.imgur.com/7F05y4G.png)

# PCB

![](https://i.imgur.com/7F05y4G.png)