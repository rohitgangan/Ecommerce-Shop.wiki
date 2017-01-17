## Introduction

Spring Web Flow builds on Spring MVC and allows implementing the "flows" of a web application. A flow encapsulates a sequence of steps that guide a user through the execution of some business task. It spans multiple HTTP requests, has state, deals with transactional data, is reusable, and may be dynamic and long-running in nature. We have used spring webflow for guide user through registration process as well go through successful transaction on buying product.

What webflow does:

* There is a clear start and an end point.
* The user must go through a set of screens in a specific order.
* The changes are not finalized until the last step.
* Once complete it shouldn't be possible to repeat a transaction accidentally.

Spring Web Flow provides a declarative flow definition language for authoring flows on a higher level of abstraction. It allows it to be integrated into a wide range of applications without any changes (to the flow programming model) including Spring MVC, JSF, and even Portlet web applications. The following are common issues observed in stateful web applications with navigation requirements:

* Visualizing the flow is very difficult.
* The application has a lot of code accessing the HTTP session.
* Enforcing controlled navigation is important but not possible.
* Proper browser back button support seems unattainable.
* Browser and server get out of sync with "Back" button use.
* Multiple browser tabs causes concurrency issues with HTTP session data.

Spring Web Flow provides a solution to the above issues.

