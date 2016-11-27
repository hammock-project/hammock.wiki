# Flyway Integration

Along with JPA support, Flyway integration is provided by Hammock.  A CDI bean will be installed when Flyway is found on the classpath and the JPA module is leveraged.  On application startup (in the `AfterBeanDiscovery` phase), the life cycle methods defined by `flyway.execute` will be run against the flyway instance.  By default, `migrate` is run.  The methods are executed in the order defined by this configuration.

Flyway integration is purely based on configuration.  Any `flyway.*` property discovered in your configuration will be applied to the Flyway object.

Flyway integration is provided by the `jpa-core` module.  It will only be activated if you have `flyway-core` on your classpath.  This component provides an injection target for `@Inject Flyway flyway`