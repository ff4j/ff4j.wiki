## Feature

In an application, the [feature](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/Feature.java) term is used to represent any functionality or treatment. It's identified by a unique identifier (uid). As the feature toggle pattern purpose is to enable and disable at runtime you could expect features to expose a state true/false.

In *`FF4J`* we also add a short description, an optional groupName (to toggle a whole group in a single operation), an optional access control list mechanism (see #Permissions), and the capacity to add your own attributes through customProperties and a `FlippingStrategy` to implement your own tests to evaluate toggle to ON/OFF (see [FlippingStrategy](#Flipping-Strategy))

```java
Feature f1 = new Feature("f1");

Feature f2 = new Feature("f2", false, "sample description");
        
Set < String > permission = new HashSet<String>();
permission.add("BETA-TESTER");
permission.add("VIP");
Feature f3 = new Feature("f3", false, "sample description", "GROUP_1", permission);
        
Feature f4 = new Feature("f4");
f4.setEnable(false);
f4.getPermissions().add("BETA");
f4.addProperty(new PropertyString("p1", "v1"));

Feature f5 = new Feature("f5");
Calendar nextReleaseDate = Calendar.getInstance();
nextReleaseDate.set(Calendar.DAY_OF_MONTH, 1);
// [..] feature will
f5.setFlippingStrategy(new ReleaseDateFlipStrategy(nextReleaseDate.getTime()));
```

## FeatureStore
The [featureStore](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/FeatureStore.java) is the persistent unit to store the features with their attributes and status. It proposes a set of CRUD operations to work with features but also groups of feature or permissions on features. As detailed in further cahpters, different implementations will persist the data in different location such as relational database (rdbms, jdbc) , NoSQl databases (mongodb, redis), InMemory and even others.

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

## Flipping Strategy

