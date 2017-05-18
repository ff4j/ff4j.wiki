All elements presented in this page are provided through the `ff4j-web` module. You need to add this dependency to your `pom.xml` file.

```xml
<dependency>
 <groupId>org.ff4j</groupId>
 <artifactId>ff4j-web</artifactId>
 <version>${current_ff4j_version}</version>
</dependency>
```

## Web Console
FF4J provides you some servlets to generate web pages in order to administrate features, properties and events at runtime. You need to declare the servlet in the `web.xml` for J2E webapp or declare the servlet as a bean for spring-boot based applications. Here are the step to proceedd.

### Provide a `FF4jProvider`
First, you must provide a `FF4JProvider`. It's a way to inject an instance of the `FF4J` class in the target servlet _(not every application use the inversion of control pattern)_. You can here find a sample.

```java
package org.ff4j.sample;
import org.ff4j.FF4j;
import org.ff4j.web.api.FF4JProvider;

public class DummyFF4JProvider implements FF4JProvider {
 
    private final FF4j ff4j;
    
    /** Required as the provider will be instanciated with Reflect. */
    public MyFF4jProvider() {
        // Or use a Singleton class you created
        ff4j = new FF4j("ff4j.xml");
    }
  
    /** The real method expected by Interface FF4JProvider  */
    public FF4j getFF4j() { return ff4j; }
}
```

### Declare the servlet (up to 1.6)

If you use a J2E application, edit your `web.xml` file in the following way:
```xml
 <servlet>
  <servlet-name>ff4j-console</servlet-name>
  <servlet-class>org.ff4j.web.embedded.ConsoleServlet</servlet-class>
  <init-param>
   <param-name>ff4jProvider</param-name>
   <param-value>org.ff4j.sample.DummyFF4JProvider </param-value>
  </init-param>
  <load-on-startup>1</load-on-startup>
 </servlet>
 
 <servlet-mapping>
   <servlet-name>ff4j-console</servlet-name>
   <url-pattern>/ff4j-console</url-pattern>
  </servlet-mapping>
```

You should be able to display something like:
![First Console](http://ff4j.org/wiki/console-before-1.6.png)
### Declare the servlet (@Since 1.6)

```xml
<servlet>
 <servlet-name>ff4j-console</servlet-name>
 <servlet-class>org.ff4j.web.FF4jDispatcherServlet</servlet-class>
 <init-param>
  <param-name>ff4jProvider</param-name>
  <param-value>org.ff4j.sample.DummyFF4JProvider</param-value>
 </init-param>
 <load-on-startup>1</load-on-startup>
</servlet>
	
<servlet-mapping>
 <servlet-name>ff4j-console</servlet-name>
 <url-pattern>/ff4j-console/*</url-pattern>
</servlet-mapping>
```
You will get something like:
![New Console Home](http://ff4j.org/wiki/console-1.6-home.png)

But with new features:
![New Console Feature](http://ff4j.org/wiki/console-1.6-features.jpg)

And new screens:
![New Console Monitoring](http://ff4j.org/wiki/console-1.6-monitoring.png)

## TagLib


[Taglib]() are tags to override default behaviour and generate custom parts in all kind of JSP pages. The most know are [JSTL]() or [Spring-Security]()
or in older ages [struts](). In feature toggle that can be use to show and hide part of the views/screen base on status of a feature. 

Taglibs are defined in a XML file named tld (here for ff4j) and a related namespace. The namespace reference file must be included in the JSP where you use tags. In can
be the first line of JSP with import command on included in dedicated JSP (ex:header.jsp) where you will found all the definition.

FF4j taglib is defined in the `ff4j-web` module.

```xml
<%@ taglib prefix="ff4j" uri="http://www.ff4j.org/taglibs/ff4j" %>
<!-- First Line -->
```

Add to the JSP the Taglib definition (could be wrapped in includes if using sitemesh)


Use the taglib in the JSP :

```xml
<ff4j:enable featureid="myID">
  This code is displ	yed onlyif the myId is UP
</ff4j:enable>

<ff4j:disable featureid="myID">
  This code is displ	yed onlyif the myId is DOWN
</ff4j:disable>
```

## Thymeleaf
Thymeleaf

## REST Api

### Overview

Operations to admnistrate features are available through a REST API. They can be used by Javascript or mobile applications to check feature status and toggle. The documentation is available in [http://ff4j.org/rest-api](http://ff4j.org/rest-api/]

### Settings

- Jersey1x
- Jersey2x
- SpringMVC

### Security