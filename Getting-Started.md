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
package org.ff4j.test;

import org.ff4j.FF4j;
import org.junit.Test;

public class GettingStartedCode {
  @Test
  public void myFirstTest() {
    // Default status disabled
    FF4j.createFeature("someFeature");
		
    if (FF4j.isFlipped("someFeature")) {
	System.out.println("Feature is UP !");
    } else {
        System.out.println("Feature is DOWN !");
    }
  }
}
```
We create a `Feature` which default status is `disable`. When running this snippet got the string `Feature is DOWN !` in the console.

If we didn't explicit create the feature we would raised a `FeatureNotFoundException`. But you can force the autocreation of feature with the following statement in your code : 

```java
FF4j.autoCreateFeature(true);
```

### Building &amp; Filling the FlipStore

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
import static org.ff4j.FF4j.disableFeature;
import static org.ff4j.FF4j.isFlipped;

import org.junit.Test;

public class GettingStartedCode01 {
  @Test
  public void helloTest() {
     if (isFlipped("first")) {
	System.out.println("Hello World !! Yes it Works !");
     }
  }
}
```
Run the test.. it works !
As nothing has been specified the Features are loaded from the default ff4j.xml file and stored into memory. Under the hood what happened is the following statement :

```java
new FF4j(new InMemoryFeatureStore("ff4j.xml"));
```

### Define the store with Spring

From the beginning we work with static method which is no more natural for us Spring users. Don't worry everything work also pretty well with Spring. (_but `ff4j-core` doesn't rely on Spring itself the only dependency is  `slf4j`)_. Here the following `applicationContext` file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans   http://www.springframework.org/schema/beans/spring-beans.xsd" >
 <bean id="ff4j" class="org.ff4j.FF4j" />
</beans>
```

Not very interesting with default values, let's try to load feature from file `other-feature.xml` this time :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans   http://www.springframework.org/schema/beans/spring-beans.xsd" >
	<bean id="ff4j" class="org.ff4j.FF4j" >
	   <property name="store" ref="ff4.store.inmemory" />
	</bean>
	<bean id="ff4.store.inmemory" class="org.ff4j.store.InMemoryFeatureStore" >
	   <property name="locations" value="other-feature.xml" />
	</bean>		
</beans>
```