## InMemory

The implementation of this FeatureStore parses an XML document (file or stream) at startup and store the features as a ConcurrentHashMap in memory. It's the default implementation of FF4J. It does not required any external librairies and is available in the module ff4j-core. The XML schema of the file (or XSD) can be find there. http://ff4j.org/schema/ff4j.xsd

You can declared the schema in the XML file with the following schema :

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<features xmlns="http://www.ff4j.org/schema/ff4j"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.ff4j.org/schema/ff4j http://ff4j.org/schema/ff4j.xsd">
  <!-- Here your declarations -- >
</features>
```

There are a lot of samples in this reference guide. Yet, let's summarize everything in a quite complete one

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<features xmlns="http://www.ff4j.org/schema/ff4j"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.ff4j.org/schema/ff4j http://ff4j.org/schema/ff4j.xsd">

 <!-- Simplest -->
 <feature uid="A" enable="true" />

 <!-- Add description -->
 <feature uid="B" description="Expect to say good bye..." enable="false" />

 <!-- Security stuff -->
 <feature uid="C" enable="false">
  <security>
   <role name="USER"  />
   <role name="ADMIN" />
  </security>
 </feature>

 <!-- Some strategies and a group -->
 <feature-group name="strategies">
  
  <feature uid="S1" enable="true">
   <flipstrategy class="org.ff4j.strategy.el.ExpressionFlipStrategy"> 
    <param name="expression" value="A | B" />
   </flipstrategy>
  </feature>
  
  <feature uid="S2" enable="true">
   <flipstrategy class="org.ff4j.strategy.ReleaseDateFlipStrategy">
    <param name="releaseDate" value="2013-07-14-14:00" />
   </flipstrategy>
  </feature>

  <feature uid="S3" description="null" enable="true">
    <flipstrategy class="org.ff4j.strategy.PonderationStrategy">
     <param name="weight" value="0.5" />
    </flipstrategy>
  </feature>
  
  <feature uid="S4" description="z" enable="true">
    <flipstrategy class="org.ff4j.strategy.ClientFilterStrategy"> 
     <param name="grantedClients" value="c1,c2" />
    </flipstrategy>
  </feature>

  <feature uid="S5" description="null" enable="true"> 
   <flipstrategy class="org.ff4j.strategy.ServerFilterStrategy">
    <param name="grantedServers" value="s1,s2" />
   </flipstrategy>
  </feature>

 </feature-group>
</features>
```

The XML format can be generated whatever the FeatureStore configured. It should be use to export configuration from an environment and insert into another. As detailed further, this operation is available in the web console. If you would like to do it in your own code, here is the way to do it.

```java
public class ImportExportXmlTest {

 @Test
 public void testImport() throws FileNotFoundException {
  // Given
  FF4j ff4j = new FF4j();
  
  // When
  FileInputStream fis = new FileInputStream(new File("src/test/resources/ff4j.xml")); 
  Map<String, Feature> mapsOfFeat = new FeatureXmlParser().parseConfigurationFile(fis); 
  for (Entry<String, Feature> feature : mapsOfFeat.entrySet()) {
    if (ff4j.exist(feature.getKey())) { 
      ff4j.getStore().update(feature.getValue());
    } else { 
      ff4j.getStore().create(feature.getValue());
    }
  }

  // Then
  assertEquals(2, ff4j.getFeatures().size());
}

 @Test
 public void testExport() throws IOException { 
  FF4j ff4j = new FF4j("ff4j.xml");
  InputStream in = ff4j.exportFeatures();
  // Write into console
  byte[] bbuf = new byte[4096]; int length = 0;
  while ((in != null) && (length != -1)) { 
   length = in.read(bbuf);
  }
  System.out.print(new String(bbuf));
 }
}
```

## RDBMS

The first store to externalize feature is to rely on a "database", a relational database to be exact. It's accessed through the Java Database Connectivity API, JDBC.

#### Data Model

```sql
-- Main Table to store Features
CREATE TABLE FF4J_FEATURES (
  "FEAT_UID"     	VARCHAR(100),
  "ENABLE"  		INTEGER NOT NULL,
  "DESCRIPTION" 	VARCHAR(1000),
  "STRATEGY"		VARCHAR(1000),
  "EXPRESSION"	    VARCHAR(255),
  "GROUPNAME"		VARCHAR(100),
  PRIMARY KEY("FEAT_UID")
);

-- Roles to store ACL, FK to main table
CREATE TABLE FF4J_ROLES (
  "FEAT_UID"     VARCHAR(100) REFERENCES FF4J_FEATURES("FEAT_UID"),
  "ROLE_NAME"    VARCHAR(100),
  PRIMARY KEY("FEAT_UID", "ROLE_NAME")
);

-- Feature Internal Custom Properties
CREATE TABLE FF4J_CUSTOM_PROPERTIES (
  "PROPERTY_ID"  VARCHAR(100) NOT NULL,
  "CLAZZ" 		 VARCHAR(255) NOT NULL,
  "CURRENTVALUE" VARCHAR(255),
  "FIXEDVALUES"	 VARCHAR(1000),
  "DESCRIPTION"	 VARCHAR(1000),
  "FEAT_UID"     VARCHAR(100) REFERENCES FF4J_FEATURES("FEAT_UID"),
  PRIMARY KEY("PROPERTY_ID", "FEAT_UID")
);
```
The real sql file can be found HERE with FeatureStore, PropertyStore and EventRepository tables.

## JCache
JSR107...

## MongoDB
Mongo v2 & v3

## Neo4j
The graph database

## EhCache
3.0

## HttpClient
Using http client
