<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/ff4j.png" 
    style="height:200px"/>

# Reference Documentation

## Definitions

### Feature Toggle

**Feature toggle** (also known as feature flipping, feature flags or feature bits) is the capacity for a program or an application to enable and disable programmatically features and possibly at runtime. The source code implements different branches which are executed or not throught the evaluation of flags. Activations are performed through dedicated consoles and tools (web, ssh, jmx, api…).

### Feature
<table>
<tr>
<td>
A <b>feature</b> could be defined as a small unit of business logic that is used in every layer of your application from user interfaces to persistence. Therefore, at FF4J, we believe that a feature toggle framework should help you in each part of the application.
</td>
<td>
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-feature.png" 
    style="width:320;height:200px"/>
</td>
</tr>
</table>

### FF4J

**FF4J**, stands as feature flipping for java, and is a proposition for Feature Toggle written in Java. The following guide will present you all capabilities offered by the framework. To get a shorter overview please check ff4.org. For any question related to this guide use the dedicated mailing list.

## Use Cases

Unfortunately, most of the time Feature Flipping is seen as a trick to deliver poor code into production or even technical debt but it can be much more useful and may help you during deployments, testing and can really have some added business value. Let me show you...

### Continuous Delivery

The purpose of the Continuous Delivery is to allow releasing as often as required. To achieve such demanding practice the delivery process is obviously automatic and triggered on demand. The releases are no more prepared or anticipated. For example, Amazon pushes new code into production, in average, every ...... 11.6 seconds.

#### Feature Branching vs Feature Toggle

**Feature Branching**
<br/>First, you can create branches in the source control system for each new feature. As releases are performed from the trunk, features under development in branches are ignored. When a feature is 'production-ready', the related branch is merged to the trunk to become part of the solution. 
This operation may become very complex if several releases have been performed since the initial 'fork' of the branch. Source codes can indeed be very different and leads to a lot of conflicts.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-scm-feature-branching.png" 
    style="height:200px"/>

**Trunk-based developement**
<br/>You can also keep on developing in the trunk. The immediate consequence is that incomplete or non-working (yet compiling) code will be embedded into next release and pushed to production. To avoid any problem, the relevant source code is wrapped in an always-false predicate. The value of the condition is defined through configuration. When the code is ready, the condition is set to true to start executing.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-scm-feature-toggle.png" 
    style="height:200px"/>

#### Zero Downtime deployment 

**Blue/Green Deployments**
<br/>Blue/Green Deployment describes a way to realize "hot deployments" in distributed architectured where applications are deployed on several nodes of a cluster. To deploy the application you work one node after the other. You remove the node from the cluster (to avoid new incoming request), you stop it, you deploy the new version, restart the node and finally put back the node in the cluster. This way there are no downtime, there is always an active node to accept incoming requests. Yes, but if you have more than 2 nodes there will be a lack of consistency between nodes. Indeed when deploying from node 3, the first and second nodes will have the new versions but not this others. This deployment mode does not cope with major modifications like database model evolutions. Feature Toggle can be an answer. Use the same behaviour as described but deliver you components with new features toggled off. Only when all nodes are updated, toggle the features for all nodes at once. Bonus trick : if the new version does not work, toggle OFF the features to avoid any rollback. Feature Toggle is a solution to maintain consistency between nodes when delivering in distributed system.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-zdd-bluegreen-deployment.png" style="height:200px"/>

**Canary Release**
<br/>Canary release is the capacity to limit access to new features for only a subset of users. They may be beta-testers, premium users, or anything you need. As an Example Amazon tests new features with their own employees before opening the services for everyone. It's an elegant way to get feedbacks and real production metrics.

<br/>Feature Toggle is a solution to grant new features on beta-testers before open the service for everyone.... without new delivery.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-zdd-canary-release.png" style="height:200px"/>

**DarkLaunch**
<br/>Dark launch is the capacity to activate features for a fixed ratio of incoming requests in order to measure technical impacts (performance, reliability....). This way there is no more need of dedicated environment like pre-production to assess patches impacts. As discuss later, ff4j provides "PonderationStrategy"" to implement this use case.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-zdd-dark-launch.png" style="height:200px"/>




