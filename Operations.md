# Installation

# Summary

1. Initialize the database
1. Initialize the application
1. Amend credentials and configuration
1. Test run your application
1. Implement the application into your operational environment and processes

## Initialize the database

* Make sure you have a running installation of PostgreSQL (I use 9.6) - make sure it has UTF8 encoding (default on Linux, in case of windows, see [here](https://gist.github.com/ffmike/877447)
* Define your choice for the following properties (I'll stick with the defaults further down - adjust if you use different ones - and you should at least specify a different password!):
  + *db_name*: name for the database in your postgres instance (default `sipamato`)
  + *flyway.user*: administrative user name for Flyway migration (default `sipamadmin`)
  + *flyway.password*: password for above database user (default `sipamadmin`).
  + *db_host*, *db_port*: Also keep the hostname and the port ready your PostgreSQL listens on
* Create the database `sipamato` and the administrative user for the Flyway migrations.
  * As user `postgres`:
    `$ createdb -E utf8 sipamato`
  * `psql`
    * `CREATE USER sipamadmin WITH CREATEROLE PASSWORD 'sipamadmin';`
    * `GRANT ALL PRIVILEGES ON DATABASE sipamato to sipamadmin WITH GRANT OPTION;`

Note: The Flyway migration will create the operational user 'sipamato' during it's first run. You'll be able to change the password for that later too.

## Initialize the application

* Create a target directory for the application (e.g. `/opt/sipamato`)
* Copy the sipamato.jar file into the target directory and make it executable, e.g. on linux:
  ``` chmod u+x sipamato.jar```
* Provide the following file `application.properties` in the target directory (change the server port according your requirements):
  ```
  server.port=8080
  
  spring.profiles.active=postgres
  ```
  Other configuration options are described in the [[Configuration]] Page
* Note: the port configured with `server.port` should be open for inbound connection. You might need to adjust the firwall accordingly.
* Unless you chose to stay with all default choices for database name, Flyway user and password, provide `application-postgres.properties` in the target directory. Customize the content for the jdbc-url and your specific choices

  ```
  spring.datasource.hikari.jdbc-url=jdbc:postgresql://${db_host}:${db_port}/sipamato
  db.schema=public
  
  # Database Migration with Flyway
  flyway.user=sipamadmin
  flyway.password=sipamadmin
  flyway.locations=db/migration/common/,db/migration/postgresql/
  ```
 
* run the application in order to kick off the DB Flyway migration:

  ```
  java -jar sipamato.jar
  ```

## Amend credentials and configuration

You might want to change the password of the operational user sipamato which was created by the Flyway migration. Do so in PostgreSQL and amend the config with the following configuration items:

```
spring.datasource.hikari.username=sipamato
spring.datasource.hikari.password=${your new password}
```
  
## Test drive your application

Start the application again and access through the browser:

```
java -jar sipamato.jar
```

Access the application through the web browser, e.g. on `http://localhost:8080/` (unless you changed the port in the configration above)


## Implement the application into your operational environment and processes

* Run as service
* backup
* monitoring
* confifguration management (e.g. ansible)
* ...

For more generic information on how to run a spring-boot application, refer to [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html).

# Monitoring

The spring boot project offers out of the box a number of [features](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#production-ready) for operative purposes, it e.g. exports valuable information through it's [actuator endpoints](https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#production-ready-endpoints).

A simple dashboard providing good insight is [spring boot admin](https://github.com/codecentric/spring-boot-admin). SiPaMaTo already contains the maven dependency on `spring-boot-admin-starter-client` and only lacks the configuration to activate the registration in spring boot admin.

You need to provide the respective configuration parameters to SiPaMaTo (through start parameters, environment variables or a local `application.properties` - see [Externalized Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html))

## Simple Configuration

```
management.security.enabled=false

spring.boot.admin.client.name=${sipamato.brand}
spring.boot.admin.url=${sba_url}
spring.boot.admin.username=${sba_user}
spring.boot.admin.password=${sba_password}
```

where `${sba_url}`, `${sba_user}`, and `${sba_password}` need to be replaced with the real values used in your environment.


## Primer for config with actuator security in place

It is advised to enable actuator security. However, this requires that SiPaMaTo is accessible through `https` instead of `http`, so spring boot admin can securely access the end-points through https.

I have tried this setup with a self signed certificate but did not quite manage to get it running. I suspect it's because of the certificate, but did not follow up yet. Configuration so far:


```
spring.boot.admin.client.name=${sipamato.brand}
spring.boot.admin.url=${sba_url}
spring.boot.admin.username=${sba_user}
spring.boot.admin.password=${sba_password}
spring.boot.admin.client.metadata.user.name=${username_for_sba}
spring.boot.admin.client.metadata.user.password=${pw_for_sba}
```

In addition to the placeholders already described in the previous section, you need to specify `${username_for_sba}` and `${pw_for_sba}`, credentials that are part of the admin role that may access the actuator end points. Those will be passed on to spring batch admin. The latter will use those credentials to retrieve the relevant information from SiPaMaTo.

Resources for enabling https:

* https://drissamri.be/blog/java/enable-https-in-spring-boot/
* http://nemerosa.ghost.io/2015/07/06/enabling-ssl-with-spring-boot/
* http://nemerosa.ghost.io/2015/07/25/enabling-ssl-with-spring-boot-going-real/