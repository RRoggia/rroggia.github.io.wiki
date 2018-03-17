# Looking for the Ideal Integration Technology

### Avoid Breaking Changes
but we want to pick technology that ensures this happens as rarely as possible

### Keep Your APIs Technology-Agnostic

New tools, frameworks, and languages are coming out all the time, implementing new ideas that can help us work faster and more effectively

avoiding integration technology that dictates what technology stacks we can use to implement our microservices.

### Make Your Service Simple for Consumers

we’d like to allow our clients full freedom in their technology choice, but on the other hand, providing a client library can ease adoption

### Hide Internal Implementation Detail

We don’t want our consumers to be bound to our internal implementation. This leads to
increased coupling

It also means we are less likely to want to make a change for fear of having to upgrade our consumers, which can lead to increased technical debt within the service

# The Shared Database

By far the most common form of integration that I or any of my colleagues see in the industry is database (DB) integration

First, we are allowing external parties to view and bind to internal implementation details.

The data structures I store in the DB are fair game to all; they are shared in their entirety with all other parties with access to the database

my consumers are tied to a specific technology choice

The logic to perform the same sorts of manipulation to a customer may now be spread among multiple consumers

Strong cohesion and loose coupling — with database integration, we lose both things.

# Synchronous Versus Asynchronous

Asynchronous communication can be very useful for longrunning jobs, where keeping a connection open for a long period of time between the client and server is impractical.

It also works very well when you need low latency, where blocking a call while waiting for the result can slow things down.

request/response or event-based

Event-based collaboration is also highly decoupled

# Orchestration Versus Choreography

With orchestration, we rely on a central brain to guide and drive the process, much like the conductor in an orchestra. With choreography, we inform each part of the system of its job, and let it work out the details, like dancers all finding their way and reacting to others around them in a ballet.

It can become the hub in the middle of a web, and a central point where logic starts to live

The downside is that the explicit view of the business process is now only implicitly reflected in our system.

In general, I have found that systems that tend more toward the choreographed approach are more loosely coupled, and are more flexible and amenable to change. 

# Remote Procedure Calls

Remote procedure call refers to the technique of making a local call and having it execute on a remote service somewhere

All these technologies, however, have the same, core characteristic in that they make a local call look like a remote call.

be aware that sometimes RPC technology comes with restrictions on interoperability.

### Local Calls Are Not Like Remote Calls

Networks aren’t reliable. They can and will fail, even if your client and the server you are speaking to are fine.

### Is RPC Terrible

Compared to database integration, RPC is certainly an improvement when we think about options for request/response collaboration. But there’s another option to consider.

# Rest

REpresentational State Transfer (REST) is an architectural style inspired by the Web.

Most important is the concept of resources. You can think of a resource as a thing that the
service itself knows about, like a Customer.

How a resource is shown externally is completely decoupled from how it is stored internally

### REST and HTTP

REST architectural style actually tells us that methods should behave the same way on all resources, and the HTTP specification happens to define a bunch of methods we can use.

### Hypermedia As the Engine of Application State

Hypermedia is a concept whereby a piece of content contains links to various other pieces of content in a variety of formats (e.g., text, images, sounds). 

As long as these implicit contracts between the customer and the website are still met, changes don’t need to be breaking changes.

One of the downsides is that this navigation of controls can be quite chatty, as the client needs to follow links to find the operation it wants to perform.
### JSON, XML, or Something Else?

and REST over HTTP lets us use a variety of formats.

JSON is a much more popular content type for services that work over HTTP.

We aren’t limited to these two formats, of course. We can send pretty much anything over HTTP if we want, even binary. 

### Beware Too Much Convenience

One pattern I saw used effectively by one of our teams was to delay the implementation of proper persistence for the microservice, until the interface had stabilized enough. For an interim period, entities were just persisted in a file on local disk, which is obviously not a suitable long-term solution.

### Downsides to REST Over HTTP

you cannot easily generate a client stub for your REST over HTTP application protocol like you can with RPC.

A more minor point is that some web server frameworks don’t actually support all the HTTP verbs well

REST over HTTP payloads can actually be more compact than SOAP because it supports alternative formats like JSON or even binary, but it will still be nowhere near as lean a binary protocol as Thrift might be.

The overhead of HTTP for each request may also be a concern for low-latency requirements

# Implementing Asynchronous Event-Based Collaboration

### Technology Choices

There are two main parts we need to consider here: a way for our microservices to emit events, and a way for our consumers to find out those events have happened.

Traditionally, message brokers like RabbitMQ try to handle both problems. Producers use an API to publish an event to the broker. The broker handles subscriptions, allowing consumers to be informed when an event arrives. These brokers can even handle the state of consumers, for example by helping keep track of what messages they have seen before.

But once it does, it can be an incredibly effective way to implement loosely coupled, event-driven architectures.

Another approach is to try to use HTTP as a way of propagating events. ATOM is a RESTcompliant specification that defines semantics (among other things) for publishing feeds of resources.

### Complexities of Asynchronous Architectures

Event-driven architectures seem to lead to significantly more decoupled, scalable systems. And they can. But these programming styles do lead to an increase in complexity.

But we also realized we needed a way to view, and potentially replay, these bad messages.

Ensure you have good monitoring in place, and strongly consider the use of correlation IDs, which allow you to trace requests across process boundaries.

# Services as State Machines

Having the lifecycle of key domain concepts explicitly modeled like this is pretty powerful. Not only do we have one place to deal with collisions of state (e.g., someone trying to update a customer that has already been removed), but we also have a place to attach behavior based on those state changes

# Reactive Extensions

As you find yourself making more service calls, especailly when making multiple calls to perform a single operation, take a look at the reactive extensions for your chosen technology stack.





