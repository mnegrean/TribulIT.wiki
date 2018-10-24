## Dependency Injection (DI) with examples

### 1. What is dependency injection?

The term “dependency injection” might seem highly capricious at first sight, but in fact it refers to a simple concept that was first introduced by Martin Fowler in an article published on his website in the year 2004. (The article can still be found [here](http://martinfowler.com/articles/injection.html)).

Dependency injection is often associated with Ioc (inversion of control). Once more an extravagant term that describes a simple concept: a class should not be responsible of creating its own dependencies and those dependencies should be manageded from outside the class.

All that dependency injection implies is that a class should have the fields injected from the outside. The management of those fields is delegated to something else (like another service class of a framework). In this way the initial class has fewer responsibilities and the code is much more readable (or as the pretentious would say the cohesion principle is respected). To have a better understanding of what we are talking about, we are going to look into a code sample that is not using dependency injection. After that we will change the code in order to use dependency injection.

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/no-dependency-injection.jpg" alt="Without DI">
</p>

In the class ExampleWithoutDI we have a sample of code without dependency injection. The object of type Service is created inside the constructor with predefined parameters. Let us have a look over a code sample that uses dependency injection:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/yes-dependency-injection.jpg" alt="With DI">
</p>

				
As it can be observed, the object of type Service is not created anymore inside the constructor, but it is passed as a parameter of the constructor. This means that the class using the object is not anymore responsible of creating it. The resulting code is cleaner and can be tested more easily.

### 2. Types of dependency injection

Există mai multe moduri prin care se poate implementa dependency injection. Cele mai utilizate 3 metode sunt:
Injectare în constructor (deja am văzut acest tip în exemplul de mai sus)
Injectare în setter
Injectare prin interfață

**2.1 Injectare în setter**

Injectarea în setter se deosebește de injectarea în constructor prin simplul fapt că dependințele vor fi transmise ca parametru unei metode de tip setter și nu constructorului:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/setter-dependency-injection.jpg" alt="Setter DI">
</p>

**2.2 Injectarea prin interfață**

Injectarea prin interfață presupune folosirea unei interfețe pentru a intermedia dependency injection. Astfel toate clasele concrete care vor implementa interfața vor fi nevoite să implementeze și metoda prin care se va face injectarea propriu zisă:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/interface-dependency-injection.jpg" alt="Interface DI">
</p>

### 3. De ce să folosești Dependency Injection?

Dependency Injection este un principiu simplu. Dar de ce să îl folosim? Care ar fi avantajele care să ne determine să folosim dependency injection? Printre beneficii amintim:
codul devine mai ușor de testat – putem injecta implementări mock-uite ale dependințelor care să faciliteze testarea: nu suntem constrânși de faptul că dependința se creează în interiorul clasei testate
dependințele unui modul sunt reduse – ce s-ar fi întâmplat dacă peste tot prin cod am fi folosit crearea Service în constructor (sau în interiorul claselor care folosesc acest serviciu) și ar fi trebuit să schimbăm modul de instanțiere? Ar fi trebuit să schimbăm peste tot prin cod. Folosind DI putem modifica într-un singur loc: în locul unde se gestionează injectarea și crearea dependințelor
codul devine mai citibil – responsabilitățile claselor fiind diminuate (crește coeziunea)

### 4. Care ar fi dezavantajele Dependency Injection?

Dependency injection vine cu prețul unor dezavantaje cum ar fi:
codul devine mai complex – de cele mai multe ori prin creșterea numărului de clase ca rezultat al diminuării responsabilităților fiecărei clase. Oricum acest ”dezavantaj” poate fi dezbătut: 10 clase simple ar trebui să fie mai puțin complexe decât 5 clase imense
în cazul în care implementăm DI folosind un framework (Guice, Spring, etc.) codul devine dependent de acel framework (sau de modul în care decidem să implementăm DI)	
tot în contextul folosirii unui framework  – una din cele mai întâlnite metode de implementare a DI – suntem obligați să fim consistenți în tot proiectul și să nu rupem lanțul de dependințe. În cazul în care nu respectăm asta, o să avem probleme foarte mari la runtime. (Mai multe detalii și exemple vor urma într-un articol viitor).