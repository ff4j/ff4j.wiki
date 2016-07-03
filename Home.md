<p align="center">
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/ff4j.png" 
    style="height:200px"/>
</p>

**FF4J**, stands as **f**eature **f**lipping for **j**ava, and is a proposition for Feature Toggle written in Java. The present guide will explore not only every capability of the framework but will also provide you both technical and business use cases and samples. For any question related to this guide please use the [Gmail group](https://groups.google.com/forum/?hl=fr#!forum/ff4j). Welcome onboard !

## Definitions

**Feature toggle** (also known as feature flipping, feature flags or feature bits) is the capacity for a program or an application to enable and disable features programmatically mostly at runtime. The source code implements several branches which are executed or not depending on the evaluation of flags. Switch-on features are performed with dedicated interfaces like web console, ssh command line interface or JMX. 

<table>
<tr>
<td>
A <b>Feature</b> represents a business logic that can potentially crosses every layer of applications from user interfaces to data access. Therefore, to implement a feature toggle mechanism, we must help you in each layer as shown with the picture on the right.
</td>
<td>
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-feature.png" 
    style="width:320;height:200px"/>
</td>
</tr>
</table>

## Use Cases

Sadly, most of the time, *Feature Flipping* is seen as a **trick** to deliver unfinished code to production and allow continuous delivery with trunk-based developments. It introduces some **technical debt** because tests must me remove sonner or later. But, listen, it can be much more **useful** and may help you during deployments, tests or improve agility. Here are some use cases not enough known.

* [Feature Branching vs Feature Toggle] (#feature-branching-vs-feature-toggle)
* [Zero Downtime deployment](#zero-downtime-deployment)
* [Ops and Infrastructure](#ops-and-infrastructure)
* [Business Toggle A/B Testing](#business-toggle)

### Continuous Delivery

The purpose of the Continuous Delivery is to allow releasing as often as required. To achieve such demanding practice the delivery process is obviously automatic and triggered on demand. The releases are no more prepared or anticipated. For example, Amazon pushes new code into production, in average, every ...... 11.6 seconds.

#### Feature Branching vs Feature Toggle

<table>
<tr>
<td>
<b>Feature Branching</b>
<br/>First, you can create branches in the source control system for each new feature. As releases are performed from the trunk, features under development in branches are ignored. When a feature is 'production-ready', the related branch is merged to the trunk to become part of the solution. 
This operation may become very complex if several releases have been performed since the initial 'fork' of the branch. Source codes can indeed be very different and leads to a lot of conflicts.
</td>
<td width="400px">
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-scm-feature-branching.png" style="width:400px"/>
</td>
</tr>
<tr>
<td>
<br/><b>Trunk-based developement</b>
<br/>You can also keep on developing in the trunk. The immediate consequence is that incomplete or non-working (yet compiling) code will be embedded into next release and pushed to production. To avoid any problem, the relevant source code is wrapped in an always-false predicate. The value of the condition is defined through configuration. When the code is ready, the condition is set to true to start executing.
</td>
<td width="400px">
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-scm-feature-toggle.png" 
    style="height:200px"/>
</td></tr></table>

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

### Ops and Infrastructure

#### Graceful Degradation
The graceful degradation is a capability of a system to disable non-core functionnalities to free ressources for more important ones. As an example, on heavy load of an e-commerce website, you can priorize the requests of customers which already have something in their cart, they are more likely to buy something. When a request hit the landing page, and feature toggle strategy evaluates that it's not an important one, the user could be redirect to a dedicated page telling him to try later.
Another example is the set up of quota. Imagine you would like to create a chatroom with 20 people. Once the quota is reached, the new users will be put in waiting room.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-ops-graceful-degradation.png" style="height:200px"/>

#### Service Catalog
A feature can be distributed among several applications. For those uses cases the features storage is a unique repository and all applications work as clients. Once the administrator toggle off a feature, a whole part of IS could shut down. This pattern can be used to handle a collection of services.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-ops-service-catalog.png" style="height:200px"/>

### Business Toggle

#### Overview
The flipping of features can be driven by a set of high level rules with a decision table or decision tree. For thoses cases you should implement your own logic and not only rely on a single flag. We use the term business rules but also for ff4j Flipping Strategy. The behaviour is described in the following flowchart :
 
<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-02-sequencediagram-core.png" style="height:200px"/>

#### A/B Testing

This term is well defined in wikipedia with : "In marketing and business intelligence, A/B testing is jargon for a randomized experiment with two variants, A and B, which are the control and treatment in the controlled experiment. It is a form of statistical hypothesis testing with two variants leading to the technical term, Two-sample hypothesis testing, used in the field of statistics. Other terms used for this method include bucket tests and split testing but these terms have a wider applicability to more than two variants. In online settings, such as web design (especially user experience design), the goal is to identify changes to web pages that increase or maximize an outcome of interest (e.g., click-through rate for a banner advertisement). Formally the current web page is associated with the null hypothesis."

The feature toggle pattern allows to choose between one variant or another based on a custom strategy. The target is to measure the transformation rate to estimate its business added value. Monitoring capabilities are mandatory. FF4J saved any access to the feature out-of-the-box. Those statistics are available any time in the EventRepository, check monitoring part for more information.

<img src="https://raw.githubusercontent.com/clun/ff4j/master/src/site/resources/images/fig-01-abtesting.png" style="height:200px"/>




