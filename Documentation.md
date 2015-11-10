# Annotation processor

Magic happens when JAX-RS Linker JAR is added into the classpath of your application.
Its annotation processors will kick in at compile-time, whenever one of the supported annotations are supported.

## Bootstrap!

### Dependency management

JAX-RS Linker is available in Maven Central and its snapshots are also made available.

#### Released version

For Maven users, just append:

```xml
<dependency>
   <groupId>fr.vidal.oss</groupId>
   <artifactId>jax-rs-linker</artifactId>
   <version>${latest.version}</version>
</dependency>
```

Where [`${latest.version}`](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22fr.vidal.oss%22%20AND%20a%3A%22jax-rs-linker%22) refers to the latest available version of JAX-RS Linker on Maven Central.

If you do not use any build tool, you can still grab the correct JAR from the previous link.

#### Snapshot version

If you feel adventurous, you can actually depend on a SNAPSHOT version of JAX-RS Linker.
You'll need a bit more configuration, though. For Maven users, this can be done as follows in your project POM file:

```xml
<repositories>
   <repository>
      <id>jax-rs-linker-repo</id>
      <name>JAX-RS Linker SNAPSHOT repository</name>
      <layout>default</layout>
      <releases>
         <enabled>false</enabled>
      </releases>
      <snapshots>
         <enabled>true</enabled>
      </snapshots>
      <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
   </repository>
</repositories>
```

### JAX-RS configuration with `@ExposedApplication`

There are various ways to bootstrap an JAX-RS application.
`@ExposedApplication` comes with JAX-RS Linker and serves to detect the declared context path.

Here are the possible configuration states of your application and the steps to follow for each.

#### `javax.ws.rs.core.Application` subclass and `web.xml`

If your application defines servlet mappings via a `web.xml` file, you must annotate your [Application](https://docs.oracle.com/javaee/6/api/javax/ws/rs/core/Application.html) subclass with the servlet handling your API requests:

```java
package my;

import fr.vidal.oss.jax_rs_linker.api.ExposedApplication;
import javax.ws.rs.core.Application;

@ExposedApplication(servletName = "my.Configuration")
public class Configuration extends Application {
   // [...]
}
```

`my.Configuration` is declared in `web.xml` as follows:

```xml
    <servlet>
        <servlet-name>my.Configuration</servlet-name>
    </servlet>
    <servlet-mapping>
        <servlet-name>my.Configuration</servlet-name>
        <url-pattern>/my/url/pattern/*</url-pattern>
    </servlet-mapping>
```

#### `javax.ws.rs.core.Application` subclass only

In case you do not use any `web.xml`, the required configuration remains very similar to the one in the previous section. In such a scenario, `@ExposedApplication` processor detects the sibling `@ApplicationPath` annotation. Therefore, you do not need to specify any attribute to `@ExposedApplication`.

Your `Application` subclass should look like:

```
package my;

import fr.vidal.oss.jax_rs_linker.api.ExposedApplication;
import javax.ws.rs.ApplicationPath;
import javax.ws.rs.core.Application;

@ApplicationPath("/my/url/pattern/*")
@ExposedApplication
public class Configuration extends Application {
   // [...]
}
```

#### `web.xml` only

In most legacy applications, there is only a `web.xml` file, such as:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://www.w3.org/2001/XMLSchema"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         version="3.1"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd">

    <servlet>
        <servlet-name>javax.ws.rs.core.Application</servlet-name>
    </servlet>
    <servlet-mapping>
        <servlet-name>javax.ws.rs.core.Application</servlet-name>
        <url-pattern>/my/url/pattern/*</url-pattern>
    </servlet-mapping>
</web-app>
```

In such a scenario, you'll need to annotate the package where your JAX-RS resources lie.
Say resource live in `com.acme.resources`, you'll need to write a `package-info.java` file in `/com/acme/resources` with the following contents:

```java
@ExposedApplication(servletName = "javax.ws.rs.core.Application")
package com.acme.resources;

import fr.vidal.oss.jax_rs_linker.api.ExposedApplication;
```

## Declare!

### `@Self`

### `@SubResource`

## Link!