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

Pentru a realiza dependency injection prin Spring framework doar folosirea adnotării @Autowired nu este suficientă. Trebuie de asemenea să configurăm clasele pe care le vrem injectate ca bean-uri. Un bean este un obiect a cărui gestionare se deleagă framework-ului Spring. Toate Spring bean-urile ”trăiesc” într-un container, denumit și application-context. Cu alte cuvinte nu vom fi responsabili de instanțierea obiectelor; Spring se va ocupa de asta. Noi nu vom instanția niciun bean, adică nu vom scrie cod de genul - new ServiceManager(). 
Autowiring-ul se întâmplă în două etape:
identificarea tuturor bean-urilor, instanțierea lor și maparea tuturor injectărilor necesare
injectarea tuturor bean-urilor în locurile marcate cu @Autowired

2.1 Cum ”știe” Spring unde să injecteze fiecare bean?
În primul rând, Spring se ”uită” la tipul fiecărui bean. Dacă avem un singur bean de tipul ServiceManager atunci totul este clar. În cazul în care se găsește un atribut marcat ca @Autowired care are acest tip, Spring va injecta bean-ul creat în primul pas. În cazul în care nu avem un bean cu acest tip sau avem două bean-uri cu acest tip se va arunca o excepție.
Putem totuși să definim mai multe bean-uri cu același tip diferențiindu-le folosind un id (sau adnotarea @Qualifier). Așa cum se observă în clasa StudentManager putem avea două bean-uri cu același tip – GradingService – atât timp cât specificăm implementarea pe care o vrem injectată în fiecare atribut prin nume: mathGradingService sau physicsGradingService. 
Această mapare dintre id și nume cât și alte configurări necesare se vor face într-un fișier xml citit de Spring: application-contep-context]

În acest fișier am specificat două bean-uri: mathGradingService și physicsGradingService, fiecare fiind definit alături de clasa lor concretă. De asemenea am declarat și că vrem ca Spring să scaneze pachetul ro.tribulit și să înregistreze toate clasele care sunt adnotate ca @Service, @Component, @Repository sau alte adnotări specifice din Spring ca bean-uri. Astfel nu este necesar să configurăm în fișierul xml toate bean-urile: putem folosi și adnotări la nivelul clasei (așa cum observăm în StudentRepository și StudentManager) 
De asemenea, prin specificarea că vrem ca Spring să scaneze pachetul ro.tribulit pentru bean-uri (folosind tag-ul <context:component-scan>), se activează implicit și mecanismul de autowiring. Adnotarea @Autowired nu ar funcționa dacă nu am avea această configurare. 

2.2 Cum funcționează @Autowired?
Așa cum am observat în exemplele de cod, am folosit adnotarea @Autorired pentru atribute private și în clase care nu au setter pentru acele atribute. Cum poate Spring să injecteze o implementare într-un atribut private?
Spring folosește reflection pentru asta. Mai exact obține acces la atributele private folosind metoda aceasta din Java Reflection API, iar apoi injectează pur și simplu bean-urile corespunzătoare fiecărui câmp.



3. Ce se întâmplă dacă inițializez bean-urile ”de mână”?

Cu alte cuvinte, ce s-ar întâmpla dacă am crea obiecte folosind new? Presupunem că modifică codul din ServiceManager în felul următor:
Inițializez mathGradingService și physicsGradingService în constructor

Acum aplicația noastră nu mai este funcțională și cel mai probabil vom primi NullPointerException când vom încerca să rulăm codul. De ce?
În momentul acesta am rupt ”lanțul” de dependency injection prin instanțierea manuală a unor atribute. În clasa StudentManager vom folosi versiunile create de noi ale mathGradingService și physicsGradingService, și nu cele injectate de Spring. În metoda MathGradingService#gradeStudent() se folosește atributul injectat de tipul StudentRepository. Dar, dat fiind că instanța mathGradingService creată anterior nu mai este cea gestionată de Spring, înseamnă că injectarea studentRepository nu s-a mai produs, lăsând atributul null.
Codul complet poate fi găsit aici: https://github.com/mnegrean/TribulIT/tree/master/dependency-injection-spring 