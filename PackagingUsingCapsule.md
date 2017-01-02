# Capsules

Capsule based packaging works as well.  You can add this plugin to your build

```
<plugin>
    <groupId>com.github.chrischristo</groupId>
    <artifactId>capsule-maven-plugin</artifactId>
    <version>1.4.3</version>
    <configuration>
        <appClass>ws.ament.hammock.Bootstrap</appClass>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>build</goal>
            </goals>
       </execution>
    </executions>
</plugin>
```

And your build will now leverage Capsule instead of a shaded JAR.  Please however note that:

* You shouldn't use any shaded JARs, this includes `util-cxf-shaded`
* The package size is actually much larger with Capsule than with Maven Shaded, see also https://github.com/chrisdchristo/capsule-maven-plugin/issues/53