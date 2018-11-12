## 13 intelligent shortcuts in Intellij Idea

Intellij Idea is one of the most popular and useful IDEs. Besides the fact that it supports a large range of programming languages and frameworks (like Java, Javascript, Groovy, Php, Html, Python, etc.) it offers a large number of shortcuts designed to make life easier for the developer. All the shortcuts can be found [here](https://resources.jetbrains.com/storage/products/intellij-idea/docs/IntelliJIDEA_ReferenceCard.pdf). We will review some of the most useful shortcuts.

But first...

In order to encourage usage of those shortcuts there is a plugin called Key Promoter. It can be installed in the following way:
- in Intellij click on File → Settings (Ctrl + Alt + S)
- click on the Plugins tab → Browse Repositories
- search "key promoter" and click on Install

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/key-promoter-installation.jpg" alt="Key Promoter Install">
</p>

How does Key Promoter work? Simple: when the developer interacts with the IDE and uses the mouse to perform an action that has a shortcut correspondent, Key Promoter displays a message like the one below for 3 seconds in a random place on the screen:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/key-promoter-in-action.jpg" alt="Key Promoter In Action">
</p>

This message has several roles:
- to let the user know that the action performed using the mouse has a shortcut
- to show the user the actual shortcut
- to become annoying enough to determine the user to learn the shortcut

Let's have a look now at one of the most useful and easy to learn shortcuts in Intellij:

### 1. Shift + Shift

One of the most useful shortcuts introduced in Intellij 14: it performs a search in the whole project. It searches between file names from the project, class names, symbols (constants, fields, etc.) or actions (like maven targets or plugins). It looks in the following way:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/shift-shift.jpg" alt="Shift Shift">
</p>



2. Ctrl + N

Caută și deschide rapid o clasă din proiect.

3. Ctrl + Shift + N

Caută și deschide rapid orice fișier din proiect (nu doar clase)

4. Alt + Enter

Arată lista de acțiuni posibile pe care Intellij le poate face. De exemplu, dacă folosim o clasă care nu a fost importată, această scurtătură ne va afișa opțiunea de a importa clasa automat. Sau, dacă apelăm o metodă care încă nu a fost creată putem folosi această scurtătură ca să indicăm că vrem ca metoda să fie creată automat de Intellij. 

5. Ctrl + Shift + F

Căutare de text în tot proiectul. Poate fi customizată specificând exact locația de căutare; de asemenea, putem căuta case sensitive sau putem căuta după un regex.  

6. Ctrl + D
Duplică linia sau selecția curentă.
7. Ctrl + W
Șterge linia sau selecția curentă.
8. Ctrl + P
Afișează lista de argumente (tip + nume) pentru un apel de metodă:

9. Ctrl + Q
Afișează documentație despre variabila sau metoda pe care se află cursorul:




10. Ctrl + f12
Caută printre toți membrii (atribute, metode sau clase imbricate) clasei curente.




11. Ctrl + Shift + E
Arată fișierele editate recent:













12. Ctrl + Alt + ←
Intellij își amintește toate navigările pe care le facem în cadrul fișierelor (sau între fișiere). Această scurtătură ne duce la pozițiile precedente ale cursorului. În mod analog, Ctrl + Alt + → ne ajută să navigăm în față.
13. Ctrl + B
Navigare la declarația metodei sau a variabilei. În cazul în care avem o metodă suprascrisă dintr-o interfață și folosim această scurtătură, vom fi direcționați către declararea din interfață. Dacă vrem să fim direcționați către o implementare trebuie să folosim Ctrl + Alt + B. Un pop-up va apărea și vom putea selecta către ce implementare să navigăm:






Acestea au fost scurtăturile din Intellij pe care eu le utilizez cel mai des. Bineînțeles, există foarte multe alte scurtături utile pe care le-am omis. Așa cum am spus și la începutul articolului, recomand folosirea plugin-ului Key Promoter pentru a învăța cât mai multe scurtături și pentru a folosi cât mai mult din capabilitățile Intellij Idea. Dacă ai alte scurtături pe care le folosești în mod uzual lasă un comentariu acestui articol – astfel vom putea beneficia cu toții de ele.