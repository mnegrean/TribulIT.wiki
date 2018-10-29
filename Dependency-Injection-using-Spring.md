## Dependency Injection using Spring


One of the ways of implementing Dependency injection (DI) is by using a specialized framework like [Spring](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-spring-beans-and-dependency-injection.html) or [Guice](https://github.com/google/guice/wiki/GettingStarted). We will have a look over how DI is facilitated by Spring. 

### 1. Field injection

Using Spring we can inject dependencies in setters but also directly when defining a class field. Let us consider a mini-app in order to better exemplify DI using Spring. The app should do the following:
* be able to grade students on two subjects based on some business logic (maths and physics)
* assign grades to students and also persist those grades

We are going to inject those dependencies using the `@Autowired` annotation from Spring. The code looks like this (complete code can be found [here](https://github.com/mnegrean/TribulIT/tree/master/dependency-injection-spring)):

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/StudentManager.jpg" alt="StudentManager">
</p>

In the `StudentManager` class we have the methods that encapsulate the logic for grading students. Here the grading is delegated to specialized services (annotated with `@Autowired`) which implement the `GradingService` interface:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/GradingService.jpg" alt="GradingService">
</p>

This is a simple interface with only one method. The specialized services `MathGradingService` and `PhysicsGradingService` implement this interface and implicitly the method defined inside:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/MathGradingService.jpg" alt="MathGradingService">
</p>

The service `PhysicsGradingService` is implemented in an analogous manner to the math service. The app also interacts with a database through the `StudentRepository` class. This is injected inside the specialized services `MathGradingService` and `PhysicsGradingService` using `@Autowired`:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/StudentRepository.jpg" alt="StudentRepository">
</p>

### 2. But how does it actually work?

In order to implement dependency injection using Spring it's not enough to only use the `@Autowired` annotation. We must also configure the classes that we want to be injected as _beans_. A bean is nothing but an object that is managed by the Spring framework. All the beans "live" within a container which is also called the _application context_. In other words, we will not be responsible of creating the objects: Spring will manage this. We won't create any bean; this means that we won't write code similar to: `new StudentManager()`. 

The autowiring happens in two steps:
* identifying all the beans, creating the objects and mapping all the necessary injections
* injecting all the beans in the places marked with `@Autowired`

**2.1 How does Spring "know" where to inject each bean?**

First of all, Spring checks the type of each bean. If we only have one bean of type `StudentManager` then everything is clear: in case Spring finds a field marked as `@Autowired` that has this type then it injects the bean that was created at the first step. In case there isn't any bean of this type or there are two or more beans of this type, an exception will be thrown at runtime. 

However, we can define more beans of the same type but we need to differentiate them using an id (or the `@Qualifier` annotation). As we can see in the class `StudentManager` we can have two beans of the same type – `GradingService` – as long as we specify the implementation that we want to be injected in each field through _name_: `mathGradingService` or `physicsGradingService`.

This mapping between the _id_ and _name_ as well as other necessary configurations are done inside an xml file read by Spring: `application-context.xml`:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/app-context.jpg" alt="application-context">
</p>

In this file there are two beans specified: `mathGradingService` and `physicsGradingService`, each one of them being defined alongside their concrete implementation. We have also declared that we want Spring to scan the `ro.tribulit` package and register each class annotated as `@Service`, `@Component`, `@Repository` or other Spring specific annotations as beans. In this way there is not necessary to define all the beans in the xml file: we can also use class level annotations (as being used in `StudentRepository` and `StudentManager`).
Likewise, by specifying that we want Spring to scan the `ro.tribulit` package for beans (using the tag `<context:component-scan>`) the autowiring mechanism is implicitly activated. The `@Autowired` annotation would not work without this configuration.

**2.2 How does `@Autowired` work?**

As we have already seen in the code samples, we used the `@Autowired` annotation for private fields and also in classes that do not have setters for this fields. How can Spring inject an implementation in a private field? The answer is that Spring uses _reflection_ for this. More exactly it gets access to the private fields using [this](http://docs.oracle.com/javase/8/docs/api/java/lang/reflect/AccessibleObject.html#setAccessible-boolean-) method from the Java Reflection API and then simply injects in each field the corresponding bean.


### 3. What happens if I want to create instances of beans myself?

In other words, what would happen if I would still like to create objects using `new`? To find out, let's assume that we change the code inside `StudentManager` in the following way:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/dependency-injection-spring/manual-instance-creation.png" alt="StudentManager">
</p>

Now, our mini app is not working anymore and most probably we will get a `NullPointerException` when we try to run the code. But why?
At this moment we have broken the dependency _chain_ by manually creating instances for beans. The `StudentManager` class will now use the versions of `mathGradingService` and `physicsGradingService` that we have created and not the versions injected by Spring. If we go further on the chain we observe that the method `MathGradingService#gradeStudent()` uses the `StudentRepository` field that should have been injected by Spring. But the `mathGradingService` instance previously created by us is not the one managed by Spring. This means that the injection of `studentRepository` has not happened anymore, hence leaving the field `null`.

The complete code can be found here: https://github.com/mnegrean/TribulIT/tree/master/dependency-injection-spring 
