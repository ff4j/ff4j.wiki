## Feature

The [Feature](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/Feature.java) term is used to represent any functionality or treatment. of an application. It is identified by an unique identifier (uid). As the feature toggle purpose is to enable and disable features at runtime, you could expect that each feature will get a state.

`FF4J` add a few more attributes like a short description, an optional groupName (see [`FeatureGroup`](#group)), an optional access control list (see [`Permissions`](#permissions-and-security)), a flipping strategy (see [`FlippingStrategy`](#Flipping-Strategy)) but also the capacity to add your own attributes through `customProperties`.

```java
// Simplest declaration
Feature f1 = new Feature("f1");

// Declare with description and initial state
Feature f2 = new Feature("f2", false, "sample description");
        
// Illustrate ACL & Group
Set < String > permission = new HashSet<String>();
permission.add("BETA-TESTER");
permission.add("VIP");
Feature f3 = new Feature("f3", false, "sample description", "GROUP_1", permission);
        
// Custom properties
Feature f4 = new Feature("f4");
f4.addProperty(new PropertyString("p1", "v1"));
f4.addProperty(new PropertyDouble("pie", Math.PI));
f4.addProperty(new PropertyInt("myAge", 12));

// Flipping Strategy
Feature f5 = new Feature("f5");
Calendar nextReleaseDate = Calendar.getInstance();
nextReleaseDate.set(Calendar.MONTH, Calendar.SEPTEMBER);
nextReleaseDate.set(Calendar.DAY_OF_MONTH, 1);
f5.setFlippingStrategy(new ReleaseDateFlipStrategy(nextReleaseDate.getTime()));
Feature f6 = new Feature("f6");
f6.setFlippingStrategy(new DarkLaunchStrategy(0.2d));        
Feature f7 = new Feature("f7");
f7.setFlippingStrategy(new WhiteListStrategy("localhost"));
```

## FeatureStore
The [featureStore](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/FeatureStore.java) is the persistent unit to store the features with their attributes and status. It proposes a set of CRUD operations to work with features but also groups of feature or permissions on features. As detailed in further cahpters, different implementations will persist the data in different location such as relational database (rdbms, jdbc) , NoSQl databases (mongodb, redis), InMemory and even others.

FeatureStore is the persistent unit whare are saved the features with their attributes and status. It proposes a set of CRUD operations to work with features but also, groups of features, and, permissions on features.

The FeatureStore is only an interface and several implementations are available for different kind of storage middleware. All examples in this guide have been written using the simplest yet less powerful store the default InMemeoryStore relying on XML, with other stores any modifications perform on features are kept.

#### Objectives

There are multiple purposed of the store :
• It allows to enable or disable features AT RUNTIME. 

• It allows to PERSIST status of features even when restarting applications (except for InMemoryStore/ XML stores). 

• It allows to synchronized status of features between DIFFERENT APPLICATIONS (except for InMemoryStore/XML stores) 

#### Architecture Patterns

An "embedded" or "in memory" FeatureStore has 2 main drawbacks. The modifications performed at runtime are lost when restarting, you cannot be consistent in a cluster with several nodes. Yet it's the most fast. You must consider your production environment requirements to make good choices.
 
## PropertyStore


## FF4J
This is the **main** class of the framework. In most of cases (except configuration) it should be enough to do everything. There are a few methods in this class but the most import is `check` which evaluate the state of features.

```java
// Init from XML file (and then handle states in Memory)
FF4j ff4j = new FF4j("ff4j.xml");
if (ff4j.check("foo")) {
  // Executed only if the feature with unique identifer 'foo' is toggled on.
}
```
In the previous sample features are loaded from an `xml` configuration file and persist in memory, this is the default store implementation. In some case you would be able to create features from scratch and not rely on xml file (for unit testing mainly). You can do it with the following (builder pattern) :

```java
@Test
public void createFeatureDynamically() {
 // Given : Initialize as empty store
 FF4j ff4j = new FF4j();
 // When: Dynamically register new features
 ff4j.create("f1").enable("f1");
 // Then
 assertTrue(ff4j.exist("f1")); 
 assertTrue(ff4j.check("f1"));
}

```

The default behaviour of the `check(String featureName)` method if a feature does not exist is toraise a `FeatureNotFoundException` but you can override by setting the `autoCreate` flag as `true` : if feature is not found it will be created but toggle OFF.

```java
@Test(expected = FeatureNotFoundException.class)
public void readFeatureNotFound() {
  // Given
  FF4j ff4j = new FF4j();
  // When
  ff4j.getFeature("i-dont-exist");
  // Then, expect error...
}

@Test
public void readFeatureNotFoundAutoCreate() {
  // Given
  FF4j ff4j = new FF4j();
  ff4j.autoCreate(true);
  assertFalse(ff4j.exist("foo"));
  // When
  ff4j.check("foo");
  // Then
  assertTrue(ff4j.exist("foo"));
  assertFalse(ff4j.check("foo"));
}
```

## Permissions and Security

### Overview

You may have to enable a feature only for a subset of your users. They are belong to a dedicated group or get a dedicated profile. With the Canary Realease pattern for instance, the feature could be activated only for beta-tester.

ff4j does not provideany users/groups definition system but, instead, leverage on existing one like Spring Security or Apache Chiro. A set of permissions is defined for each feature but the permissions must already exists in the external security provider. Permissions will be checked if, and only if, the feature is enabled.

[DIAGRAM]

### AuthorizationManager

This is the class where ff4j evaluates users permissions against granted list at feature level. An implementation is available out-of-the-box to work with Spring security framework. There are 2 methods to implements. The first one is retrieving current user profiles (to be tested against features ACL), and the second will return a union of all permissions avaiable within the sysem. It's used in administration console to display permissions avec an editable list.

[DIAGRAM]

### Sample code

In this sample we will create a custom implementatino of AuthorizationManager which keep the list of permissions in Memory.

• There is no new extra required dependency to implement the AuthorizationManager is in the ff4j-core.jar file. Here is a sample implementation. 

```java
public class CustomAuthorizationManager implements AuthorizationsManager {
  public static ThreadLocal<String> currentUserThreadLocal = new ThreadLocal<String>();
  private static final Map<String, Set<String>> permissions = new HashMap<String, Set<String>>();
  
  static {
    permissions.put("userA", new HashSet<String>(Arrays.asList("user", "admin", "beta")));
    permissions.put("userB", new HashSet<String>(Arrays.asList("user")));
    permissions.put("userC", new HashSet<String>(Arrays.asList("user", "beta")));
  }

  /** {@inheritDoc} */
  @Override
  public Set<String> getCurrentUserPermissions() { 
    String currentUser = currentUserThreadLocal.get();
    return permissions.containsKey(currentUser) ? permissions.get(currentUser) : new HashSet<String>();
  }
  
  /** {@inheritDoc} */
  @Override
  public Set<String> listAllPermissions() {
    Set<String> allPermissions = new HashSet<String>();
    for (Set<String> subPersmission : permissions.values()) {
      allPermissions.addAll(subPersmission);
    }
    return allPermissions;
  }
}
```

• Create a `ff4j.xml` file with dedicated roles. A user will be able to use the sayHello feature it's enabled and if he has the permission admin. In the same way a user can use sayGoodBye if, and only if, he has the beta OR the user permission. 

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration>
<features>

 <feature uid="sayHello" description="my first feature" enable="true">
 <security>
  <role name="admin" />
 </security>
</feature>

<feature uid="sayGoodBye" description="null" enable="true">
 <security>
  <role name="beta" />
  <role name="user" />
 </security>
</feature>

</features>
```

•  Here is the unit test to illustrate :

```java
@Test
public void sampleSecurityTest() {

 // Create FF4J
 FF4j ff4j = new FF4j("ff4j-security.xml");

 // Add the Authorization Manager Filter
 AuthorizationsManager authManager = new CustomAuthorizationManager();
 ff4j.setAuthorizationsManager(authManager);

 // Given : Feature exist and enable 
 assertTrue(ff4j.exist("sayHello"));
 assertTrue(ff4j.getFeature("sayHello").isEnable());

 // Unknow user does not have any permission => check is false
 CustomAuthorizationManager.currentUserThreadLocal.set("unknown-user");  
 System.out.println(authManager.getCurrentUserPermissions());
 assertFalse(ff4j.check("sayHello"));

 // userB exist bit he has not role Admin
 CustomAuthorizationManager.currentUserThreadLocal.set("userB");
 System.out.println(authManager.getCurrentUserPermissions());
 assertFalse(ff4j.check("sayHello"));

 // userA is admin
 CustomAuthorizationManager.currentUserThreadLocal.set("userA");
 System.out.println(authManager.getCurrentUserPermissions());
 assertTrue(ff4j.check("sayHello"));
}
```

### Working with Spring Security

Even if creating a custom AuthorizationManager is possible, you may want to use a well defined security framework such as Spring Security. The support of the framework is provided out-of-the-box

• Add the following dependency to your pom.xml file.

```xml
<dependency>
 <groupId>org.ff4j</groupId>
 <artifactId>ff4j-aop</artifactId>
 <version>${ff4j.version}</version>
</dependency>
```

• Define a spring security UserDetails implementation with the following applicationContext-security.xml file. 

```xml
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xsi:schemaLocation="http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-3.0.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd">

 <bean id="ff4j" class="org.ff4j.FF4j" >
   <property name="store"	ref="ff4j.store.inmemory" />
   <property name="authorizationsManager" ref="ff4j.authorizationManager.spring" />
 </bean>

 <bean id="ff4j.store.inmemory" class="org.ff4j.store.InMemoryFeatureStore" >
  <property name="location" value="ff4j-security.xml" />
 </bean>

 <bean id="ff4j.authorizationManager.spring" class="org.ff4j.security.SpringSecurityAuthorisationManager">
 </bean>

</beans>
```

•  The ff4j-security.xml file has not changed from last sample

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration> <features>
<feature uid="sayHello" description="my first feature" enable="true">
 <security>
  <role name="admin" />
 </security>
</feature>

<feature uid="sayGoodBye" description="null" enable="true">
 <security>
  <role name="beta" /> <role name="user" />
 </security>
</feature>

</features>
```

• Create the following test. It instanciates a spring security context and authenticate a 'userA' with the permission 'beta'. 

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations = {"classpath:*applicationContext-security.xml"})
public class SampleSpringSecurityTest {

 @Autowired
 private FF4j ff4j;

 /** Security context. */
 private SecurityContext securityCtx;

 @Before
 public void setUp() throws Exception {
  securityCtx = SecurityContextHolder.getContext();
  
  // UserA got the roles : beta, user, admin
  List<GrantedAuthority> listOfRoles = new ArrayList<GrantedAuthority>();
  listOfRoles.add(new SimpleGrantedAuthority("beta"));
  User userA = new User("userA", "passwdA", listOfRoles);
  String userName = userA.getUsername();
  String passwd = userA.getPassword();
  UsernamePasswordAuthenticationToken token = new UsernamePasswordAuthenticationToken(userName, passwd, listOfRoles);
  token.setDetails(userA);
  
  // Create a security context with
  SecurityContext context = new SecurityContextImpl(); context.setAuthentication(token);
  SecurityContextHolder.setContext(context);
 }

 @Test
 public void testIsAuthenticatedAndAuthorized() {
  // Given userA is authenticated in Spring
  Authentication auth = SecurityContextHolder.getContext().getAuthentication();
  Assert.assertTrue(auth.isAuthenticated());
   
  // UserA has not expected role 'admin' 
  assertTrue(ff4j.exist("sayHello"));
  assertTrue(ff4j.getFeature("sayHello").isEnable());
  assertTrue(ff4j.getFeature("sayHello").getPermissions().contains("admin"));
  assertFalse(ff4j.check("sayHello"));
  
  // UserA has expected role 'beta' 
  assertTrue(ff4j.exist("sayGoodBye"));
  assertTrue(ff4j.getFeature("sayGoodBye").isEnable());
  assertTrue(ff4j.getFeature("sayGoodBye").getPermissions().contains("beta"));
  assertTrue(ff4j.check("sayGoodBye"));
 }

 @After
 public void tearDown() {
   SecurityContextHolder.setContext(securityCtx);
 }
}
```

## Flipping Strategy

As introduced in the first chapter, the behavior of a feature can be enslaved with your custom implementation and rules. With ff4j, once the feature is enabled AND current authenticated user is granted, a test is performed to evaluate the value of FlippingStrategy.
 
[DIAGRAM]

The class is set up with a map of "initial parameters" and the init(..) method must be implemented. The getter of those parameters must also be implemented (for serialization purposes) and obviously the test is performed within evaluate(...) method. 

[DIAGRAM]

The evaluate() method expects a FlippingExecutionContext which hold parameters as key/ value pairs and provides to you the feature name and a reference to the feature store.

To see samples and all implementations check [here](Flipping-Strategies).