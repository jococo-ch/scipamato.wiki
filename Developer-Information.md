# Build and run

## Supported Databases

Currently, the project set up supports two databases:

* H2
* PostgreSQL

The advantage of the former during the early development phase: The project is self-contained with the jar file produced by maven. There's no need to install a relational database management system on the test users machines.

Eventually, the production server will most probably run PostgreSQL - most probably I'll discontinue dragging H2 along to make the project setup simpler. But that's the future...

## Consequence of using [jOOQ](https://www.jooq.org/)

The jOOQ code generator plugin needs to run in the maven `generate-sources` phase. Even more, it needs to have any Flyway database migrations already completed before the code generator starts. Both need to know database specific properties (url, driver, dialect, Flyway migration scripts etc.). This DB specific setup partially takes place in the `pom.xml` itself and partially in db-specific application properties files. The mechanism to specify database type and therefore the relevant property file is through spring and maven profiles. As the tests that usually run with maven also need to know the spring profile, you need to specify the spring profile on the maven command line. The maven profile is activated based on the spring profile. The relevant properties files are:

* application.properties (for database independent settings)
* application-h2.properties (sourced if the spring profile `h2` is active)
* application-postgres.properties (sourced if the spring profile `postgres` is active)

Note that the Flyway migration scripts also run during the application startup. This is necessary if the users of the application do not run maven to build the project but already receive a jar file for the approperiate database.

## Using H2 as database

### Building the jar

`mvn clean install -Dspring.profiles.active=h2`

This creates an H2 database in the project root (`sipamato.mv.db`), runs all H2-Flyway scripts to create the tables in the schema `PUBLIC` and inserts the test data. It then runs the jOOQ code generator to generate the type-safe java classes from the H2 schema.

### Running the application

To run the application from maven:

`mvn spring-boot:run -Drun.profiles=h2`

This starts the application with the spring profile `h2` (datasource etc.)

## Using PostgreSQL as database

### Preparing the database (required once)

* Install PostgreSQL and configure (I use 9.6)
* Create the database `sipamato` and the administrative user `sipamadmin` for the Flyway migrations.
  * As user `postgres`:
    `$ createdb sipamato`
  * `psql`
    * `CREATE USER sipamadmin WITH CREATEROLE PASSWORD 'sipamadmin';`
    * `GRANT ALL PRIVILEGES ON DATABASE sipamato to sipamadmin WITH GRANT OPTION;`
    
  If you use a different username or password (and maybe you should!), you'll need to override the property `flyway.user` and/or `flyway.password` defined in `application-postgres.properties` file. You could e.g. create your own `application.properties` in the same directory as the jar.

 The Flyway scripts will create the operational user `sipamato` with a default password. Of course you can change that afterwards too and provide the changed password in your local `application.properties`
    
### Building the jar

`mvn clean install -Dspring.profiles.active=postgres`

This runs all PostgreSQL-Flyway scripts to create the tables in the schema `public` and inserts the test data. It then runs the jOOQ code generator to generate the type-safe java classes from the database.

### Running the application

To run the application from maven:

`mvn spring-boot:run -Drun.profiles=postgres`

This starts the application with the spring profile `postgres` (datasource etc.)


## Running the project in Eclipse:

I use STS (with the Spring Boot Dashboard). Configured with the following parameters:

* Main Type: `ch.difty.sipamato.SipamatoApplication`
* Profiles: `DB_JOOQ,h2` or `DB_JOOQ,postgres` (depending on how the project was built with maven in the first place)

You might want to add profile `development` as well.

[[pics/sts.png|alt=STS spring boot configuration]]

## Running tests

### Running tests via maven

The project is configured to always run the Flyway migrations and the jOOQ model generation. Therefore the database profile is always required.

The surefire plugin is configured to run the normal tests, but not page/panel tests or integration tests without explicitly activating those tests via profiles. Assuming to run the project with H2 in the following examples:

Run the fast tests - excluding wicket page/panel tests and integration tests:

`mvn clean install -Dspring.profiles.active=h2`

Run the wicket tests only - ignoring normal tests or integrationTests:

`mvn clean install -PpageTests -Dspring.profiles.active=h2`

