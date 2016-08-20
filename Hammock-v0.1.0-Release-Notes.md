# Hammock 0.1.0 is now out!

Major changes:
* Added a new CXF module
* Added a new distribution based on Microprofile.io
* Refined `StartWebServer` so that it's a CDI extension.  Your HTTP listener is now available as a result of `AfterDeploymentValidation`

With the introduction of CXF as a REST implementation (still based on JAX-RS), there's an important point about its dependencies.  You'll find a maven artifact `ws.ament.hammock:util-cxf-shaded` which is a shaded dependency of CXF `3.1.6`.  You don't have to use this dependency, but it is preconfigured for CXF.  I built this as CXF has custom files that need to be packaged, which don't fall under standard maven shaded archives.

I also really wanted to get a Tomcat container in this release.  However, I think I finally figured out what was happening.  I've raised [WELD-2223](https://issues.jboss.org/browse/WELD-2223) as a problem.  Hopefully this will get resolved soon.

To get started, visit [LayingInYourFirstHammock](https://github.com/hammock-project/hammock/wiki/LayingInYourFirstHammock)