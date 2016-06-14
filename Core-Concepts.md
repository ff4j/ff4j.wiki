## Feature

A [feature](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/Feature.java) represents any service, treatment, or functionality. It is identified by a unique reference name (or uid) within the application runtime. In a feature toggle environnement each feature has a status or a state which indicate if it's enabled or not (ie: disabled). Toggling or flipping is the action to change the state of the feature.

## FeatureStore
The [featureStore](https://github.com/clun/ff4j/blob/master/ff4j-core/src/main/java/org/ff4j/core/FeatureStore.java) is the persistent unit to store the features with their attributes and status. It proposes a set of CRUD operations to work with features but also groups of feature or permissions on features. As detailed in further cahpters, different implementations will persist the data in different location such as relational database (rdbms, jdbc) , NoSQl databases (mongodb, redis), InMemory and even others. to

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
// Initialization with empty InMemoryFeatureStore
FF4j ff4j = new FF4j();
ff4j.create("f1").enable("f1");
```

The default behaviour of the `check(String featureName)` method if a feature does not exist is toraise a `FeatureNotFoundException` but you can override by setting the `autoCreate` flag as `true` : if feature is not found it will be created but toggle OFF.

```java
@Test
public void autoCreateFeatureEnableTest() {
 // Default : store = inMemory, load features from ff4j.xml file
 FF4j ff4j = new FF4j("ff4j.xml");
 try { 
    ff4j.check("autoCreatedFeature"); 
    fail(); // error is Expected here
 } catch(FeatureNotFoundException fnfe) {
    System.out.println("Standard behaviour");
 }

 // Change default behaviour 
 ff4j.autoCreate(true);
 if (!ff4j.check("autoCreatedFeature")) {
   System.out.println("Not available but code won't failed, feature created");
   assertTrue(ff4j.exist("autoCreatedFeature"));
   assertFalse(ff4j.check("autoCreatedFeature"));
 } else { 
   fail();
 }
}
```


## Permissions and Security
## Flipping Strategy
