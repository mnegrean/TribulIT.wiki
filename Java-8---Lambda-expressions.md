## Java 8 - Lambda Expressions

"- What do you know about Java 8?"  
"- Well..."

Let me briefly tell you some stuff of some importance.
I'll start with one of the most revolutionary changes - _Lambda Expressions_. These "nebulas" of the language were born out of need to pass **functionality** as an argument of a method. The concept seems to be a bit difficult to grasp but let's think of that anonymous simple classes, built on top of an interface that only contains one method. How difficult and illegible is it to read such an implementation? The lambda expressions solve this problem. 

We will have a look over a classic case in order to exemplify the utility of lambda expressions:


```
package java.awt.event;
import java.util.EventListener;
    
public interface ActionListener extends EventListener {
       
    public void actionPerformed(ActionEvent e);
}
```

This action listener is an interface that contains only one method. In Java 8, an interface that only has one method is called a **functional interface**. In the following code sample we will use this action listener to customize a `JButton` using lambda expressions:

```
public class ButtonAction {
    JButton myLovelyButton;

    public ButtonAction() {
        myLovelyButton = new JButton("Button");
        myLovelyButton.addActionListener(
                ae -> System.out.println("You have pressed the button")
        );
    }
}
```

In this case, the compiler _understands_ that the action listener only has one method and this method has one parameter. Thus it decides that `ae` is in fact a reference of type `ActionEvent`. Pressing this button in a graphical user interface would output the message _You have pressed the button_ in the console.

"- Ok, ok... but what's the deal with the _arrow_?"

Well, the operator "->" is part of the syntax of the lambda expression. It is the separator between the arguments list of a lambda expression and the actual implementation.

`List of arguments -> method body`


In the following example we will use another functional interface that already exists in Java: `BinaryOperator`. This interface allows us to use the lambda expressions with the purpose of performing mathematical operations. The code sample below exemplifies how the actual functionality is injected to an `adder`. One of the purposes for which the lambda expressions were designed is to _inject code_.

```
public static void main(String[] args) {
    int x = 1;
    int y = 2;     
   
    BinaryOperator<Integer> adder = (a, b) -> a + b;       
    System.out.println("The sum should be: " + adder.apply(x,y));
}
```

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