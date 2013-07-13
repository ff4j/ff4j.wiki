More information with the [[Reference Documentation]]

### Introducing ff4j

FF4J (Feature Flipping for Java) implements the Feature Toggle agile development practice. It allows you to easily enable, disable and test state of features at runtime.

At a glance, what you could expect from this library is :

1. **FeatureFlipping** : Features can be enabled and disabled and runtime. Features are tested in source code through with `if` statements, but also with AOP annotations `@Flip` to override default IoC. (e.g: mock a service at runtime through the web console)
2. **Authorization Management** : Even if the feature is enabled, you can limit its usage to dedicated user group (e.g:last beta feature available only for beta-tester group only)
3. **Custom Flipping Strategies** : Even if the feature is enabled and granted you can limit usage with a custom Flipping strategy (e.g:feature available only use from 9:00am to 18:00am). (_this strategy could also be part of A/B Testing, later version will improve this part_)
4. **Different Stores implementation :** By default the features are loaded from an `ff4j.xml` into memory but you can choose a JDBC store or implement your own.
5. **Web Capabilities** : Dedicated web console with the declaration of a single servlet, and a taglib library

We are done about introducing let's code.

### Other resources
* Definition of [Feature Toggle] (http://martinfowler.com/bliki/FeatureToggle.html) by Martin Fowler