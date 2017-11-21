### Item 1: Consider static factory methods instead of constructors
##### Pro
* One advantage of static factory methods is that, unlike constructors, they have names.

Class provides a **public static factory method**. It allows to have multiple "constructors" with the same signature.

ps: a public static factory method != Factory method (why?)

* A second advantage of static factory methods is that, unlike constructors, they are not required to create a new object each time they’re invoked.

If the instances are controlled, you can make use the operator `==` instead of `equals`, therefore improving performance.

* A third advantage of static factory methods is that, unlike constructors, they can return an object of any subtype of their return type

The API can return objects without making their classes public. Static factory methods form the basis of service provider frameworks, such as the JDBC. 

* A fourth advantage of static factory methods is that they reduce the verbosity of creating parameterized type instances

From Java 1.7 on, the jvm supports type inference on constructor invocations as well as method invocations.

##### Cons
* The main disadvantage of providing only static factory methods is that classes without public or protected constructors cannot be subclassed.
* A second disadvantage of static factory methods is that they are not readily distinguishable from other static methods.