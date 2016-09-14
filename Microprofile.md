# Microprofile Distribution

The Microprofile distribution is a set of dependencies that bring in the required components to run a Microprofile based app - CDI, JAX-RS and JSON-P.  It simply wraps dependencies for Undertow, CXF and Weld for you from Hammock, in addition to the external dependency on Apache Johnzon.  To depend on this, add a dependency on  `ws.ament.hammock:dist-microprofile`