## Dependency Injection (DI) prin exemple

### 1. Ce este dependency injection?

Termenul “dependency injection” poate părea la prima vedere foarte capricios, dar de fapt se referă la un concept simplu introdus pentru prima dată de către Martin Fowler într-un articol publicat pe site-ul său în anul 2004. (Articolul poate fi găsit în întregime [aici](http://martinfowler.com/articles/injection.html)) 
Dependency injection este foarte des asociat cu Ioc (inversion of control). Din nou un termen extravagant pentru un concept simplu: procesul de a te asigura că o clasă nu este responsabilă de crearea propriilor dependințe și că ele vor fi gestionate din exterior.
Tot ce presupune dependency injection este ca unei clase să-i fie pasate atributele (sau câmpurile sau variabilele de instanță) din exterior. Se deleagă gestionarea acestor câmpuri către altceva (cum ar fi o altă clasă sau un framework). În acest mod clasa inițială are mult mai puține responsabilități și codul devine mai citibil (sau pentru pretențioși putem spune că se respectă principiul coeziunii).
Ca să înțelegem mai ușor despre ce este vorba, o să ne uităm la un exemplu de cod fără DI pe care îl vom transforma într-un exemplu de cod care se folosește de dependency injection.

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/no-dependency-injection.jpg" alt="Without DI">
</p>

În clasa ExampleWithoutDI avem un exemplu de cod care nu folosește dependency injection. Obiectul de tipul Service este creat în interiorul constructorului cu parametri predefiniți. Să considerăm acum exemplul de cod care folosește dependency injection:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/yes-dependency-injection.jpg" alt="With DI">
</p>

				
După cum se observă, obiectul de tipul Service nu mai este creat în interiorul constructorului, ci este doar pasat ca parametru în constructor. Asta înseamnă că responsabilitatea creării obiectului nu mai este a clasei care îl folosește. Codul rezultat este mai curat și poate fi testat mult mai ușor.

### 2. Tipuri de dependency injection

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