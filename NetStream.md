# NetStream Module
Pyrition has a module for asynchronously transmitting data between the client and server.

# PyritionStream Object
Provides many methods to write data to a string. This includes methods like `WriteBit`, `WriteBool`, and `WriteUInt` which write less than a bit. With the exception of Floats, data is stored in big-endian and integer signs are their own bit (this may be changed in the future). This object's methods are similar to the built-in [File](https://wiki.facepunch.com/gmod/file_class) object.

# NetSreamModel Module
Replacement for the NetSyncModel module. Provides easy registration and creation of PyritionStream objects. This module was made to replace the original NetSyncModel module which sported asynchronous read, write, and transmission. Although asynchronous read and write is more perfomant, it greatly increased code complexity and error lethality. 

# PyritionStream Methods
| Method | Arguments | Returns | Description
| :---: | --- | --- | :--------
| Dump | `bool:zeros` | | Calls `WriteEndBits` and dumps the `Data` field to disk. If you want to have the binary data written out as `1` and `0` characters, pass `true` to the arguments.
| NetRead | `Player:ply` | `bool:complete` | **INTERNAL** calls the `net` library read functions to build the `Data` field.
| NetWrite | `number:length` | `bool:complete` `number:written` | **INTERNAL** calls the `net` library write functions and adjusts the `BytesSent` field, unless this call completes the writing.
| Read | `Player:ply` | | Called when the stream's transmission is complete.
| ReadAlign | | | Adjusts the reading pointer for reading a full byte, for `WriteEndBits` if written data needs to be a multiple of 8 bits. Internally, this increments the `Pointer` field and sets `PointerBit` to 0 if the `PointerBit` field is 0.
| ReadAngle | | `Angle` | Reads 3 signed floats and returns an Angle object.
| ReadBit | | `number:bit`
| ReadBits | `number:bits` | `number` | Reads less than a byte worth of bits.
| ReadBool | | `bool` | Reads a single bit and returns `true` if the bit is 1
| ReadByte | | `number:byte` | Reads one unsigned byte.
| ReadCharacter | | `string:character` | Calls `ReadByte` and returns the associated character.
| ReadDouble | | `number:float` | Everything you know is a lie.
| ReadEnumeratedString | `string:namespace` `string:text` `Player:ply` | `string` | Reads an enumerated string, using functionality provided by the Net module. `ply` is not needed on CLIENT.
| ReadFloat | | `number` | Reads a 32-bit signed float.
| ReadString | | `string` | Reads a string with a length header. This is 2 bytes + 1 byte per character.
| ReadStringRaw | `number:length` | `string` | Reads the specified amount of characters and returns the constructed string.
| ReadTerminatedString | | `string` | Reads a string that is terminated with a null character (0 byte). This is slightly faster and more space efficient than `ReadString` but cannot contain null characters.
| ReadUInt | `number:bits` | `number:integer` | Reads an unsigned integer with the specified amount of bits.
| ReadULong | | `number:integer` | Reads a 32-bit unsigned integer.
| ReadUShort | | `number:integer` | Reads a 16-bit unsigned integer.
| ReadVector | | `Vector` | Reads 3 signed floats and returns a Vector object.
| Send | | | Calls `PYRITION:NetStreamSend`.
| SendFinished | | | For override. Called by `NetWrite` when all data has been written with the `net` library.
| WriteAngle | `Angle` | | Writes an Angle object using 3 floats.
| WriteBit | `number:digit` | | Writes a single bit. Must be 1 or 0.
| WriteBool | `bool` | | Calls `WriteBit` but uses a bool instead.
| WriteByte | `number:byte` | | Writes an unsigned byte.
| WriteCharacter | `string:character` | | Writes a single character.
| WriteDouble | `number:float` | | Everything you know is a lie.
| WriteEndBits | | | Writes all bits in the current byte to 0 if the any bits have been written.
| WriteEnumeratedString | `string:namespace` `string:text` `recipients` | | Writes an enumerated string, using functionality provided by the Net module. `recipients` is not needed on CLIENT, and can be a `Player`, `CRecipientFilter`, or list of players.
| WriteFloat | `number:float` | | Writes a 32-bit signed float.
| WriteInt | `number:integer` | | Writes a signed integer with the specified amount of bits. An extra bit is written to represent the integer's sign.
| WriteLong | `number:integer` | | Writes a 33-bit signed integer.
| WriteShort | `number:integer` | | Writes a 17-bit signed integer.
| WriteSignedByte | `byte` | | Calls `WriteBool` to represent the byte's sign, and `WriteByte` to write the numerical part.
| WriteString | `string` | | Writes a string with a 16-bit header representing the length.
| WriteStringRaw | `string` | | Writes each character in the string.
| WriteTerminatedString | `string` | | Writes a string and a null character at the end.
| WriteUInt | `number:integer` `number:bits` | | Writes an unsigned integer with the specified amount of bits.
| WriteULong | `number:integer` | | Writes a 32-bit unsigned integer.
| WriteUShort | `number:integer` | | Writes a 16-bit unsigned integer.
| WriteVector | `Vector` | | Writes a Vector object using 3 floats.