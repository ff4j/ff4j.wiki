# Getting Started

## First test
The <b>Feature Flipping</b> purpose is to enable and disable features at runtime. At first, we need to define the target features. 

The easiest way is to create a <b>ff4j.xml</b> file in your classpath as follow :

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<features>
 <feature uid="sayHello" enable="true" description="guess what..." />
</features>
```
And write the unfashionable HelloWorld :

```java
import static org.junit.Assert.fail;
import org.ff4j.Flipper;
import org.junit.Test;

public class GettingStartedCode01 {
  @Test
  public void helloTest() {
    if (Flipper.isFlipped("sayHello")) {
      System.out.println("Hello World !! Yes it Works !");
    } else {
      fail();
    }

    Flipper.disableFeature("sayHello");

    if (Flipper.isFlipped("sayHello")) {
      fail();
    } else {
       System.out.println("Back to reality !!");
    }
  }
}
```

Note : <i>As nothing has been specified the Features are loaded from default ff4j.xml file and stored into memory.</i>

## Overriding default Configuration

In this second example, the default configuration file is override and a new feature is created programmatically.

Please rename or copy the file ff4j.xml to create ff4j-new.xml

```java
import static org.junit.Assert.fail;
import org.ff4j.Feature;
import org.ff4j.Flipper;
import org.ff4j.store.InMemoryFeatureStore;
import org.junit.Test;

public class GettingStartedCode02 {
  @Test
  public void loadFromFile() {
    
    // Load from File
    new Flipper(new InMemoryFeatureStore("ff4j-simple.xml"));

    // Create new
   Flipper.createFeature(new Feature("AwesomeFeature2", true, "some desc"));
		
    if (Flipper.isFlipped("sayHello")) {
      System.out.println("Hello World !! Yes it Works !");
    } else {
      fail();
    }

    Flipper.disableFeature("sayHello");

    if (Flipper.isFlipped("sayHello")) {
      fail();
    } else {
       System.out.println("Back to reality !!");
    }
  }
}
}
```
