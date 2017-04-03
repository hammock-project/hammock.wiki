# Hammock 1.2 Release Notes

## Major changes
* Introduce a set of coordinates to leverage [JBoss Weld 3](http://weld.cdi-spec.org/) as your CDI runtime ([#71](https://github.com/hammock-project/hammock/issues/71))
 * This is considered a preview feature, and will become the default `dist-microprofile` in 1.3, when Weld 3 is final.
* The container will now automatically discover classes annotated `@WebServlet` or `@WebFilter` ([#75](https://github.com/hammock-project/hammock/issues/75) / [#76](https://github.com/hammock-project/hammock/issues/76))
* Servlets and Filters now support configurable URL patterns, using `${variable.name}` as a syntax. ([#79](https://github.com/hammock-project/hammock/issues/79))
* Tomcat has been upgrade to `9.0.0.M19` to leverage a patch fix around asynchronous bootstrap.  It also brings a preview to Servlet 4 features. ([#78](https://github.com/hammock-project/hammock/issues/78))
* `StartWebServer` is done in the `AfterDeploymentValidation` phase instead of as a part of the start of `Application Context`, to provide better error handling on start up. ([#78](https://github.com/hammock-project/hammock/issues/78))
* On start up, if the bind address is `0.0.0.0` log the system host name instead of the raw address (which is invalid) ([#72](https://github.com/hammock-project/hammock/issues/72))
* Introduce `Unmanageable` classes as a base utility for dealing with programmatic `@Dependent` scoped beans ([#80](https://github.com/hammock-project/hammock/issues/80))

## Backwards Compatibility issues
* No major changes, however various libraries were upgrade to major versions.

## Getting Started

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)

## Old Releases

To see old release information, go to [[OldReleases|OldReleases]]