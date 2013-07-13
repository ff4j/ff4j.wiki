## Introduction

FF4J (Feature Flipping for Java) implements the [Feature Toggle] (http://martinfowler.com/bliki/FeatureToggle.html) agile development practice. It allows you to easily enable, disable and test state of features at runtime.

At a glance, what you could expect from this library is :

1. **FeatureFlipping** : Features can be enabled and disabled and runtime. Features are tested in source code through with `if` statements, but also with AOP annotations `@Flip` to override default IoC. (e.g: mock a service at runtime through the web console)
2. **Authorization Management** : Even if the feature is enabled, you can limit its usage to dedicated user group (e.g:last beta feature available only for beta-tester group only)
3. **Custom Flipping Strategies** : Even if the feature is enabled and granted you can limit usage with a custom Flipping strategy (e.g:feature available only use from 9:00am to 18:00am). (_this strategy could also be part of A/B Testing, later version will improve this part_)
4. **Different Stores implementation :** By default the features are loaded from an `ff4j.xml` into memory but you can choose a JDBC store or implement your own.
5. **Web Capabilities** : Dedicated web console with the declaration of a single servlet, and a taglib library

We are done about introducing let's code.

## Tutorial

### Table of Content
1 - [First contact with the API](#first-contact)
<br/>2 - [Building &amp; Filling a FlipStore](#building-filling)
<br/>3 - [Define a FlipStore with Spring](#flipstore-spring)
<br/>4 - [Define a JDBC FlipStore](#flipstore-jdbc)
<br/>5 - [Flipping with AOP](#flipstore-aop)
<br/>6 - _Implement Authorization Management_
<br/>7 - _Web Capabilities_
<br/>8 - _Flipping Strategy_

<a name="first-contact"/>
### First contact with the API
In this first simplest test, we would like to show we can start from almost nothing.

1. Please add the dependency core to your project
```xml
<dependency>
  <groupId>org.ff4j</groupId>
  <artifactId>ff4j-core</artifactId>
  <version>current_version_of_the_component</version>
</dependency>
```

2. Then let's write the following test : 

```java
@Test
public void myFirstTest() {
   
   // Default status disabled
   FF4j.createFeature("someFeature");

   // No FeatureNotFoundException but feature disable
   Assert.assertFalse(FF4j.isFlipped("someFeature"));
}
```
We create a `Feature` which default status is `disable`. When running this snippet got the string `Feature is DOWN !` in the console.

If we didn't explicit create the feature we would raised a `FeatureNotFoundException`. But you can force the autocreation of feature with the following statement in your code : 

```java
FF4j.autoCreateFeature(true);
```

<a name="building-filling"/>
### Building &amp; Filling a FlipStore

Each time a feature is created it's register into a store (default is in-memory). We don't expect you to define your features programmatically each time (can be handful for testing purpose though). You will at least load a configuration file.

1. Please create the following <b>ff4j.xml</b> file in your classpath :

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<features>
 <feature uid="sayHello" enable="true" description="guess what..." />
</features>
```
2. You can then write :

```java
@Test
public void helloTest() {
   Assert.assertTrue(isFlipped("first"));
}
```
Run the test.. it works !
As nothing has been specified the Features are loaded from the default `ff4j.xml` file and stored into memory.

Under the hood what happened is the following statement :

```java
new FF4j(new InMemoryFeatureStore("ff4j.xml"));
```

<a name="flipstore-spring"/>
### Define a FlipStore with Spring

From the beginning we work with static method which is no more natural for us Spring users. Don't worry everything work also pretty well with Spring. (_but `ff4j-core` doesn't rely on Spring itself the only dependency is  `slf4j`)_. Here the following `applicationContext` file.

```xml
<!-- [...] -->
<bean id="ff4j" class="org.ff4j.FF4j" />
```

Not very interesting with default values, let's try to load feature from file `other-feature.xml` this time :

```xml
<!-- [...] -->
<bean id="ff4j" class="org.ff4j.FF4j" >
  <property name="store" ref="ff4.store.inmemory" />
</bean>

<bean id="ff4.store.inmemory" class="org.ff4j.store.InMemoryFeatureStore" >
  <property name="locations" value="other-feature.xml" />
</bean>
```

The test case becomes : 

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations={"classpath:*applicationContext-core-test.xml"})
public class CoreTestSpring {
  @Test
  public void testWithSpring() {
     Assert.assertTrue(FF4j.isFlipped("first"));
   }
}
```

<a name="flipstore-jdbc"/>
### Define a JDBC FlipStore

Features contains in XML files are loaded into memory. The features can then be updated at runtime (create/remove/delete) but when the application is restart all changes are lost. In the same way if the application is distributed on different node of a cluster you would expect to flip a feature for all nodes in the same time. 

For this reason will we define a another `FlipStore`. In the following example I use a DataBase to persist my features.

1. Please add the dependency jdbc to your project
```xml
<dependency>
  <groupId>org.ff4j</groupId>
  <artifactId>ff4j-jdbc</artifactId>
  <version>current_version_of_the_component</version>
</dependency>
```

2. FF4J provide ddl file `schema-ddl.sql` to create expected tables within Database.

```sql
CREATE TABLE FF4J_FEATURES (
  UID     		VARCHAR(50),
  ENABLE  		INTEGER NOT NULL,
  DESCRIPTION 	VARCHAR(255),
  STRATEGY		VARCHAR(255),
  PRIMARY KEY(UID)
);

CREATE TABLE FF4J_ROLES (
  FEAT_UID   VARCHAR(50) REFERENCES FF4J_FEATURES(UID),
  ROLE_NAME    VARCHAR(50),
  PRIMARY KEY(FEAT_UID, ROLE_NAME)
);
```

3. To populate the database I also use a SQL File : `ff-store.sql`

```sql
INSERT INTO FF4J_FEATURES(UID, ENABLE, DESCRIPTION) VALUES('first',  1, 'FisrtJDBC');
INSERT INTO FF4J_FEATURES(UID, ENABLE, DESCRIPTION) VALUES('second', 0, 'SecondJDBC');
INSERT INTO FF4J_FEATURES(UID, ENABLE, DESCRIPTION) VALUES('third',  0, 'ThirdJDBC');
INSERT INTO FF4J_FEATURES(UID, ENABLE, DESCRIPTION) VALUES('forth',  1, 'ForthJDBC');

INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('first', 'ROLE_USER');
INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('second', 'ROLE_USER');
INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('third', 'X');
INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('third', 'Y');
INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('forth', 'X');
INSERT INTO FF4J_ROLES(FEAT_UID, ROLE_NAME)  VALUES('forth', 'Y');
```

4. To run the test i will use the [Spring3 embedded dataBase] (http://static.springsource.org/spring/docs/3.0.0.M4/reference/html/ch12s08.html). The spring XML context file becomes :
```xml
<!-- [...] -->
<bean id="ff4j" class="org.ff4j.FF4j" p:store-ref="dbStore" />
	
<bean id="dbStore" class="org.ff4j.store.DataBaseFeatureStore" p:dataSource-ref="ff.jdbc.datasource" />
	
<jdbc:embedded-database id="ff.jdbc.datasource" type="HSQL">
  <jdbc:script location="classpath:schema-ddl.sql"/>
  <jdbc:script location="classpath:ff-store.sql"  />
</jdbc:embedded-database>	
```

From external stores such as JDBC Database, you can export features as xml file. It could be very useful to realize deliveries from an environment to another. To realize such export please do (anyway, you will be able to do it through the provided web console)

```java
InputStream data = FF4j.exportFeatures();
```

<a name="flipstore-aop"/>
### Flipping with AOP

From the beginning of this tutorial, we use some tests statements within source code to execute the correct treatment. This approach is agile but it's quite intrusive into source code, we would like to rely on Injection of Control to inject the correct implementation of the service.

FF4j provide a annotation to set on <b>Interface Methods</b>. At runtime, the target service is proxified by dedicated autoproxy (<b> Caution : to enable the Autoproxy please ensure that `org.ff4j.aop` is in your scanned packages.</b>).

1. Please add the dependency aop to your project
```xml
<dependency>
  <groupId>org.ff4j</groupId>
  <artifactId>ff4j-aop</artifactId>
  <version>current_version_of_the_component</version>
</dependency>
```

2. We will define a interface with 2 implementations :

```java
public interface GreetingService {
   @Flip(name="language-french", alterBean="greeting.french")
   String sayHello(String name);
}

@Component("greeting.english")
public class GreetingServiceEnglishImpl implements GreetingService {
    public String sayHello(String name) {
      return "Hello " + name;
    }
}

@Component("greeting.french")
public class GreetingServiceFrenchImpl implements GreetingService {
	public String sayHello(String name) {
		return "Bonjour " + name;
	}
}
```

The expected behavior is if the feature `language-french` is enabled the default implementation `greeting.english` will be dynamically replaced by `greeting.french`.

Please not that all this source code is available on the GitHub repository.[HERE](https://github.com/clun/ff4j/tree/master/ff4j-aop/src/test/java/org/ff4j/aop)

2. Let's focus on the Spring applicationContext file : 
```xml
<!-- Mandatory to enable AutoProxy -->
<context:component-scan base-package="org.ff4j.aop"/>
```

3. Let's run the test
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("classpath:applicationContext-ff4j-aop-test.xml")
public class FeatureFlipperTest {

	@Autowired
	@Qualifier("greeting.english")
	private GreetingService greeting;

	@Test
	public void testAnnotatedFlipping() {
		FF4j.createFeature(new Feature("language-french", false));
		Assert.assertTrue(greeting.sayHello("CLU").startsWith("Hello"));
		FF4j.enableFeature("language-french");
		Assert.assertTrue(greeting.sayHello("CLU").startsWith("Bonjour"));
	}
}
```
et voila ! This approach is better because it forces developer to create a new implementation of the target method. Both implementations won't be merged. BUT CAUTION, <b>note that the bean name are required and `@Qualifier` too.</b>. Indeed, they are several instance of the same interface in the classpath and the `@Autowired` annotation is not sufficient.


### Implement Authorization Management
_to be defined, in progress_
* Spring Security

### Web Capabilities
_to be defined, in progress_
* Servlet
* TagLib

### Flipping Strategy
_to be defined, in progress_
* ExpressionLanguageStrategy (e.g X= (A | B) & !C)
* ChronStrategy