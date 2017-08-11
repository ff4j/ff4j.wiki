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

Operations to admnistrate features are available through a REST API. The REST API expose its swagger contract to allow easy integration with Javascript or mobile applications. Using SwaggerUI we provide a browsing documentation here (cannot test): [http://ff4j.org/rest-api](http://ff4j.org/rest-api)

There are 3 implementations of this REST API (Jersey1x, Jersey2x and SpringMVC) you can pick the one you want depending on the current dependencies of your application. In the SpringBoot started we chose the SpringMVC.

To make the Servlet Api available please follow the steps

### Jersey1x

Please find here the workflow to expose REST API using the Jersey1x implementation.

 - Create a class extending `org.ff4j.web.api.FF4JApiApplication` and implement the 2 methods
(sample here https://github.com/clun/ff4j-samples/blob/master/ff4j-demo/src/main/java/org/ff4j/demo/SimpleFF4JJerseyApplication.java)

```java
public class SimpleFF4JJerseyApplication extends FF4JApiApplication implements FF4jProvider {

    private FF4j ff4j = null;
    
    private ApiConfig apiConfig = null;
    
    /** {@inheritDoc} */
    @Override
    public FF4j getFF4j() {
        if (ff4j == null) {
            // init FF4J from spring, static, singleton as you wish
        }
        return ff4j;
    }

    /** {@inheritDoc} */
    @Override
    protected ApiConfig getApiConfig() {
        if (apiConfig == null) {
            apiConfig = new ApiConfig(getFF4j());
            apiConfig.setDocumentation(true);

            // Optional
            apiConfig.setAuthenticate(true);
            apiConfig.setAutorize(true);
            apiConfig.createUser("admin", "admin", true, true, null);
            apiConfig.createUser("user", "user", true, true,  Util.set("ADMIN", "USER"));
            apiConfig.createApiKey("12345", false, false, Util.set("ADMIN", "USER"));
        }
        
        return apiConfig;
    }
    
```
 - Update the `web.xml`file in order to declare the servlet 
```xml
<servlet>
 <servlet-name>WebAPI</servlet-name>
 <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
 <init-param>
  <param-name>javax.ws.rs.Application</param-name>
  <param-value>org.ff4j.demo.SimpleFF4JJerseyApplication</param-value>
  </init-param>
 </servlet>
<servlet-mapping>
 <servlet-name>WebAPI</servlet-name>
 <url-pattern>/api/*</url-pattern>
</servlet-mapping>
```

For Jersey2x

For SpringMVC

or REST API, something (not standard) is proposed. You can secure with ApiKey of User/Password. In the Api Config object initialization please define expecte ApiKeys.

Securing accesses to API

//[..] ff4j definition

ApiConfig apiCfg= new ApiConfig(ff4j);
apiCfg.setAuthenticate(true);
apiCfg.setAutorize(true);

// Sample to Create APIKey
boolean aclAllowRead = true;
boolean aclAllowWrite = true;
Set < String > setofRoles = new HashSet<>();
setofRoles .add("USER");
setofRoles .add("ADMIN");
apiCfg.createApiKey("sampleAPIKey1234567890", aclAllowRead , aclAllowWrite , setofRoles );

// Sample to Create User/password
apiCfg.createUser("myLogin", "myPassword", aclAllowRead , aclAllowWrite , setofRoles );
Sample here : https://github.com/clun/ff4j/blob/master/ff4j-webapi-jersey2x/src/test/java/org/ff4j/web/api/test/it/SecuredJersey2Application.java

Accessing the secured API :

FF4j ff4jClient = new FF4j();
ff.setFeatureStore(new FeatureStoreHttp("http://localhost:9998/ff4j", "apiKey"));
Securing WebConsole :

WebConsole does not provide anything by itself, as it's a single servlet, the authentication must be handle aside. Spring securtiy indeed is a good candidate but any Servlet security mecanism is correct : Filter or security constraints in web.xml are ok to me. If you implement something reusable I would be happy to integrate to the solution.

Please here an architecture consideration. You should not declared the web console in each application. Why not defining a dedicated backend application to handle toggling in a single place like below

### Settings

- Jersey1x
- Jersey2x
- SpringMVC

### Security