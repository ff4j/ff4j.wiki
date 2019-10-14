<p align="center"><img src="http://ff4j.github.io/images/ff4j.png" height="200px" /></p>

**FF4J**, stands as **f**eature **f**lipping for **j**ava, and is a proposition for Feature Toggle written in Java. The present guide will explore not only every capability of the framework but will also provide you both technical and business use cases and samples. For any question related to this guide please use the [Gmail group](https://groups.google.com/forum/?hl=fr#!forum/ff4j). Welcome onboard !

## Definitions

**Feature toggle** (also known as feature flipping, feature flags or feature bits) is the capacity for a program or an application to enable and disable features programmatically mostly at runtime. The source code implements several branches which are executed or not depending on the evaluation of flags. Switch-on features are performed with dedicated interfaces like web console, ssh command line interface or JMX. 

<table>
<tr>
<td>
A <b>Feature</b> represents a business logic that can potentially crosses every layer of applications from user interfaces to data access. Therefore, to implement a feature toggle mechanism, we must help you in each layer as shown with the picture on the right.
</td>
<td>
<img src="https://raw.githubusercontent.com/clun/ff4j-extra/master/ff4j-reference-guide/src/img/fig-01-feature.png" 
    style="width:320;height:200px"/>
</td>
</tr>
</table>

## Use Cases

Use cases can be found on the home page of FF4j [ff4j.org](http://ff4j.org)