# Application Resource Configuration

Most of the web application/server configuration is done by implementing the `WebServerConfiguration` interface.  It is defined as below:

    public interface WebServerConfiguration {
        public int getPort();
        public String getContextRoot();
        public Collection<Class> getProviderClasses();
        public Collection<Class> getResourceClasses();
        public String getBindAddress();
    }

When you implement this interface, the class should be a CDI bean, preferrably `@ApplicationScoped` that must be annotated `@ApplicationConfig`.  This class will be used to wire up a new instance of the web server based on the configuration provided.  These application resources should be publically accessible, so the bind address should be externally listening.

## I can't hard code my configuration.

I know exactly what you're thinking.  A POJO for configuration?  It's all about type safety in this library.    It's up to you how you may want to populate this POJO with the necessary configuration.  There are some recommendations on how to load them, but it's ultimately up to you how to configure your system, I don't want to make assumptions.

### Roll your own

This is the most straight forward.  Read a file from within your JAR, or on the file system and read the properties.  The `getters` provided here can wrap properties in that file.

### Apache DeltaSpike

Apache DeltaSpike has two features, one more robust than the other, to aid with configuration.

1. [Apache DeltaSpike Configuration](http://deltaspike.apache.org/configuration.html)
2. [Apache DeltaSpike Resource Loading](http://deltaspike.apache.org/core.html#external-resource-loading)

