# What Makes a Good Service?
loose coupling and high cohesion.

### Loose Coupling
When services are loosely coupled, a change to one service should not require a change to another. The whole point of a microservice is being able to make a change to one service and deploy it, without needing to change any other part of the system. 

### High Cohesion
We want related behavior to sit together, and unrelated behavior to sit elsewhere.
we want to be able to change it in one place, and release that change as soon as possible.

# The Bounded Context

### Modules and Services

When starting out, however, keep a new system on the more monolithic side; getting service boundaries wrong can be costly, so waiting for things to stabilize as you get to grips with a new domain is sensible.

This is far from the only example of this situation I have seen. Prematurely decomposing a system into microservices can be costly, especially if you are new to the domain.

# Business Capabilities

When you start to think about the bounded contexts that exist in your organization, you should be thinking not in terms of data that is shared, but about the capabilities those contexts provide the rest of the domain. 

# Communication in Terms of Business Concepts

If our systems are decomposed along the bounded contexts that represent our domain, the changes we want to make are more likely to be isolated to one, single microservice boundary.

