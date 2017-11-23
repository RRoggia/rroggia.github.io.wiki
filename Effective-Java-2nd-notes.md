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

Naming Suggestions

|Static Name | Description
|---|---|
|valueOf|Returns an instance that has, loosely speaking, the same value as its parameters. Such static factories are effectively type-conversion methods.|
|of|A concise alternative to valueOf, popularized by EnumSet (Item 32).|
|getInstance|Returns an instance that is described by the parameters but cannot be said to have the same value. In the case of a singleton, getInstance takes no parameters and returns the sole instance.|
|newInstance|Like getInstance, except that newInstance guarantees that each instance returned is distinct from all others. |
|getType|Like getInstance, but used when the factory method is in a different class. Type indicates the type of object returned by the factory method.|
|newType|Like newInstance, but used when the factory method is in a different class. Type indicates the type of object returned by the factory method|

### Item 2: Consider a builder when faced with many constructor parameters
*  The telescoping constructor pattern works, but it is hard to write client code when there are many parameters, and harder still to read it. 

It is not scaleable, and the code is verbose.

* A JavaBean may be in an inconsistent state partway through its construction

Does not have the option of enforcing consistency merely by checking the validity of the constructor parameters

*  The Builder pattern is a good choice when designing classes whose constructors or static factories would have more than a handful of parameters

The Builder pattern simulates named optional parameter

Instead of making the desired object directly, the client calls a constructor (or static factory) with all of the required parameters and gets a builder object. Then the client calls setter-like methods on the builder object to set each optional parameter of interest. 


### Item 3: Enforce the singleton property with a private constructor or an enum type 

* Making a class a singleton can make it difficult to test its clients

Protected attribute can ease the test

* a single-element enum type is the best way to implement a singleton.

I did not agree with the misuse of the enum word

### Item 4: Enforce noninstantiability with a private constructor

* Attempting to enforce noninstantiability by making a class abstract does
not work

A subclass can implement it and instantiate it.

*  a class can be made noninstantiable by including a private constructor

Although it prevents the class from being subclassed.

### Item 5: Avoid creating unnecessary objects
* Take care with instantiation of strings and start to make more use of the static method.
* prefer primitives to boxed primitives, and watch out for unintentional autoboxing.

### Item 6: Eliminate obsolete object references
* Nulling out object references should be the exception rather than the norm.
* whenever a class manages its own memory, the programmer should be alert for memory leaks. 

### Item 7: Avoid finalizers
* Explicit termination methods are typically used in combination with the try-finally construct to ensure termination. 


