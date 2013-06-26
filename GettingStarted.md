# Getting Started

## My First Test

As Feature Flipping purpose is to enable & disable features at runtime, let's code our first test :

```java
package org.ff4j.test;

import static org.junit.Assert.fail;

import org.ff4j.Feature;
import org.ff4j.Flipper;
import org.junit.Test;

public class GettingStartedCode01 {
	
	@Test
	public void myFirstTest() {
		
		// New feature (every underlying concepts created - InMemry + NoSecurity)
		Flipper.createFeature(new Feature("AwesomeFeature", true, "some desc"));
		
		// Testing feature...
		if (Flipper.isFlipped("AwesomeFeature")) {
			System.out.println("Yes it's great !!");
		} else {
			fail();
		}
		
		// Update the feature status
		Flipper.disableFeature("AwesomeFeature");
		
		// Testing feature...
		if (Flipper.isFlipped("AwesomeFeature")) {
			fail();
		} else {
			System.out.println("Back to reality !!");
		}
		
	}

}

```

As nothing has been specified the Features will be stored into memory. Well that's great but of
course i would like to load features from some kind of external files.

## Loading Feature Files

A XML has been defined to help you set up your features. Well you'll be soon realized why it's a
XML file and not a properties or something else. Please define the following file in your
classpath [ff4j.xml].

<?xml version="1.0" encoding="UTF-8" ?>
<features>
	
	<feature uid="AwesomeFeature" enable="true" description="some desc" />
	
</features>

Our code becomes 

```java
package org.ff4j.test;

import static org.junit.Assert.fail;

import org.ff4j.Flipper;
import org.ff4j.store.InMemoryFeatureStore;
import org.junit.Test;

public class GettingStartedCode02 {

	@Test
	public void loadFromFile() {
		
		// [..] nothing...
		
		// Testing feature...
		if (Flipper.isFlipped("AwesomeFeature")) {
			System.out.println("Yes it's great !!");
		} else {
			fail();
		}
		
		// Update the feature status
		Flipper.disableFeature("AwesomeFeature");
		
		// Testing feature...
		if (Flipper.isFlipped("AwesomeFeature")) {
			fail();
		} else {
			System.out.println("Back to reality !!");
		}
		
	}
}

```

That file could be overrided with

```java

new Flipper(new InMemoryFeatureStore("ff4j-simple.xml"));

```

