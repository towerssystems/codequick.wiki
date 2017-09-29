# Setup

## PostgreSQL Script

Run the scripts bellow to create database and model for testing the Codequick.

Create role, database and schema:<br />
`./doc/sample-db-create.sql`

Create sample model:<br />
`./doc/sample-model.sql`

## Build the Codequick

Install maven if you not have done yet clicking the link [https://maven.apache.org/index.html](https://maven.apache.org/index.html).

Commands to create eclipse project, compile, assembly, install, export and build files.

Create eclipse project:<br />
`./mvn eclipse:eclipse`

Compile:<br />
`./mvn clean install`

Generate .jar file with dependencies:<br />
`./mvn assembly:assembly`

## Install Codequick

Install Codequick on target path:<br />
`./docs/install.bat`

## Database driver configuration

Create the path:<br />
`/Projects/Codequick/drivers`

Put the driver into the path above

Change the *config.properties* setting correctly the follow keys:
```
db=[one of postgre, sqlserver, oracle - if other, needs to create lang_database.properties]
driverPath=/Projects/codequick/drivers/[driver_file_name]
driverName=[driver name]
connectionUrl=[database url]
userName=[database user]
password=[database password]
schemas=[schema]
```

## Run Codequick

Export metadata files:<br />
`/Projects/Codequick/export.bat`

Build target files:<br />
`/Projects/Codequick/build.bat`

