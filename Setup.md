# Setup

## Pre requisits

### Download maven
Download the [maven](https://maven.apache.org/index.html) and install it if you not have done yet.

### Configure proxy if you are behind one.
Edit the file apache-maven-3.5.0\conf\settings.xml and setting the properties bellow:

`  <proxies>`<br />
    `<!-- proxy`<br />
     `| Specification for one proxy, to be used in connecting to the network.`<br />
     `|`<br />
    `-->`<br />
    `<proxy>`<br />
      `<id>optional</id>`<br />
      `<active>true</active>`<br />
      `<protocol>http</protocol>`<br />
      `<username>proxyuser</username>`<br />
      `<password>proxypass</password>`<br />
      `<host>proxy.host.net</host>`<br />
      `<port>80</port>`<br />
      `<nonProxyHosts>local.net|some.host.com</nonProxyHosts>`<br />
    `</proxy>`<br />
  `</proxies>`<br />

## PostgreSQL Script

Run the scripts bellow to create database and model for testing the Codequick.

Create role, database and schema:<br />
`./doc/sample-db-create.sql`

Create sample model:<br />
`./doc/sample-model.sql`

## Build the Codequick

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

