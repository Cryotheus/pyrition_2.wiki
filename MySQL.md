Pyrition comes with native MySQL support using [MySQLOO](https://github.com/FredyH/MySQLOO) or [TMySQL](https://github.com/SuperiorServers/gm_tmysql4). It also has its own version of [MySQLite](https://github.com/FPtje/MySQLite) called pyrmysql. It's similar but has convars, think hibernation control, and readable code.

# For Server Owners
1. Set up a MySQL server. If you can't do that then go do something other than reading this.
2. Create a database named `pyrition`.
3. Install [MySQLOO](https://github.com/FredyH/MySQLOO)
4. Set up the console variables in the table below  

| Variable | Type | Default | To What
| --- | :---: | --- | ---
| `pyrition_mysql_database` | `String` | `pyrition` | If the database you created isn't named `pyrition`, you can change it here. Good if you want multiple databases for different servers.
| `pyrition_mysql_host` | `String` | `localhost` | IP Address or domain name (not sure if mysqloo supports domains)
| `pyrition_mysql_password` | `String` | `password` | Password for user's account.
| `pyrition_mysql_port` | `Integer` | `3306` | Host port, you can leave this as is if you're unsure.
| `pyrition_mysql_username` | `String` | `pyrition_server` | Username of the account.

5. Finally, set `pyrition_mysql_enabled` to `1` and await watch your console for error messages.
6. If it's connected good job, now redo everything you had setup but with MySQL as there is currently no support for transferring SQLite -> MySQL

# For Developers
pyrmysql module function list.
| Function | Arguments | Returns | Description
| --- | :---: | :---: | :-------
| `begin` | | | Starts a transaction, use with `queueQuery` and `commit`.
| `commit` | `function:on_finished` | | Finishes a transaction.
| `initialize` | | | **INTERNAL** Initialize the connection to the database, this is called for you so don't do it.
| `isMySQL` | | `bool:using_mysql` | Returns `true`
| `query` | `string:instruction` `function:callback(table:result)` `function:error_callback(string:error, string:instruction)` | `table:result` | Perform a query on the active database.
| `queryValue` | `string:instruction` `function:callback(table:result)` `function:error_callback(string:error, string:instruction)` | `string:value` | Same as `query` but returns the first value instead.
| `queueQuery` | `string:instruction` `function:callback(table:result)` `function:error_callback(string:error, string:instruction)` | | Queue a query, you must call `commit` before doing this.
| `SQLStr` | `string:unsafe` | `string:safe` | Escape dangerous characters in a string.
| `tableExists` | `string:table` `function:callback` `function:error_callback` | `string:exists` | Makes a `SHOW TABLES LIKE` query with the table name provided.