# List of Modules

Hammock is designed around a modular system for bringing in dependencies.  It ensures that you have the right stuff available when you need it, and doesn't bring in unnecessary components.

## Core

Hammock core (`ws.ament.hammock:hammock-core`) is really just configuration.  For now, it simply provides the configuration of CLI arguments for you if you need it.

## Servlet Containers

There are two Servlet Containers available as of now, Undertow (`ws.ament.hammock:web-undertow`) and Jetty (`ws.ament.hammock:web-jetty`).  There is also a `ws.ament.hammock:web-spi` which handles the actual integration of the web server into the runtime.  You should only have one of these on your classpath.

## JAX-RS Runtimes

JAX-RS runtimes depend on having a servlet container available.  If none are on the path, they won't be loaded.  There are two JAX-RS runtimes available, RestEasy (`ws.ament.hammock:rest-resteasy`) and CXF (`ws.ament.hammock:rest-cxf`).  Each bring in the required transitive dependencies to operate.

## Utilities

### Security SPI

A very simple Security SPI is available as `ws.ament.hammock:security-spi`.  Assuming you plugin in some basic identity information, it can do role checks, logged in checks for you.  This is designed to be extended and used to access other frameworks, e.g. Shiro or Keycloak.

### CXF Shaded Utility

CXF has some weird packaging requirements.  To avoid it, I created a utility JAR that shades together CXF to avoid extra runtime configuration.  This shading is covered in [packaging](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock#packaging-your-app), but this JAR acts a convenience if you don't want to have to configure this in your application, you can leverage  `ws.ament.hammock:util-cxf-shaded`

### Microprofile Distribution

The Microprofile distribution is a set of dependencies that bring in the required components to run a Microprofile based app - CDI, JAX-RS and JSON-P.  It simply wraps dependencies for Undertow, CXF and Weld for you from Hammock, in addition to the external dependency on Apache Johnzon.  To depend on this, add a dependency on  `ws.ament.hammock:dist-microprofile`