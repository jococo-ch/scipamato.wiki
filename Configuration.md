# Configuration

You can provide a configuration file ```application.properties``` and put it in the same directory where your ```sipamato.jar``` resides.

The properties are of the following form:

```
specific.property.name=value
```

Any line starting with the hash (```#```) is considered a comment. You can find a full sample ```application.properties``` at the end of the page.


## Application specific settings

* ```sipamato.brand```: The brand name of the application. (default: SiPaMaTo)
* ```sipamato.localization.default```: The default localization for the user interface (default: ```de```, currently also supported ```en```)
* ```sipamato.paper.number.minimum-to-be-recycled```: The lowest number SiPaMaTo will consider for new papers (in case of gaps). I.e. any number below the defined value would not be recycled in case of gaps. Set this in order to either create a gap by using a higher number than the currently highest assigned number. Or to prevent SiPaMaTo from filling gaps in a lower range and only recycle free numbers in the high ranges.
* ```wicket.external.agilcoders.bootstrap.theme```: The look and feel of the application. SiPaMaTo can use the themes provided by [Bootswatch](http://bootswatch.com/), the default theme is ```cerulean```. Other options, e.g. cosmo, cyborg, darkly, flatly, journal, lumen, paper, readable, sandstone, simplex, slate, solar, spacelab, superhero, united, yeti.


## Web Server Settings

* ```server.port```: defines the port the application server listens on (default: 8080)

## Logging

* ```logging.file```: location of your log file (default: log/sipamato.log)
* ```loggin.level.root```: root log level, e.g. DEBUG, INFO, WARN (default: INFO)
* ```loggin.level.ch.difty```: log level for specific package (here e.g. ch.difty.*)

## Database profile

In order to specify the database for which the jar has been compiled, you can set the spring.profile in the configuration file (```postgres``` or ```h2```). See the [[Operations]] section for more details.

```
spring.profiles.active=postgres
```

## Example application properties

The following example provides the default values (except the database profile!). There's no need to use this specific version. But you can use it as a template to change specific values to configure your preferred choices.

```
#
# Application specific settings
#
##################################

# Brand name of  the application
sipamato.brand=SiPaMaTo
# Default Localization [en, de]
sipamato.localization.default=de
# Lowest paper number that can be recycled in case of gaps
sipamato.paper.number.minimum-to-be-recycled=30

# Look and Feel: Bootstrap Theme - see http://bootswatch.com/
wicket.external.agilcoders.bootstrap.theme=cerulean


#
# Web Server Settings
#
########################

# Port exposing the application, i.e. 8080 -> http://localhost:8080/
server.port=8080


#
# Logging specification
#
###########################

logging.file=log/sipamato.log
logging.level.root=INFO

#
# Database Technology
#
###########################
spring.profiles.active=postgres
```