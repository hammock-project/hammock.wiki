# Hammock 1.0 is now out!

Major changes:
* Compatibility with Apache Tomcat has been fixed.  The web container is now started after the CDI container is started.
* Weld has been upgraded to 2.4.1, fixing some issues with groovy and CXF compatibility.
* SSL support has been enabled for all three webservers - Tomcat, Jetty and Undertow thanks to [irimia-dragos](https://github.com/irimia-dragos)
* Created a new RabbitMQ module

Known Issues:
* Jetty + Jersey does not work currently, see [#61](https://github.com/hammock-project/hammock/issues/61)

## Getting Started

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)