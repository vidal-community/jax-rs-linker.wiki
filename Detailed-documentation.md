# Detailed documentation

## Annotation processor

Magic happens when JAX-RS Linker JAR is added into the classpath of your application.
Its annotation processors will kick in at compile-time, whenever one of the supported annotations are supported.

## API

### `@ExposedApplication`

There are various ways to bootstrap a JAX-RS application.
`@ExposedApplication` comes with JAX-RS Linker and serves to detect the declared context path.

#### Configuration subclass and `web.xml`

If your application defines servlet mappings via a `web.xml` file, you must annotate your [Application](https://docs.oracle.com/javaee/6/api/javax/ws/rs/core/Application.html) subclass with the servlet handling your API requests:

```java
@ExposedApplication(servletName = "my.Application.subclass")
public class Configuration extends Application {
}
```

`my.Application.subclass` is declared in `web.xml` as follows:

```xml
    <servlet>
        <servlet-name>fr.vidal.oss.jax_rs_linker.it.jersey.Configuration</servlet-name>
    </servlet>
    <servlet-mapping>
        <servlet-name>fr.vidal.oss.jax_rs_linker.it.jersey.Configuration</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>
```

#### Configuration subclass only

#### No Configuration subclass

### @Self

### @SubResource