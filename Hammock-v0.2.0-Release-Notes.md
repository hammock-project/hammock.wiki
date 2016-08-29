# Hammock 0.2.0 is now out!

Major changes:
* Added integration for [Metrics](http://metrics.dropwizard.io/) (via [Metrics CDI](https://github.com/astefanutti/metrics-cdi)), [Tomcat](https://tomcat.apache.org), and [SparkJava](http://sparkjava.com/)
* Arquillian integration, to ease testing Hammock based applications
* Added the ability to load multiple property files, and from the command line.
* Full list of tickets resolved can be found on [github](https://github.com/hammock-project/hammock/milestone/2?closed=1).

This releases adds a lot of functionality.  Introducing Arquillian support brings in a lot of the ecosystem.  The other modules help round out some other critical framework support.

A note on Tomcat.  While its included, I would consider it a beta component.  There's still refinement required on how it works.  It will work with JAX-RS frameworks, or anything that registers a servlet.  Filter only support is not quite there yet.

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)