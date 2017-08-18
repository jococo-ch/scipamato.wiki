# Build and run

## Supported Databases

While scipamato before version 0.5.0 has supported two databases (H2 and PostgreSQL), scipamato-0.5.0 and later only support PostgreSQL.

### Preparing the database (required once)

* Install PostgreSQL and configure (I currently develop with version 9.6.3)
* Create the database `scipamato`, the administrative user `scipamadmin` for the Flyway migrations as well as the application user `scipamato`.
  * As user `postgres`:
    `$ createdb scipamato`
  * `psql`
    * `CREATE USER scipamadmin WITH CREATEROLE PASSWORD 'scipamadmin';`
    * `GRANT ALL PRIVILEGES ON DATABASE scipamato to scipamadmin WITH GRANT OPTION;`
    * `CREATE USER scipamato PASSWORD 'scipamato';`
    * `GRANT CONNECT  ON DATABASE scipamato TO scipamato;`
    
  If you use a different username or password (and maybe you should!), you'll need to override the property `flyway.user` and/or `flyway.password` defined in `application-postgres.properties` file. You could e.g. create your own `application.properties` in the same directory as the jar.

 The Flyway scripts will create the operational user `scipamato` with a default password. Of course you can change that afterwards too and provide the changed password in your local `application.properties`

### Clearing the database

During development, it can be really handy to clear the database from all tables and other database objects. You can do this with the following maven command:

`mvn clean -PcleanDatabase`

Do not do this on production unless you know what you are doing!!! In fact, it is very strongly recommended on your production environment to prevent you (or Flyway) from doing this, see this [note](Configuration#database-migration) in the Configuration wiki.

### Building the jar

`mvn clean install`

This runs all PostgreSQL-Flyway scripts to create the tables in the schema `public` and inserts the test data. It then runs the jOOQ code generator to generate the type-safe java classes from the database.

### Running the application

To run the application from maven:

`mvn spring-boot:run`


## Running the project in Eclipse:

I use STS (with the Spring Boot Dashboard). Configured with the following parameters:

* Main Type: `ch.difty.scipamato.ScipamatoApplication`
* Profiles: `development`

[[pics/sts.png|alt=STS spring boot configuration]]

## Running tests

### Running tests via maven

The project is configured to always run the Flyway migrations and the jOOQ model generation.

The surefire plugin is configured to run the normal tests, but not page/panel tests or integration tests without explicitly activating those tests via profiles. Examples:

Run the fast tests - excluding wicket page/panel tests and integration tests:

`mvn clean install`

Run the wicket tests only - ignoring normal tests or integrationTests:

`mvn clean install -PpageTests`

Run all tests (including wicket page/panel tests and integrationTests):

`mvn clean install -PallTests`

# Continuous integration

[[pics/ci.png|alt=Jenkins Jobs]]

One Jenkins job is running all test for continuous integration purposes:

## Normal CI Jobs

| Setting | Value |
| ------- | ----- |
| Project Name | SciPaMaTo-Master |
| Project URL | https://github.com/ursjoss/scipamato/ |
| POM | implementation/scipamato/pom.xml |
| Goals and Options | clean install -PallTests |

I use this job also as release job, with the following release specific settings for the `Maven Release Build`:

| Setting | Value |
| ------- | ----- |
| Project Name | SciPaMaTo-Master |
| Release Goals and Options | `-Dmaven.test.skip=true release:prepare release:clean` |
| Dry Run Goals and Options | `-Dmaven.test.skip=true -DdryRun=true release:prepare` |

I have created an ssh key pair for the linux user jenkins (running the jenkins build server). I have then uploaded the respective public key into my github account. Also I manually tested the connection from the command line.

In order to convince Jenkins to push the changed poms back into the git repository, I needed to add an additional behavior `Check out to specific branch` with the branch name `master` to work around an issue (`Git fatal: ref HEAD is not a symbolic ref`). See also this [post on Stackoverflow](http://stackoverflow.com/questions/20351051/git-fatal-ref-head-is-not-a-symbolic-ref-while-using-maven-release-plugin).

---

**Note:** The maven-release-plugin used as a transitive dependency from the spring-boot-parent pom did not work in my case. The plugin goal `release:prepare` did not commit the changed poms (while still committing and pushing the tag). An upgrade to the currently newest version (2.5.3) resolved this issue.

----

## Sonar Job

A second job runs the static code analysis for Sonar:

| Setting | Value |
| ------- | ----- |
| Project Name | SciPaMaTo-Sonar |
| Project URL | https://github.com/ursjoss/scipamato/ |
| POM | implementation/scipamato/pom.xml |
| Goals and Options | clean org.jacoco:jacoco-maven-plugin:prepare-agent install -Psonar-coverage sonar:sonar |

[[pics/sonar.png|alt=Sonar Dashboard]]