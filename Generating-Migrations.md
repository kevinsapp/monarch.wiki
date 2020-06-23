Monarch is used to generate migrations to [alter your database schema over time](https://en.wikipedia.org/wiki/Schema_migration) in a consistent manner. Migrations are stored as SQL files in the `yourproj/migrations` directory. The name of the file is of the form 1591005741522140093_create_table_users.sql, i.e. a [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) identifying the migration followed by an underscore followed by the name of the migration.

Monarch generates migrations to [alter your database schema over time](https://en.wikipedia.org/wiki/Schema_migration) in a consistent manner. Migration files are plain text SQL files stored in a your_project/migrations directory. Migration file names have the form 1591005741522140093_create_table_users.sql, i.e., a [Unix timestamp](https://en.wikipedia.org/wiki/Unix_time) followed by an underscore followed by the name of the migration.

# Basic Syntax
`monarch generate migration [subcommand] [ [additional subcommands] ... ] [argument] [ [additional args] ... ] `

## Using Shortcut Aliases
The command `generate` can be shortened to `g` and `migration` can be shortened to `m`.

For example, the following statement will generate a migration to create a table called my_table.
```
$ monarch g m create table MyTable
```

# Available Commands
The following examples will use the shortened form of the `generate` and `migration` commands.

## Create a table
Syntax:
`monarch generate migration create table [name]`

Example: generate a migration to create a table named `users`
```
$ monarch g m create table users
```

## Create a table with columns
Syntax:
`monarch generate migration create table [name] [ [colName:type] ... ]`

Example: generate a migration to create a table named `users` with columns `given_name` and `family_name`
```
$ monarch g m create table users givenName:varchar familyName:varchar
```

## Drop a table
Syntax:
`monarch generate migration drop table [name]`

Example: generate a migration to drop a table named `users`
```
$ monarch g m drop table users
```

## Rename a table
Syntax:
`monarch generate migration rename table [name] [newname]`

Example: generate a migration to rename a table from `old_name` to `new_name`
```
$ monarch g m rename table oldName newName
```

## Add columns to an existing table
Syntax:
`monarch generate migration add column [tableName] [ [colName:type] ... ]`

Example: generate a migration to add a column `email` to table `users`
```
$ monarch g m add column users email:varchar
```

## Drop columns from a table
Syntax:
`monarch generate migration drop column [tableName] [ [colName] ... ]`

Example: generate a migration to drop column `email` from table `users`
```
$ monarch g m drop column users email
```

## Recast columns in a table (change a column's data type)
Syntax:
`monarch generate migration recast column [tableName] [ [colName:newType] ... ]`

Example: generate a migration to recast data type for column `given_name` to `varchar`
```
$ monarch g m recast column users givenName:varchar
```

## Rename columns in a table
Syntax:
`monarch generate migration rename column [tableName] [ [colName:newName] ... ]`

Example: generate a migration to rename column `given_name` to `first_name`
```
$ monarch g m rename column users givenName:firstName
```

## Create an index on an existing table
Syntax:
`monarch generate migration create index [tableName] [colName]`

Example: generate a migration to create a default index on table `cars` column `color`
```
$ monarch g m create index cars color
```

## Add a foreign key constraint to an existing table
Syntax:
`monarch generate migration add foreignkey [childTableName] [parentTableName]`

Example: generate a migration to add a foreign key column and constraint on table `cars`
```
$ monarch g m add foreignkey cars people
```

Aliases: the `foreignkey` subcommand has the alias `fk`
```
$ monarch g m add fk cars people
```

## Drop a foreign key constraint from an existing table
Syntax:
`monarch generate migration drop foreignkey [childTableName] [parentTableName]`

Example: generate a migration to drop a foreign key column and constraint from table `cars`
```
$ monarch g m drop foreignkey cars people
```

Aliases: the `foreignkey` subcommand has the alias `fk`
```
$ monarch g m drop fk cars people
```
