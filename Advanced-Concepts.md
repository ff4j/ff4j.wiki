## Feature Groups
features groups

## Aspect Oriented Programming
AOP

## Audit & Monitoring
Audit

## Caching
Caching

## Spring integration

The `ff4j` component can be easily defined as a Spring Bean.

•  Add Spring dependencies to your project

```xml
<dependency>
 <groupId>org.springframework</groupId>
 <artifactId>spring-test</artifactId>
 <version>${spring.version}</version>
</dependency>

<dependency>
 <groupId>org.springframework</groupId>
 <artifactId>spring-context</artifactId>
 <version>${spring.version}</version>
</dependency></programlisting>
```

•  Add the following applicationContext.xml file to your src/test/resources

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
          http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
          http://www.springframework.org/schema/context
          http://www.springframework.org/schema/context/spring-context-3.0.xsd">
 
<bean id="ff4j" class="org.ff4j.FF4j" >
 <property name="store" ref="ff4j.store.inmemory" />
</bean>

<bean id="ff4j.store.inmemory" class="org.ff4j.store.InMemoryFeatureStore" > 
 <property name="location" value="ff4j.xml" />
</bean>

</beans>
```

•  The features are registered within in-memory store.Write the following spring-oriented test

```java
package org.ff4j.sample;

import static org.junit.Assert.fail;
import org.ff4j.FF4j; import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired; 
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = {"classpath:*applicationContext.xml"})
public class CoreSpringTest {

  @Autowired
  private FF4j ff4j;

  @Test
  public void testWithSpring() {
    // Test value at runtime
    if (ff4j.check("sayHello")) {
      // Feature ok !
      System.out.println("Hello World !");
    } else {
      fail();
    }
  }
}
```

## Spring-Boot
Spring-Boot integration

