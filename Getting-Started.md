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
import static org.ff4j.FF4j.disableFeature;
import static org.ff4j.FF4j.isFlipped;

import org.junit.Test;

public class GettingStartedCode01 {
	
	@Test
	public void helloTest() {
		
		if (isFlipped("first")) {
			System.out.println("Hello World !! Yes it Works !");
		}
		
		disableFeature("first");
		
		if (!isFlipped("first")) {
			System.out.println("Back to reality !!");
		}
	}
}
```

Note : <i>As nothing has been specified the Features are loaded from default ff4j.xml file and stored into memory.</i>
