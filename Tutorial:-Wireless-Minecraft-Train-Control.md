# Tutorial: Wireless Minecraft Train Control, and it's Radio

Wireless Minecraft Train Control is more complicated than standard MTC, but it allows for wireless data communication, self driving trains, and less cables. So come learn how to use it, right here..

## Requirements

ComputerCraft. You can get the latest 1.7.10 version [here.](https://minecraft.curseforge.com/projects/computercraft/files/2269339)

A little bit more time, this is a little bit more complicated than normal MTC, however most things are similar.

![](https://i.imgur.com/SgCWUqz.png)

A way to parse JSON in ComputerCraft: For transmitting from the train to the computer, it uses JSON. There isn't any native support for it, however with APIs it is possible. Here is a good parser: [JSON API v2.0.1 for ComputerCraft](http://www.computercraft.info/forums2/index.php?/topic/5854-json-api-v201-for-computercraft/)

## Try to connect to the server
The first part of Wireless MTC is making the train say to the server, "Hi! I am in the W-MTC area, so give me the speed limit data or somebody gets hurt." 

I mean..not really that, but without the hurt part. Haha, right? Anyway, to do this, we need a MTC Status Transmitter, and a W-MTC wireless radio. 

First, we set up the status transmitter by placing a computer next to it, setting the MTC Type to 2 for W-MTC, the status to 1 to turn it on, and the server UUID to know who to talk to. But first, we need to get the UUID of the radio! Place a radio somewhere you want the central control center, then type in `lua`. 

![](https://i.imgur.com/EYZje8f.png)

Now when it is placed, it does not have a UUID, so we need to make one by running a command. It is, `peripheral.find("wirelessMTCRadio").activate()`. `peripheral.find` finds a peripheral by a name, for example, `disk_drive.` After that in the parentheses and quotation mark (`wirelessMTCRadio`) is the name of what you want, then we end it off with a quotation mark and an end parentheses at the end. Finally, at the end is `.activate()`, which activates it, generating a UUID. If it returns true, that means everything went well. Now, do `perihperal.find("wirelessMTCRadio").getSelfUUID()` to get your very own, radio UUID. 

![](https://i.imgur.com/oEKRAaJ.png)

Don't worry if it's too long, it's printed into your game's log so you can copy paste it and not have to type the whole thing in.

Now we have the UUID, so let's set up the status transmitter by:

```lua
local mtcTransmitter = peripheral.find("info_transmitter_mtc") -- Finds a status transmitter attached to the computer
local mtcStatus = 1 -- The status we want to transmit to the train
local mtcType = 2 -- The MTC type we want to send to the train
local uuid = "e898ea81-0ad7-4926-9a5a-feddf083bd9d" -- The unique ID that is the server
mtcTransmitter.setMTCType(1) -- Sets the MTC Status
mtcTransmitter.setMTCType(2) -- Sets the MTC Type
mtcTransmitter.setServerUUID(uuid) -- Sets the UUID for the train when it passes over
mtcTransmitter.activate() -- Actives the status transmitter
```

Now once this is done, once a train goes over the sensor, the train sends a message to the server, telling it that it wants to start a connection.

## Getting messages from trains

Now that's done, we can write a little program to get the messages from the trains. So, create a new file with `edit <filename>`, (or startup if you want to do it when it starts up).

First we need to find the radio that's connected, so we use `peripheral.find("wirelessMTCRadio")` to find a radio that's connected.

```lua
local radio = peripheral.find("wirelessMTCRadio")
-