# Referencing

Hammock is made available through Maven Central.  You can add it to your project as a dependency:

    <dependency>
        <groupId>ws.ament.hammock</groupId>
        <artifactId>hammock-core</artifactId>
        <version>0.0.2</version>
    </dependency>

After which, 

You can use the Maven Assembly plugin to bring all of your dependencies in as an exploded directory.  Here's an example assembly:

     <assembly xmlns="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	  xsi:schemaLocation="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.2 http://maven.apache.org/xsd/assembly-1.1.2.xsd">
	  <id>bin</id>
	  <formats>
	    <format>dir</format>
	  </formats>
	  <includeBaseDirectory>true</includeBaseDirectory>
	  <dependencySets>
	    <dependencySet>
	      <includes>
               <include>*:*</include>
	      </includes>
	      <outputDirectory>lib</outputDirectory>
	    </dependencySet>
	  </dependencySets>

From this assembly, you can then run

`java -cp "lib/*" org.jboss.weld.environment.se.StartMain`

which will start up the application.