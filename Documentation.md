## Annotation processor

Magic happens when JAX-RS Linker JAR is added into the classpath of your application.
Its annotation processors will kick in at compile-time, whenever one of the supported annotations are supported.

## API

### `@ExposedApplication`

There are various ways to bootstrap a JAX-RS application.
`@ExposedApplication` comes with JAX-RS Linker and serves to detect the declared context path.

#### `javax.ws.rs.core.Application` subclass and `web.xml`

If your application defines servlet mappings via a `web.xml` file, you must annotate your [Application](https://docs.oracle.com/javaee/6/api/javax/ws/rs/core/Application.html) subclass with the servlet handling your API requests:

```java
package my;

import javax.ws.rs.core.Application;

@ExposedApplication(servletName = "my.Configuration")
public class Configuration extends Application {
}
```

`my.Configuration` is declared in `web.xml` as follows:

```xml
    <servlet>
        <servlet-name>my.Configuration</servlet-name>
    </servlet>
    <servlet-mapping>
        <servlet-name>my.Configuration</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
```

#### `javax.ws.rs.core.Application` subclass only

#### `web.xml` only

### `@Self`

### `@SubResource`