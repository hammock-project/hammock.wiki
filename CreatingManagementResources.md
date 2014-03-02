For information on general application configuration, go to [[CreatingApplicationResources|CreatingApplicationResources]]

# Creating Management Resources

Similar to application level, you can configure a management port for running management type operations - garbage collection, uptime, database connectivity, thread usage etc.  As the framework matures we'll add some built in management resources.

In order to create a management interface, you must implement `WebServerConfiguration` annotated `@ManagementConfig`.

## Annotations to Separate classes

You can use the `@ManagementResource` annotation to indicate a resource (provider or JAX-RS resource) is meant to be deployed only for management.  Within your management configuration, you can choose to look up those resources separately from your application.  The CDI Extension was updated to differentiate the two.  Separate getters exist, 

    @Override
    public Collection<Class> getProviderClasses() {
        return classScannerExtension.getManagementProviders();
    }

    @Override
    public Collection<Class> getResourceClasses() {
        return classScannerExtension.getManagementResources();
    }

So that you can look only at these resources.