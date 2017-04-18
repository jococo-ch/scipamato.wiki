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