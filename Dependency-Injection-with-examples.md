## Dependency Injection (DI) with examples

### 1. What is dependency injection?

The term “dependency injection” might seem highly capricious at first sight, but in fact it refers to a simple concept that was first introduced by Martin Fowler in an article published on his website in the year 2004. (The article can still be found [here](http://martinfowler.com/articles/injection.html)).

Dependency injection is often associated with Ioc (inversion of control). Once more an extravagant term that describes a simple concept: a class should not be responsible of creating its own dependencies and those dependencies should be managed from outside the class.

All that dependency injection implies is that a class should have the fields injected from the outside. The management of those fields is delegated to something else (like another service class of a framework). In this way the initial class has fewer responsibilities and the code is much more readable (or as the pretentious would say the cohesion principle is respected). To have a better understanding of what we are talking about, we are going to look into a code sample that is not using dependency injection. After that we will change the code in order to use dependency injection.

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-general/no-dependency-injection.jpg" alt="Without DI">
</p>

In the class ExampleWithoutDI we have a sample of code without dependency injection. The object of type Service is created inside the constructor with predefined parameters. Let us have a look over a code sample that uses dependency injection:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-general/yes-dependency-injection.jpg" alt="With DI">
</p>

				
As it can be observed, the object of type Service is not created anymore inside the constructor, but it is passed as a parameter to the constructor. This means that the class using the object is not responsible of creating it anymore. The resulting code is cleaner and can be tested more easily.

### 2. Types of dependency injection

There are more ways in which dependency injection can be implemented. Some of the most used methods are:
* constructor injection (already presented in the above examples)
* setter injection
* interface injection

**2.1 Setter injection**

Setter injection differs from constructor injection simply because the dependencies are going to be passed as parameters to a setter type method instead of the constructor:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-general/setter-dependency-injection.jpg" alt="Setter DI">
</p>

**2.2 Interface injection**

Interface injection implies using an interface in order to intermediate dependency injection. Thus all the classes that will implement the interface will be forced to implement the method through which the injection will be performed (unless the interface method is declared default, java 8, right? but that's a discussion for another day):

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-general/interface-dependency-injection.jpg" alt="Interface DI">
</p>

### 3. Why should Dependency Injection be used?

Dependency Injection is a simple principle. But why should it be used? What are the advantages that should determine us to use it? Among all the benefits we should note:
* the code can be tested easier – we can inject mocked implementations of the dependencies which facilitate testing: we are not constrained by the fact that dependencies might be created inside the tested class
* the dependencies of a module are reduced – what would have happened if everywhere in the code we would have created the Service inside the constructor (or inside the classes that use this service) and at some point we realized that we needed to change the way this service was created? Naturally we would need to update each piece of code that uses that service. By using DI we need to change the code in one place only, mainly in the area that handles the injection and dependency creation
* the code becomes much more readable because the classes' responsibilities are diminished (cohesion grows)

### 4. What are the disadvantages of Dependency Injection?

Dependency injection comes at the price of some disadvantages such as:
* code becomes more complex – most of the times because the number of classes will grow as a side effect of diminishing the responsibilities of each class. Anyway this "disadvantage" is debatable: 10 simple classes should be less complex than 5 huge classes
* if we choose to implement DI using a framework (Guice, Spring, etc.) the code becomes dependent on the framework (more generally: the code becomes dependent on the way we choose to implement DI)
* also in the context of using a DI framework – one of the most used methods of implementing DI – we are forced to remain consistent over the whole project and to not break the dependency chain. If we don't respect this there might appear issues at runtime (more examples in a future article)