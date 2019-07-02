# Minecraft Train Control
Minecraft Train Control (MTC) is a system designed to prevent overspeeding using blocks that transmit speed information, where to stop ahead, as well as station stops. It can also be used for automation of trains.

At the moment, it is designed to be an addition to a signaling system; you will still have to do the back end. Also, ComputerCraft is required. In the future these will no longer be the case.

## Requirements

ComputerCraft. You can get the latest 1.7.10 version [here.](https://minecraft.curseforge.com/projects/computercraft/files/2269339)

Basic Lua Skills: You can learn how to do it [here](http://www.computercraft.info/wiki/Tutorials).

## Operation
![](https://i.imgur.com/TclBssp.png) 

_This shows most of the possible indications that you can get while using MTC._

When MTC is started, a speed limit will be set from the Speed Transmitter block, or wirelessly from a radio. There is also a "Next Speed Limit", which allows drivers to know what the next speed limit will be. If the coordinates for where it will be is defined, there will also be displayed the distance to that new speed limit. If the distance to the next speed limit goes under the current speed limit, the speed limit will go down, following the distance to the next one, until it reaches the next speed limit, creating a braking curve. 

The system can also allow stop points, for example a red signal or a mis-switched switch. The operation is similar to the next speed limit; the speed limit goes down if the distance to the stop point reaches it. It goes down until 10km/h, which is the highest speed the driver can go until it is changed by a speed update. 

Station stops are like regular stops, except that they don't make the speed limit change and is used for automation with Wireless MTC (W-MTC).



