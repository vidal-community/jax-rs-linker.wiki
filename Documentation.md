# JAX-RS Linker in action

## Why would I need this?

[JAX-RS](https://jax-rs-spec.java.net/) specification has been around for [almost a decade](https://jsr311.java.net/history.html). While the implementations offer good support for writing API, we cannot say the same (to the best of our knowledge) regarding hypermedia support.

For instance, the [declarative hyperlinking](https://jersey.java.net/documentation/latest/user-guide.html#declarative-linking) feature of [Jersey](https://jersey.java.net) is interesting but requires quite a lot of specific code for information (mostly) already known at compile-time!

JAX-RS Linker (JRL) tries to solve this by offering a very thin API over JAX-RS and relying on the existing JAX-RS metadata.

While it works for most scenarios, if you declare your resources programmatically (with Jersey's [ResourceBuilder](https://jersey.java.net/documentation/latest/user-guide.html#resource-builder) for instance), JRL won't work. Indeed, JRL processes API mapping annotations (`@Path`, `@GET` ...) at compile time.

## Bootstrap!

### Dependency management

JRL is available in Maven Central (releases and snapshot versions).

#### Released version

For Maven users, just append:

```xml
<dependency>
   <groupId>fr.vidal.oss</groupId>
   <artifactId>jax-rs-linker</artifactId>
   <version>${latest.version}</version>
   <optional>true</optional>
</dependency>
```

Where [`${latest.version}`](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22fr.vidal.oss%22%20AND%20a%3A%22jax-rs-linker%22) refers to the latest available version of JRL on Maven Central.

If you do not use any build tool, you can still grab the correct JAR from [there](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22fr.vidal.oss%22%20AND%20a%3A%22jax-rs-linker%22).

#### Snapshot version

If you feel adventurous, you can actually depend on a SNAPSHOT version of JRL.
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
`@ExposedApplication` comes with JRL and serves to detect the declared context path.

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

Now that JAX-RS Linker knows how to properly create links, it's time to declare them in your application!
Links come in two flavors: `@Self` and `@SubResource`.

### `@Self`

As you may have guessed, `@Self` denotes the canonical API of a JAX-RS resource. 

`@Self` is mandatory on every JAX-RS resource you need to link *from*.
There must be exactly one resource method annotated with `@Self` on such classes.

Here is an example:

```java
package com.acme.resource;

import fr.vidal.oss.jax_rs_linker.api.Self;

@Path("/foo")
public class FooResource {

   @GET
   @Self
   public Response searchFoo(@QueryParam("q") String query, 
                         @BeanParam Paging paging) {

      // [...]
   }

}
```

Once compilation is done, you can access `com.acme.resource.FooResourceLinker#self()` (more on that later). The link would resemble something like `/my/url/pattern/foo` (`/my/url/pattern` comes from the configuration sections).

Please note that if you declare another alternative API related to the same resource, you cannot declare another `@Self` but rather declare a `@SubResource`.

### `@SubResource`

`@SubResource` denotes alternative API within a resource, most often linking to other resources. 
`@SubResource` bears one mandatory attribute of type `Class<?>` which is the type of the linked resource. There can be **only one annotation** `@SubResource` with a given type within a resource. If you have several APIs related to a resource within a given resource, the section on qualifier will explain how to proceed.

Following up the previous example, let's say you have Foo and `com.acme.resource.BarResource`. If you declare an API that describes `Bar` elements found via some a `Foo`  element, `@SubResource` comes in handy:

```java
package com.acme.resource;

import fr.vidal.oss.jax_rs_linker.api.Self;
import fr.vidal.oss.jax_rs_linker.api.SubResource;

@Path("/foo")
public class FooResource {

   @GET
   @Self
   public Response searchFoo(@QueryParam("q") String query, 
                         @BeanParam Paging paging) {

      // [...]
   }

   @GET
   @Path("/{id}/bar")
   @SubResource(com.acme.resource.BarResource.class)
   public Response searchBarFromFoo(@PathParam("id") long fooId) {

      // [...]
   } 

}
```

After compilation, you can access `com.acme.resource.FooResourceLinker#relatedBarResource`. The link would resemble something like `"/my/url/pattern/foo/{id}/bar"` (`"/my/url/pattern"` comes from the configuration sections).

#### `@SubResource` qualifier

As mentioned previously, there cannot be several `@SubResource` related to a given resource within the same class... unless you use qualifiers:

```java
package com.acme.resource;

import fr.vidal.oss.jax_rs_linker.api.Self;
import fr.vidal.oss.jax_rs_linker.api.SubResource;

@Path("/foo")
public class FooResource {

   @GET
   @Self
   public Response searchFoo(@QueryParam("q") String query, 
                         @BeanParam Paging paging) {

      // [...]
   }

   @GET
   @Path("/{id}/bar")
   @SubResource(com.acme.resource.BarResource.class)
   public Response searchBarFromFoo(@PathParam("id") long fooId) {

      // [...]
   } 

   @GET
   @Path("/{id}/bar/other")
   @SubResource(value = com.acme.resource.BarResource.class, qualifier = "other")
   public Response searchOtherBarFromFoo(@PathParam("id") long fooId) {

      // [...]
   } 

}
```

Not only will `com.acme.resource.FooResourceLinker#relatedBarResource` (`"/{id}/bar"`) be generated but also `com.acme.resource.FooResourceLinker#relatedBarResourceOther` (`"/{id}/bar/other"`).

## Link!

If the application has properly compiled, `com.acme.resource.FooResourceLinker`, `com.acme.resource.FooResourcePathParameters` and `com.acme.resource.BarResourceLinker` should have been generated and compiled as well.

Let us now develop and focus on `FooResource#searchBarFromFoo`:

```java

   /*
    * [...]
    */
   
   @Inject
   public FooResource(FooRepository fooRepository) {
      this.fooRepository = fooRepository;
   }

   /*
    * [...]
    */

   @GET
   @Path("/{id}/bar")
   @SubResource(com.acme.resource.BarResource.class)
   public Response searchBarFromFoo(@PathParam("id") long fooId) {
      Bar bar = fooRepository.findBar(fooId);
      // don't do this at home, this is done this way for "brevity" ;-)
      return Response.ok(String.format(
         "<?xml version=\"1.0\" encoding=\"utf-8\"?>\n" +
         "<feed xmlns=\"http://www.w3.org/2005/Atom\">\n" +
         "   <title>Bar feed</title>\n" +
         // FIRST LINK HERE
         "   <link rel=\"self\" type=\"application/atom+xml\" href=\"%s\"/>\n" +
         "   <updated>2015-11-12T00:00:00Z</updated>\n" +
         "   <author>\n" +
         "      <name>VIDAL</name>\n" +
         "   </author>\n" +
         "   <id>super-feed-id</id>\n" +
         "   <entry>\n" +
         "      <title>This is a simplistic Atom entry example</title>\n" +
         // SECOND LINK HERE
         "      <link rel=\"alternate\" type=\"application/atom+xml\" href=\"%s\" title=\"BAR\" />\n" +
         "      <id>super-entry-id</id>\n" +
         "      <updated>1986-03-04T00:00:00Z</updated>\n" +
         "      <summary>Bar: barbare à barre ?</summary>\n" +
         "   </entry>\n" +
         "</feed>",
         FooResourceLinker.fooResourceLinker()
            .relatedBarResource()
            // for fooId=42, this will yield "/my/url/pattern/foo/42/bar"
            .replace(FooResourcePathParameters.ID, fooId)
            .value(),
         // let's assume `BarResource` defines a `@Self` JAX-RS method (with an "id" parameter)
         // this also means
         BarResourceLinker.barResourceLinker()
            .relatedBarResource()
            // for bar.getId()=4242, this will yield "/my/url/pattern/bar/4242"
            .replace(BarResourcePathParameters.ID, bar.getId())
            .value()
      ));
   }
```

`@QueryParam` annotations are also parsed (from [`@BeanParam`](https://dzone.com/articles/new-jax-rs-20-%E2%80%93-beanparam) as well, just like `@PathParam`) and generate enums such as `FooResourceQueryParameters` to be used in `append` calls (instead of the above `replace`).

## Conclusion

JAX-RS Linker gives you the programmatic power to retrieve your declared API hyperlinks in a typesafe way with no runtime penalty!