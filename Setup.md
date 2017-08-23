# Setup

## PostgreSQL Script

Run the scripts bellow to create database and model for testing the Codequick.

Create role, database and schema: 
`./doc/sample-db-create.sql`

Create sample model:
`./doc/sample-model.sql`

## Build the Codequick

Commands to create eclipse project, compile, assembly, install, export and build files.

Create eclipse project: 
`./mvn eclipse:eclipse`

Compile: 
`./mvn clean install`

Generate .jar file with dependencies: 
`./mvn assembly:assembly`

## Install Codequick

Install Codequick on target path:
`./docs/install.bat`

Database driver configuration:<br />
Create the path: 
`/Projects/Codequick/drivers`

Put the driver into the path above

Change the *config.properties* setting correctly the follow keys:
```
db=[one of postgre, sqlserver, oracle - if other, needs to create lang_database.properties]<br />
driverPath=/Projects/codequick/drivers/[driver_file_name]<br />
driverName=[driver name]<br />
connectionUrl=[database url]<br />
userName=[database user]<br />
password=[database password]<br />
schemas=[schema]<br />
```

## Run Codequick

Export metadata files:
`/Projects/Codequick/export.bat`

Build target files:
`/Projects/Codequick/build.bat`

