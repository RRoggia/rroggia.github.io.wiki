# Inaccurate Comparisons
Our software isn’t constrained by the same physical rules that real architects or engineers have to deal with, and what we create is designed to flex and adapt and evolve with user requirements. 

# An Evolutionary Vision for the Architect
Our requirements shift more rapidly than they do for people who design and build buildings — as do the tools and techniques at our disposal 

For most things we create, we have to accept that once the software gets into the hands of our customers we will have to react and adapt, rather than it being a never-changing artifact.

architects need to shift their thinking away from creating the perfect end product, and instead focus on helping create a framework in which the right systems can emerge, and continue to grow as we learn more

### Zoning

As architects, we need to worry much less about what happens inside the zone than what happens between the zones. That means we need to spend time thinking about how our services talk to each other, or ensuring that we can properly monitor the overall health of our system

# The Required Standard 

One of the key ways to identify what should be constant from service to service is to define what a well-behaved, good service looks like

“it needs to be a cohesive system made of many small parts with autonomous lifecycles but all coming together."

### Monitoring
It is essential that we are able to draw up coherent, cross-service views of our system health.

Logging falls into the same category here: we need it in one place.

### Interfaces
Picking a small number of defined interface technologies helps integrate new consumers. 

Having 20 different styles of integration is bad.

If you pick HTTP/REST, for example, will you use verbs or nouns? How will you handle pagination of resources? How will you handle versioning of end points?

### Architectural Safety
We cannot afford for one badly behaved service to ruin the party for everyone. We have to ensure that our services shield themselves accordingly from unhealthy, downstream calls.

knowing the difference between a request that was OK and processed correctly, a request that was bad and thus prevented the service from doing anything with it, and a request that might be OK but we can’t tell because the server was down is key to ensuring we can fail fast and track down issues

# Governance Through Code 
### Tailored Service Template 
By tailoring such a service template for your own set of development practices, you ensure that teams can get going faster, and also that developers have to go out of their way to make their services badly behaved. 

# Technical Debt
The architect’s job is to look at the bigger picture, and understand this balance. Having some view as to the level of debt, and where to get involved, is important. 
