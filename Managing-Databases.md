Using Monarch to manage databases in PostgreSQL including creating, copying, and dropping databases.

# Basic Syntax
You manage databases using the Monarch `db` command, followed by the appropriate subcommand, and a list of arguments, if applicable.

`monarch db subcommand [ [argument] ... ]`

# Available Commands

## Create a database
Syntax:
`monarch db create`

Example: create a database with the name specified in the config file.
```
$ monarch db create
```

## Copy a database
Syntax:
`monarch db copy [sourcedb] [targetdb]`

Example: copy a database from sourcedb to targetdb, where "sourcedb" is the name of an existing database you want to copy and "targetdb" is the name of the copy.
```
$ monarch db copy sourcedb targetdb
```
Note: copying can take a while depending on how much data is in the source database.

## Drop a database
Syntax:
`monarch db drop`

Example: drop a database with the name specified in the config file.
```
$ monarch db drop
```

## Rename a database
Syntax:
`monarch db rename [name] [newname]`

Example: rename a database from olddb to newdb, where "olddb" is the name of an existing database you want to rename "newdb" is the new name for the database.
```
$ monarch db rename olddb newdb
```
Note: if you change the name of your database, you should also change the database name specified in your config file.

## Reset a database
Syntax:
`monarch db reset`

Example: drop and create a database with the name specified in the config file.
```
$ monarch db reset
```