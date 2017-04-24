# Brave Integration

Brave Integration is provided in a separate module.  There's actually no core Hammock dependencies, so you could just use the JAR in your standard application without bringing in the rest of Hammock.

```
<dependency>
    <groupId>ws.ament.hammock</groupId>
    <artifactId>util-brave</artifactId>
    <version>1.3</version>
</dependency>
```

Brave integration requires you to provide two injection points:
- an instance of `Brave` that is configured based on your needs.
- an instance of `SpanNameProvider` that can parse the underlying request.

You can use producers for both.

## Compatibility

The integration assumes you can leverage a JAX-RS implementation that supports looking up `Feature` implementations as CDI beans.  The default implementation is `ws.ament.hammock.brave.SimpleExtension` if you need to manually register it.