The NetSync module provides asynchronous server to client synchronization. A sync model is an object with the purpose of reading and writing with the built-in net library. Sync models run in parallel and their progress is per-player.  
On the server, the `Write` method is called on the server until the write limit is hit. This is repeated until the method returns `true`.

# Fields
| Field | Type | Default | Description
| :---: | :---: | --- | :---
| EnumerateClass | `bool` | `true` | Should the sync model's name have a string enumeration? Only disabled for `enumeration_bits` as we can't use enumerated strings before the bit count is synced to the client.
| IsPyritionSyncModel | `bool` | `true` | **INTERNAL** Used to check if the object is a sync model.
| Priority | `integer` | `0` | Priority of sync model. Higher priority are sent before lower priority sync models. Don't exceed the `enumeration_bits` sync model's priority if you are sending enumerated strings or the `EnumerateClass` field is true.
| Retry | `bool` | | **Deprecated**, or at least is about to be.

# Methods
| Method | Arguments | Returns | Description
| :---: | --- | --- | :---
| Initialize | | | Called immediately after the creation of the sync model. Stock method returns `true` for no reason... should probably fix that.
| InitialSync | `Player:ply` `bool:emulated` | `bool:initial` | Called in the `NetPlayerInitialized` hook, return `true` if you want a sync model to be set up for the player when they first load in.
| Read | | `bool:repeat` | Called on the client when the sync model is received. Return `true` to trigger a second execution.
| Write | `Player:ply` | `bool:complete` | Called on the server until the write limit is hit, and called every think until `true` is returned.