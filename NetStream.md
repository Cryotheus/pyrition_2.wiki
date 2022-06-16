# NetStream Module
Pyrition has a module for asynchronously transmitting data between the client and server.

# PyritionStream Object
Provides many methods to write data to a string. This includes methods like `WriteBit`, `WriteBool`, and `WriteUInt` which write less than a bit. With the exception of Floats, data is stored in big-endian and integer signs are their own bit (this may be changed in the future). This object's methods are similar to the built-in [File](https://wiki.facepunch.com/gmod/file_class) object.

# NetSreamModel Module
Replacement for the NetSyncModel module. Provides easy registration and creation of PyritionStream objects. This module was made to replace the original NetSyncModel module which sported asynchronous read, write, and transmission. Although asynchronous read and write is more perfomant, it greatly increased code complexity and error lethality. 

# PyritionStream Methods
| Method | Arguments | Returns | Description
| :---: | --- | --- | :---
| Dump | `bool:zeros` | | Calls `WriteEndBits` and dumps the `Data` field to disk. If you want to have the binary data written out as `1` and `0` characters, pass `true` to the arguments.
| NetRead | `Player:ply` | `bool:complete` | **INTERNAL** calls the `net` library read functions to build the `Data` field.
| NetWrite | `number:length` | `bool:complete` `number:written` | **INTERNAL** calls the `net` library write functions and adjusts the `BytesSent` field (unless this call completes the writing)