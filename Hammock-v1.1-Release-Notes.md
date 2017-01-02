# Hammock 1.1 Release Notes

## Major changes
* Introduce a set of coordinates to leverage [Apache OpenWebBeans](http://openwebbeans.apache.org/) as your CDI runtime
 * This introduces two modules, `bootstrap-weld` and `bootstrap-owb` for CDI support
 * The `microprofile` distribution has been updated to include `bootstrap-weld`.  A new `dist-microprofile-cochise` has been introduced to leverage all Apache components.
 * All modules now use Arquillian to test, Travis has been updated to test all configurations.
* All web containers are now using a shard test framework to verify functionality is the same across the board.  Each needs to activate the tests they're running.
* REST URIs are now fully configurable
 * Adding `@ApplicationPath` to your JAX-RS applications works and is tested in all containers.
 * Modifying the property `rest.uri.path` will now override the servlet mapping.
   * RestEasy & Jersey use application path == servlet mapping approach, in which case the JAX-RS annotation takes precedence over the configuration value
    * CXF treats them separate settings and both features can coexist.
* Jetty & Jersey now work together.  This includes jetty parsing all init params.

## Backwards Compatibility issues
* If you were previously leveraging Hammock Core to do your bootstrap, you now need to explicitly include either `bootstrap-weld` or `bootstrap-owb`
* If you were not using JPA support before, `bootstrap-weld` now includes core JPA support, the processing of `@PersistenceUnit` and `@PersistenceConext` annotations.  This is to match OWB which provides this support out of the box.
* Flyway support has been move out of JPA, and is now its own standalone `util-flyway` module.
* The CXF shaded JAR is no longer distributed.  Please refer to the requirements of your packaging.

## Getting Started

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)

## Old Releases

To see old release information, go to [[OldReleases|OldReleases]]