# Migration 
The migration feature is only available in Minepacks V2.0 and newer.

## Database type
The database migration allows to migrate from one database type to an other without losing any data.
The plugin can not be used during the migration process.

Permission: backpack.migrate
Usage: /backpack migrate db <target db type (mysql/sqlite/files)>

### MySQL
Since MySQL requires a database server the credentials must be set in the config.yml before the migration command is used.
