# Hammock 0.3.0 is now out!

Major changes:
* Implemented initial JPA Support (Thanks to #23 and Antoine Sabot-Durand)
* Library Upgrades - Weld 2.4, Apache Johnzon 0.9.5, Undertow 1.4.2
* Full list of tickets resolved can be found on [github](https://github.com/hammock-project/hammock/milestone/5?closed=1).

The focus this time was on stability and documentation.  You'll see that [Hammock Examples](https://github.com/hammock-project/hammock-examples) exists to demonstrate how to use Hammock.  This will be expanded upon further as time goes on.

## Microprofile

This release was also intended to coincide with the official 1.0 of [Microprofile](http://microprofile.io).  Hammock was lucky to be one of the first six implementations, and with the upgrade to Weld 2.4 now weighs in at 10 MB for a shaded deployment.  Obviously, mileage will vary, for instance Hibernate adds 6 MB to your deployment.

## Getting Started

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)

## JavaOne 2016

Don't forget to learn about Hammock & Microprofile at my conference session at JavaOne this Monday [BootEE - Creating Lightweight Services with Java EE](https://oracle.rainfocus.com/scripts/catalog/oow16.jsp?event=javaone&search=CON5484&search.event=javaone)