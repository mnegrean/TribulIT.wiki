JAVA 8 - EXPRESII LAMBDA

" - Ce ştii tu despre Java 8?"  
"- Păăăăi..."
Hai că-ţi povestesc eu pe scurt câteva chestiuni de o oarecare importanţă. 
Voi începe cu una dintre cele mai revoluţionare schimbări - Expresiile Lambda. Aceste "nebuloase" ale limbajului au luat naştere din nevoia de a pasa FUNCŢIONALITATE drept argument unei metode. Conceptul sună oarecum dificil, dar haideţi să ne gândim la clasele acelea anonime simple de tot, construite pe baza unei interfeţe care conţine o singura metodă. Cât de dificil şi nelizibil e să citești o astfel de implementare? Expresiile lambda vin cu o soluţie pentru această problemă.
Vom trata un caz clasic pentru a exmplifica utilitatea expresiilor lambda: 
package java.awt.event;
   import java.util.EventListener;
    
   public interface ActionListener extends EventListener {
       
   public void actionPerformed(ActionEvent e);
   
   }

Acest action listener este o interfaţă care conţine o singură metodă, fapt care îi aduce denumirea (conform JAVA SE8) de interfaţă funcţională. In fragmentul de cod următor vom folosi acest action listener pentru a oferi comportament customizat unui JButton ajutându-ne de suportul oferit de expresiile lambda:

public class ButtonAction {
    JButton myLovelyButton;

    public ButtonAction() {
        myLovelyButton = new JButton("Button");
        myLovelyButton.addActionListener(
                ae -> System.out.println("Apăsat-ai butonul")
        );
    }
}

Pentru acest caz, compilatorul "înţelege" că action listener-ul are doar o singură metodă şi că această metodă primeşte doar un parametru. Astfel, decide că "ae" este de fapt, o referinţă de tip "ActionEvent".  Apăsarea acestui buton intr-o interfaţă grafică ar crea o intrare de tipul "Apăsat-ai butonul" in consola aplicaţiei.

"- Ok, ok... dar care-i faza cu săgeţica?"

Ei bine, operatorul "->" face parte din sintaxa expresiei lambda. El este practic separatorul dintre Lista de Argumente a unei expresii lambda şi Implementarea efectivă:

Lista de Argumente -> Corpul metodei

în urmatorul exemplu ne vom folosi de o altă interfaţă funcţională deja exisentă in Java şi anume: "BinaryOperator". Această interfaţă ne permite sa utilizăm expresiile lambda in scopul efectuarii de computaţii matematice. Fragmentul de mai jos exemplifică modul in care funcţionalitate propriu-zisă îi este injectata unui "adder". De aici și menirea caracteristică expresiilor lambda: "injectare de cod".

public static void main(String[] args) {
        int x = 1;
        int y = 2;     
   
        BinaryOperator<Integer> adder = (a, b) -> a + b;       
        System.out.println("Suma ar fi: " + adder.apply(x,y));
    }

Alte câteva interfeţe funcţionale: 
Predicate<T> - responsabil pentru operaţii logice, returnând un boolean.
Consumer<T> - responsabil pentru afisaj, returnând void.
Function<T,R> - reprezintă o funcţie care acceptă un argument şi produce un rezultat.
Supplier<T> - responsabil pentru operaţii de tip factory, returnând un obiect de tip T.
UnaryOperator<T> - responsabil pentru operaţii logice, returnând un obiect de tip T.


Fiindcă încă trăim intr-o lume a frazelor ŞOC: INCREDIBIL!!!! Thread-urile nu vor mai fi niciodată la fel!!!

Mai jos puteţi remarca iniţializarea unui thread pre şi post JAVA 8:

// pre Java8
Thread myThread = new Thread(new Runnable() {
    @Override
    public void run(){
        System.out.println("Merge firu'");
    }
});
 myThread.start();

//post Java8
new Thread(() -> System.out.println("Merge firu'")).start();


Ce se întâmplă de fapt aici? Prin folosirea "()", compilatorului îi este adus la cunoştinţă că implementarea  "System.out.println("Merge firu'");" îi corespunde metodei interfeţei Runnable care nu are nici un parametru şi anume: "run()". Cum face compilatorul legătura între "()" şi Runnable? Simplu, prin prisma faptului că un Thread are nevoie de un Runnable in momentul creării.

Ar mai fi multe aplicaţii ale expresiilor lambda in codul de zi cu zi, însă cam atât pe ziua de azi! Vom continua cu alte chestiuni interesante legate de Java 8 în următorul articol.

O viaţă frumoasă!



***

Article written by Mircea Man.