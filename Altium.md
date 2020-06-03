# Schematic
For the schematic, the main component (the nRF52810 from NordicSemi) has a typical application for our case. We use the  QFN32 with DC/DC regulator setup : 

![](https://i.imgur.com/Sc6NwNV.png)

We don't need the optional part. It's only for the internal LDO and we don't use it.

We add a programming connector for the nRF52810. And some decoupling capacitors for all amplifier . And we connect all the amplifier like explained in the simulation part. We connect the Vout1 and Vout2 signal to the analog inputs. But we had to connect the AGND too. This is used for the analog differential mode. We use 2 outputs, one for the signal generator and the other for the amplifiers enable.

![](https://i.imgur.com/7F05y4G.png)

# PCB
For the PCB, we routed a four layer (2 internal plane, nothing & VCC) of 30mm diameter. But only 3 layer are used because we don't we have a ground plane at the the top layer.

The prog connector is a simple 5 pins header and the probe connector is a simple 2 pins header. Both are non-mounted. The probe cable are solder directly to the holes. And the prog connectore is used only for the initial programming.

The battery on the back is held by a 120591-1 TE Connectivity TH battery holder. The antenna is made of copper (50 Ohm).

## PCB top layout
![](https://i.imgur.com/AMp3Z7P.png)
## 3D preview
![](https://i.imgur.com/ddZPqdC.png)
![](https://i.imgur.com/JgkyIlr.png)
### Sketch of the case
![e3028723-37b2-455d-9ea4-f04f9213e1da](https://user-images.githubusercontent.com/56650282/83669120-528de400-a5d1-11ea-8f0c-147bb551b030.jpg)
