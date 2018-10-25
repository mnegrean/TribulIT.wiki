Dependency Injection în Spring


Dependency injection (DI) se poate implementa și folosind anumite framework-uri cum ar fi Spring sau Guice. Vom arunca o privire mai detaliată asupra modului în care Spring facilitează DI.

1. Field injection

Folosind Spring putem injecta dependințe în setteri dar și direct în definirea atributului clasei, fără a mai fi nevoiți să creăm un setter. Pentru a ilustra mai bine comportamentul dependency injection în Spring să considerăm o mini-aplicație care să facă următoarele lucruri: 
să conțină logica de notare a unor studenți la două materii (matematică și fizică)
să asigneze note studenților și să le persiste
Vom injecta dependințele folosind adnotarea @Autowired din Spring framework. Codul arată în felul următor (codul complet poate fi găsit aici):





În clasa StudentManager avem metodele care încapsulează logica de notare a studenților. Aici se deleagă notarea unor servicii specializate (adnotate cu @Autowired) care implementează interfața GradingService:






Această interfață este simplă, având o singură metodă. Serviciile MathGradingService și PhysicsGradingService vor implementa interfața și implicit și metoda definită:




Serviciul PhysicsGradingService este implementat analog clasei de mai sus. Aplicația va interacționa cu o bază de date prin intermediul clasei StudentRepository. Aceasta este injectată în serviciile specializate MathGradingService și PhysicsGradingService folosind @Autowired, așa cum se poate observa mai sus. 












2. Cum funcționează?

Pentru a realiza dependency injection prin Spring framework doar folosirea adnotării @Autowired nu este suficientă. Trebuie de asemenea să configurăm clasele pe care le vrem injectate ca bean-uri. Un bean este un obiect a cărui gestionare se deleagă framework-ului Spring. Toate Spring bean-urile ”trăiesc” într-un container, denumit și application-context. Cu alte cuvinte nu vom fi responsabili de instanțierea obiectelor; Spring se va ocupa de asta. Noi nu vom instanția niciun bean, adică nu vom scrie cod de genul - new ServiceManager(). 
Autowiring-ul se întâmplă în două etape:
identificarea tuturor bean-urilor, instanțierea lor și maparea tuturor injectărilor necesare
injectarea tuturor bean-urilor în locurile marcate cu @Autowired

2.1 Cum ”știe” Spring unde să injecteze fiecare bean?
În primul rând, Spring se ”uită” la tipul fiecărui bean. Dacă avem un singur bean de tipul ServiceManager atunci totul este clar. În cazul în care se găsește un atribut marcat ca @Autowired care are acest tip, Spring va injecta bean-ul creat în primul pas. În cazul în care nu avem un bean cu acest tip sau avem două bean-uri cu acest tip se va arunca o excepție.
Putem totuși să definim mai multe bean-uri cu același tip diferențiindu-le folosind un id (sau adnotarea @Qualifier). Așa cum se observă în clasa StudentManager putem avea două bean-uri cu același tip – GradingService – atât timp cât specificăm implementarea pe care o vrem injectată în fiecare atribut prin nume: mathGradingService sau physicsGradingService. 
Această mapare dintre id și nume cât și alte configurări necesare se vor face într-un fișier xml citit de Spring: application-context.xml. 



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