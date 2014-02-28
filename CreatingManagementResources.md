For information on general application configuration, go to [[CreatingApplicationResources|CreatingApplicationResources]]

# Creating Management Resources

Similar to application level, you can configure a management port for running management type operations - garbage collection, uptime, database connectivity, thread usage etc.  As the framework matures we'll add some built in management resources.

In order to create a management interface, you must implement `WebServerConfiguration` annotated `@ManagementConfig`.