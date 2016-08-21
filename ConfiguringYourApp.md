# Application Configuration With Apache DeltaSpike

[Apache DeltaSpike](https://deltaspike.apache.org) is a CDI utility library, featuring some configuration support.

Currently, processing CLI args is not supported in Hammock.  See also https://github.com/hammock-project/hammock/issues/5, however they are available as injectable resources, see also https://docs.jboss.org/weld/reference/2.3.4.Final/en-US/html/environments.html#_cdi_se_module

You have two ways of configuring via DeltaSpike, out of the box.  More are to come.

## Classpath Properties

On your classpath, you can add a `META-INF/apache-deltaspike.properties`  which contains the configuration entries:

* `webserver.port` - the listener port
* `file.dir` - the location to read static files from

## Custom Property Sources

You can implement any number of custom config sources for your application.  One easy way, if you're pointing to a local file, is to extend from `PropertiesConfigSource` and point to your configuration file, either on the classpath or on the file system.

You can also register the `CLIPropertySource` with your own `Properties` instance.  Full Details available at https://deltaspike.apache.org/documentation/core.html#DeltaSpikeConfiguration

Looking for more? There are [more modules available](https://github.com/hammock-project/hammock/wiki/Modules) or [get to testing](https://github.com/hammock-project/hammock/wiki/TestingYourService)