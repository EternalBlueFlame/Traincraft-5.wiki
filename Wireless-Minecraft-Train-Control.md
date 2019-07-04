# Wireless Minecraft Train Control

Wireless Minecraft Train Control (or W-MTC for short) is like it's standard MTC counterpart, only that information is transmitted wirelessly from a computer. It has the same features as MTC, as well as some added features. 

## Requirements

ComputerCraft. You can get the latest 1.7.10 version [here.](https://minecraft.curseforge.com/projects/computercraft/files/2269339)

Basic Lua Skills: You can learn how to do it [here](http://www.computercraft.info/wiki/Tutorials).

A way to parse JSON in ComputerCraft: For transmitting from the train to the computer, it uses JSON. There isn't any native support for it, however with APIs it is possible. Here is a good parser: [JSON API v2.0.1 for ComputerCraft](http://www.computercraft.info/forums2/index.php?/topic/5854-json-api-v201-for-computercraft/)
## Operation

The system uses a UUID system for transmitting between trains. First, the train goes over a block that sends the server UUID to the train. It will first send an `attemptconnection` request to the server, as well as it's train level, and ID.

```json
{"funct":"attemptconnection","trainType":"1"}
```
_The connection request to the server in JSON._

```lua
[top, qgfe1, 47ba5d8c-a9af-420d-8dfc-2021d0833363, {"funct":"attemptconnection","trainType":"1"}, 0]
```
_An example connection request in it's CC event form. (in order: side, trainid, thisuuid, message, system) (system not used)_
## Implementation
To use the system, ComputerCraft must be installed, or else the blocks won't show up in the creative menu or can't be crafted.

Just like