This is what can be specified for a `COMMAND`'s `Arguments` table. It's a rich list with the only meta field being `Required`. Set that to an integer of how many arguments are required to run the command. The numerical part of the table should be tables with a `Class` field set to one of the classes below, and any of the optional fields you like.
| Class | Fields | Description
| :---: | :---: | ---
| Integer | `Default` `Maximum` `Minimum` `Signed` | 32 bit integer. Cannot be `inf` unlike Number, and can only be negative if `Signed` is true.
| Map | None | Filters to all maps, and can even work with maps that aren't given their prefix.
| Number | `Default` `Maximum` `Minimum` `Rounding` | Exactly what is sounds like.
| Player | `Default` `Manual` `Selfless` `Single` | Exactly what it sounds like. `Default` field in this one is a bool and will default to the executor of the command if the argument is not specified. `Manual` will just pass the string and won't find a player, `Selfless` will exclude the executor.
| String | `Default` `Maximum` `Minimum` | Text. If the String's length is not at least `Minimum` it will be set to `Default`. It's okay to leave `Default` blank.
| Time | `Default` `Maximum` `Minimum` `Unit` | 32 bit unsigned integer representing seconds. Cannot be `inf`, and parses text into seconds or the unit specified. `Unit` must be once of the numbers specified [here](https://github.com/Cryotheus/pyrition_2/blob/main/lua/pyrition/time.lua#L2-L8).