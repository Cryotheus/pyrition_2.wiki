The module for asynchronously transmitting data between the client and server.

# NetSreamModel Module
Replacement for the NetSyncModel module. Provides easy registration and creation of PyritionStream objects. This module was made to replace the original NetSyncModel module which sported asynchronous read, write, and transmission. Although asynchronous read and write is more perfomant, it greatly increased code complexity and error lethality. 

# PyritionStream Object
Provides many methods to write data to a string. This includes methods like `WriteBit`, `WriteBool`, and `WriteUInt` which write less than a bit. With the exception of Floats, data is stored in big-endian and integer signs are their own bit (this may be changed in the future). This object's methods are similar to the built-in [File](https://wiki.facepunch.com/gmod/file_class) object.

## Fields
| Field | Type | Value | Description
| :---: | --- | --- | :---
| BitsWritten | number | `0` | How many bits have been written in the `Byte` field.
| Byte | number | `0` | The incomplete byte used for writing bits.
| BytesSent | number | | Used by `NetWrite` to send the stream's `Data` field in chunks.
| Class | string | `none` | Used to identify what kind of stream this is.
| Completed | bool | | Set by the `Complete` field for stream models. If this is true, no more data can be written.
| CopyOptimization | bool | | Only used for stream models sent from the SERVER realm: if `true`, when this class of model is being created from a `NetStreamModelQueue`, only one model will have its `Write` method called and all others will then receive a copy of the `Data` field. If you plan to use `NetStreamModelQueue`, it is highly recommended to write your models so they can use this optimization. To do so, the data sent to a group of players should be the same for all players. This is what you should use if you have data on the server that you want cached on all clients.
| Data | string | ` ` | All full bytes of data that has been written.
| EnumerateClass | bool | `true` | Should the name of the stream be enumerated?
| IsInitialSync | bool | | `true` after this stream model returned true in its `InitialSync` method, use this from inside the `Write` method to customize the written data for an initial sync.
| IsPyritionStream | bool | `true` | Used to check if the object is a PyritionStream object.
| Name | string | * | Unique identifier. Made using [`SysTime`](https://wiki.facepunch.com/gmod/Global.SysTime)
| NetSendFinished | bool | | Set to `true` when the `NetWrite` has written the given data.
| Player | Player | | The player used in `PYRITION:NetStreamCreate`
| Pointer | number | `1` | Current position at which we are reading from the `Data` field.
| PointerBit | number | `0` | How many bits have been read of the current byte from the `Data` field.
| Priority | number | `0` | Higher priority streams are sent first, and same priority streams are sent in parallel.
| Sending | bool | `false` | `true` if the current data is being sent.
| UID | number | | **INTERNAL** Unique number representing the stream. Set by `PYRITION:NetStreamSend` and `PYRITION:NetStreamIncoming`. Only has a value on the write's realm if the stream is being sent.

\* Not a nil value

## Methods
| Method | Arguments | Returns | Description
| :---: | --- | --- | :---
| Call | `vararg` | `vararg` | Called by the `__call` metamethod, thus `stream(first_argument, second)` is the same as `stream:Call(first_argument, second)`. Used by stream models to call the `Write` method with the `Player` field as the first argument of the method (`self` is the same).
| Distance | | `number:bits` | How far into the `Data` field we have read, in bits.
| Dump | `bool:zeros` | | Calls `WriteEndBits` and dumps the `Data` field to disk. If you want to have the binary data written out as `1` and `0` characters, pass `true` to the arguments.
| NetRead | | `bool:complete` | **INTERNAL** calls the `net` library read functions to build the `Data` field.
| NetWrite | `number:length` | `bool:complete` `number:written` | **INTERNAL** calls the `net` library write functions and adjusts the `BytesSent` field, unless this call completes the writing.
| Read | `Player:ply` | | Called when the stream's transmission is complete.
| ReadAlign | | | Adjusts the reading pointer for reading a full byte, for `WriteEndBits` if written data needs to be a multiple of 8 bits. Internally, this increments the `Pointer` field and sets `PointerBit` to 0 if the `PointerBit` field is 0.
| ReadAngle | | `Angle` | Reads 3 signed floats and returns an Angle object.
| ReadBit | | `number:bit` | Reads a single bit, returning 1 or 0.
| ReadBits | `number:bits` | `number` | Reads less than a byte worth of bits.
| ReadBool | | `bool` | Reads a single bit and returns `true` if the bit is 1
| ReadByte | | `number:byte` | Reads one unsigned byte.
| ReadCharacter | | `string:character` | Calls `ReadByte` and returns the associated character.
| ReadDouble | | `number:float` | Alias of `ReadFloat`. Everything you know is a lie.
| ReadEndBits | | | Alias of `ReadAlign`.
| ReadEnumeratedString | `string:namespace` `Player:ply` | `string` | Reads an enumerated string, using functionality provided by the Net module. `ply` is not needed on CLIENT.
| ReadFloat | | `number` | Reads a 32-bit signed float.
| ReadInt | | `number:integer` | Reads a signed integer with the specified amount of bits. An additional bit preceedes the numerical bits to represent the integer's sign.
| ReadList | `number:bits` `function:method` `vararg` | `table:list` | Returns a list of the method's return. The `bits` argument is how many bits the list's maximum length is, 0 is reserved for marking empty lists.
| ReadLong | | `number:integer` | Reads a 33-bit signed integer.
| ReadMaybe | `string:key` `vararg` | `vararg` | Calls `ReadBool` and if true, calls and returns the method of the specified key.
| ReadPlayer | | `Entity:ply` | Reads a player entity with a bit count dependent on max players. Can return the world entity, which represents the console.
| ReadShort | | `number:integer` | Reads a 17-bit signed integer.
| ReadSignedByte | | `number:integer` | Calls `RealBool` to get the byte's sign, and `ReadByte` to read the numerical part.
| ReadString | | `string` | Reads a string with a length header. This is 2 bytes + 1 byte per character.
| ReadStringRaw | `number:length` | `string` | Reads the specified amount of characters and returns the constructed string.
| ReadTerminatedList | `table:list` `function:method` `vararg` | `table:list` | Same as `ReadList` but reading is continued and terminated using bools. Use `ReadList` instead if possible.
| ReadTerminatedString | | `string` | Reads a string that is terminated with a null character (0 byte). This is slightly faster and more space efficient than `ReadString` but cannot contain null characters.
| ReadUInt | `number:bits` | `number:integer` | Reads an unsigned integer with the specified amount of bits.
| ReadULong | | `number:integer` | Reads a 32-bit unsigned integer.
| ReadUShort | | `number:integer` | Reads a 16-bit unsigned integer.
| ReadVector | | `Vector` | Reads 3 signed floats and returns a Vector object.
| Send | | | Calls `PYRITION:NetStreamSend`. Data can still be written while it is being sent. Use `WriteFooter` to properly conclude written data.
| SendFinished | | | For override. Called by `NetWrite` when all data has been written with the `net` library.
| Size | | `number:bits` | Returns the the size of the `Data` field in bits.
| WriteAngle | `Angle` | | Writes an Angle object using 3 floats.
| WriteBit | `number:digit` | | Writes a single bit. Must be 1 or 0.
| WriteBool | `bool` | | Calls `WriteBit` but uses a bool instead.
| WriteByte | `number:byte` | | Writes an unsigned byte.
| WriteCharacter | `string:character` | | Writes a single character.
| WriteDouble | `number:float` | | Alias of `WriteFloat`. Everything you know is a lie.
| WriteEndBits | `bool` | | Writes all bits in the current byte to 0 if the any bits have been written. Returns true if the `Data` field has changed.
| WriteEnumeratedString | `string:namespace` `string:text` `recipients` | | Writes an enumerated string, using functionality provided by the Net module. `recipients` is not needed on CLIENT, and can be a `Player`, [`CRecipientFilter`](https://wiki.facepunch.com/gmod/CRecipientFilter), or list of players.
| WriteFloat | `number:float` | | Writes a 32-bit signed float.
| WriteFooter | `bool` | | Called when we are about to complete the sending of data. Keep data written in here small. Return `true` if the stream's `Data` field changed, this will tell the `NetWrite` method to recalculate the segment for transmission. By default, this calls `WriteEndBits` and almost always should.
| WriteInt | `number:integer` | | Writes a signed integer with the specified amount of bits. An extra bit is written to represent the integer's sign.
| WriteLong | `number:integer` | | Writes a 33-bit signed integer.
| WriteList | `table:list` `number:bits` `function:method` `vararg` | | Calls the `method` function with the stream as the first parameter and `vararg` as the remaining parameters for every item in the list. The `bits` argument should be the maximum length of the list, 0 is reserved for marking an empty list.
| WriteMaybe | `string:key` `any:value` `vararg` | `vararg` | Calls `WriteBool` with `true` if `value` is not `nil` and the method of the specified `key` with `vararg`. If the `value` is `nil`, `WriteBool` is called with `false` and the method is not called. Don't use this if the data you are writing is a single bit, like `WriteBool` or `WriteBit`.
| WritePlayer | `Entity:ply` | | Writes a player entity with a bit count dependent on max players. Use [`game.GetWorld()`](https://wiki.facepunch.com/gmod/game.GetWorld) as the player if you want to represent the console.
| WriteShort | `number:integer` | | Writes a 17-bit signed integer.
| WriteSignedByte | `byte` | | Calls `WriteBool` to represent the byte's sign, and `WriteByte` to write the numerical part.
| WriteString | `string` | | Writes a string with a 16-bit header representing the length.
| WriteStringRaw | `string` | | Writes each character in the string.
| WriteTerminatedList | `table:list` `function:method` `vararg` | | Same as `WriteList` but uses bools to indicate if another entry follows. Use `WriteList` instead if possible.
| WriteTerminatedString | `string` | | Writes a string and a null character at the end.
| WriteUInt | `number:integer` `number:bits` | | Writes an unsigned integer with the specified amount of bits.
| WriteULong | `number:integer` | | Writes a 32-bit unsigned integer.
| WriteUShort | `number:integer` | | Writes a 16-bit unsigned integer.
| WriteVector | `Vector` | | Writes a Vector object using 3 floats.

## Stream Model Methods
Additional methods provided if the stream object is a stream model.
| Method | Arguments | Returns | Description
| :---: | --- | --- | :---
| Call | `vararg` | `vararg` | Calls the `Write` method with the `Player` field as the first argument of the method (`self` is the same).
| Complete | | | Calls `WriteFooter` and replaces all methods starting with `Write` with `PreventWrite`. If the model is not being sent, `Send` will also be called.
| Initialize | | | Called when the stream model is created.
| InitialSync | `Player:ply` `bool:emulated` | `bool:send` | If `true` is returned, the `Call`
| PreventWrite | | | Causes an `ID10T-15` error.
| Read | `Player:ply` | | Override me! This is called when it's time to read the data.
| Write | `Player:ply` `vararg` | | Called if `InitialSync` returned `true`. This is what you should normally be overriding in your stream model, especially if you are using `InitialSync`. This will get called if you call the stream model like you would a function. All parameters will be passed, including `self` and additionally the `Player` field will be provided as the first argument.