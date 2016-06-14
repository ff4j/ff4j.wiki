## Feature

A [feature](ff4j-core/src/main/java/org/ff4j/core/Feature.java) represents any service, treatment, or functionality. It is identified by a unique reference name (or uid) within the application runtime. In a feature toggle environnement each feature has a status or a state which indicate if it's enabled or not (ie: disabled). Toggling or flipping is the action to change the state of the feature.

## FeatureStore
The featureStore is the persistent unit to store the features with their attributes and status. It proposes a set of CRUD operations to work with features but also groups of feature or permissions on features. As detailed in further cahpters, different implementations will persist the data in different location such as relational database (rdbms, jdbc) , NoSQl databases (mongodb, redis), InMemory and even others. to

## PropertyStore
## FF4J
## Permissions and Security
## Flipping Strategy
