# What are microservices?
### Small, and Focused on Doing One Thing Well

“Gather together those things that change for the same reason, and separate those things that change for different reasons.”

### Autonomous
Our microservice is a separate entity.
It might be deployed as an isolated service on a platform as a service (PAAS)
All communication between the services themselves are via network calls, to enforce separation between the services and avoid the perils of tight coupling. 

These services need to be able to change independently of each other, and be deployed by themselves without requiring consumers to change.

If there is too much sharing, our consuming services become coupled to our internal representations. This decreases our autonomy, as it requires additional coordination with consumers when making changes. 

The golden rule: can you make a change to a service and deploy it by itself without changing anything else? 

### Technology Heterogeneity 
we can decide to use different technologies inside each one.
This allows us to pick the right tool for each job, rather than having to select a more standardized, one-size-fits-all approach that often ends up being the lowest common denominator

### Resilience
If one component of a system fails, but that failure doesn’t cascade, you can isolate the problem and the rest of the system can carry on working

To ensure our microservice systems can properly embrace this improved resilience, we need to understand the new sources of failure that distributed systems have to deal with

### Scaling
With smaller services, we can just scale those services that need scaling, allowing us to run other parts of the system on smaller, less powerful hardware

### Ease of Deployment 
we can make a change to a single service and deploy it independently of the rest of the system. 
If a problem does occur, it can be isolated quickly to an individual service, making fast rollback easy to achieve.

### Organizational Alignment
Microservices allow us to better align our architecture to our organization, helping us minimize the number of people working on any one codebase to hit the sweet spot of team size and productivity

### Composability 
we allow for our functionality to be consumed in different ways for different purposes. we need to think of the myriad ways that we might want to weave together capabilities for the Web, native application, mobile web, tablet app, or wearable device

### Optimizing for Replaceability

individual services being small in size, the cost to replace them with a better implementation, or even delete them altogether, is much easier to manage.

# What About Service-Oriented Architecture?

Service-oriented architecture (SOA) is a design approach where multiple services collaborate to provide some end set of capabilities

The microservice approach has emerged from real-world use, taking our better understanding of systems and architecture to do SOA well

### Shared Libraries 
you lose true technology heterogeneity

the ease with which you can scale parts of your system independently from each other is curtailed

unless you’re using dynamically linked libraries, you cannot deploy a new library without redeploying the entire process, so your ability to deploy changes in isolation is reduced

Services can and should make heavy use of third-party libraries to reuse common code. But they don’t get us all the way there.

If you’re coming from a monolithic system point of view, you’ll have to get much better at handling deployment, testing, and monitoring to unlock the benefits we’ve covered so far