Run all tests (including wicket page/panel tests and integrationTests):

`mvn clean install -PallTests -Dspring.profiles.active=h2`

### Running tests in eclipse

Tests not involving the persistence layer (unit tests, wicket tests) are spring profile independent.

On the other hand, most integration tests attempt to access the persistence layer. When the project was compiled, the jOOQ code generation maven plugin was running against either a H2 database or a PostgreSQL database. The integration test needs the connection settings matching that database.

Unless you provide all those properties in an application.properties file outside of the jar, the application will need to source either `application-h2.properties` or `application-postgres.properties` to find the appropriate conenection properites. Any integration test deriving from `ch.difty.sipamato.persistance.jooq.JooqBaseIntegrationTest` will therefor fail in the IDE until you uncomment the relevant line with the `@ActiveProfile` annotation containing the database you built the project against. So make it either:

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = SipamatoApplication.class)
@ActiveProfiles({ "DB_JOOQ", "test", "postgres" })
public abstract class JooqBaseIntegrationTest {
}
```

or 

```java
@RunWith(SpringRunner.class)
@SpringBootTest(classes = SipamatoApplication.class)
@ActiveProfiles({ "DB_JOOQ", "test", "h2" })
public abstract class JooqBaseIntegrationTest {
}
```

But do not commit this class with the activated profile, for then maven might fail integration tests, as it might not be able to apply the profile on the command line.

# Continuous integration

[[pics/ci.png|alt=Jenkins Jobs]]

I have two jobs running all test, one for each supported database:

## Normal CI Jobs

| Setting | Value |
| ------- | ----- |
| Project Name | SiPaMaTo-H2-Master |
| Project URL | https://github.com/ursjoss/sipamato/ |
| POM | implementation/sipamato/pom.xml |
| Goals and Options | clean install -PallTests -Dspring.profiles.active=h2 |

| Setting | Value |
| ------- | ----- |
| Project Name | SiPaMaTo-PostgreSQL-Master |
| Project URL | https://github.com/ursjoss/sipamato/ |
| POM | implementation/sipamato/pom.xml |
| Goals and Options | clean install -PallTests -Dspring.profiles.active=postgresql |

I use the latter also as release job, with the following release specific values for the `Maven Release Build`:

| Setting | Value |
| ------- | ----- |
| Project Name | SiPaMaTo-PostgreSQL-Master |
| Release Goals and Options | @-Dmaven.test.skip=true -Darguments=-Dspring.profiles.active=postgres release:prepare release:clean@ |
| Dry Run Goals and Options | @-Dmaven.test.skip=true -DdryRun=true -Darguments=-Dspring.profiles.active=postgres release:prepare@ |

I have created an ssh key pair for the linux user jenkins (running the jenkins build server). I have then uploaded the respective public key into my github account. Also I manually tested the connection from the command line.

In order to convince Jenkins to push the changed poms back into the git repository, I needed to add an additional behavior `Check out to specific branch` with the branch name `master` to work around an issue (`Git fatal: ref HEAD is not a symbolic ref`). See also this [post on Stackoverflow](http://stackoverflow.com/questions/20351051/git-fatal-ref-head-is-not-a-symbolic-ref-while-using-maven-release-plugin).

---

**Note:** The maven-release-plugin used as a transitive dependency from the spring-boot-parent pom did not work in my case. The plugin goal `release:prepare` did not commit the changed poms (while still committing and pushing the tag). An upgrade to the currently newest version (2.5.3) resolved this issue.

In order to pass the spring profiles directive to the plugin, the special notation `-Darguments=-Dspring.profiles.active=postgres` is necessary though.

----

## Sonar Job

A third job runs the static code analysis for Sonar:

| Setting | Value |
| ------- | ----- |
| Project Name | SiPaMaTo-PostgreSQL-Sonar |
| Project URL | https://github.com/ursjoss/sipamato/ |
| POM | implementation/sipamato/pom.xml |
| Goals and Options | clean org.jacoco:jacoco-maven-plugin:prepare-agent install -Psonar-coverage -Dspring.profiles.active=postgres sonar:sonar |

[[pics/sonar.png|alt=Sonar Dashboard]]