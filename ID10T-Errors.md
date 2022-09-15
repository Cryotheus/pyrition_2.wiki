In production releases, these errors should only appear if an extension made for Pyrition is badly written, thus the spelling `ID10T` to insult the extension developer :D

# What
ID10T errors are errors thrown by Pyrition when provided functionality is used incorrectly. You will find a numerical code following `ID10T-` like `ID10T-6`. Some errors may have a decimal value like `ID10T-3.1` or with a realm code like `ID10T-2/S` or `ID10T-2/C` to indicate if the error is server or client side.  

# Why
Sometimes it's easy to incorrectly use Pyrition's methods and hooks. Most of these are caught with your every day script errors, but those may make it harder to find the exact cause of the issue. In less common cases, lack of arguments may cause internals to silently fail producing strange and hard to debug results.  

Most network errors are silenced on the SERVER realm as hackers could purposely cause them and flood the console.

# Error List
### Realm Codes
| Realm | Meaning
| :---: | ---
| C | Client-side only
| S | Server-side only
||
| B | Shared and never/sometimes marked with a realm code
| M | Shared and always marked with realm code

### Error Codes
| Code | Realm | Messages
| --- | :---: | ---
| 1 | B | `<command> missing return value.` `<command> missing return value. Message: <message>`
| 2 | M | `Attempt to read enumerated string using non-existent namespace <namespace>`
| 3 | M | `Attempt to write enumerated string using non-existent namespace <namespace>`
| 3.1 | S | `Attempt to write enumerated string using non-existent enumeration <text>`
| 4/C | C | `Invalid language option <option>`
| 4/S | S | `Cannot queue language module message for non-existent option <option>`
| 5 | S | `Attempt to write a non-string <type> value.`
| 6 | B | `Attempted to create non-existent sync model class <class>`
| 7 | B | `Registered a <command> without an Arguments table. Auto-completion will not be generated. To silence this error, provide an empty Arguments table in your COMMAND table.`
| 8 | B | `Attempt to set a non-numerical <type> index in duplex.`
| 9 | B | `Attempt to set a nil value in duplex. Use PYRITION._DuplexUnset instead.`
| 10 | B | `Argument mismatch in registering command arguments.`
| 11 | S | `Attempt to write a non-entity <type> value. Should be a player or the world entity.`
| 12 | M | `Invalid command argument class <class> for sync.`
| 13 | S | `Either both network functions or no network functions are required.`
| 14 | S | `Bad argument #1 to 'recipient_pairs' (true, table, Player, or CRecipientFilter expected, got <type>)`
| 15 | B | `Attempt to call a write method after stream model has been marked complete.`
| 16.1 | C | `Received stream with unregistered class <class>`
| 16.2 | C | `Received class <class> stream in the wrong realm.` 
| 17.1 | B | `Stream model <PyritionStream object> is missing a Read method.`
| 17.2 | B | `Stream model <PyritionStream object> is missing a Write method.`
| 18.1 | B | `Attempt to convert stream model with non-existant class <class>`
| 18.2 | B | `Attempt to create stream model with non-existant class <class>`
| 19 | B | `Object <PyritionCommandArgument object> is missing Filter method.`
| 20 | S | `Illegal stream send queue key of type <type> Stream will be dropped. Make sure you're not mixing the client and server realms.`
| 21 | C | `Discarding all queued commands! Invalid command read with parents <parents>`
| 22 | S | `Blocking attempt to start an empty SQL transaction.`
| 23 | M | `Missing stream methods for syncing storage <key>`