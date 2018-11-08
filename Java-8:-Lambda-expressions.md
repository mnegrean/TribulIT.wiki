## Java 8 - Lambda Expressions

"- What do you know about Java 8?"  
"- Well..."

Let me briefly tell you some stuff of some importance.
I'll start with one of the most revolutionary changes - _Lambda Expressions_. These "nebulae" of the language were born out of need to pass **functionality** as an argument to a method. The concept seems to be a bit difficult to grasp but let's think of that anonymous simple classes, built on top of an interface that only contains one method. How difficult and illegible is it to read such an implementation? The lambda expressions solve this problem. 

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

Well, the operator `->` is part of the syntax of the lambda expression. It is the separator between the arguments list of a lambda expression and the actual implementation.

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

Examples of some other functional interfaces:
* `Predicate<T>` - responsible with logical operations, returning a boolean
* `Consumer<T>` - responsible with display, returning void
* `Function<T,R>` - represents a function that accepts an argument and produces a result
* `Supplier<T>` - responsible with operations of type factory, returning an object of type T
* `UnaryOperator<T>` - responsible with logical operations, returning an object of type T

Since we live in a world of shock phrases and click-bait: **Incredible!!! The threads will never be the same again!!!**

Let's have a look at how threads were created before and after Java 8:

```
// before Java 8
Thread myThread = new Thread(new Runnable() {
    @Override
    public void run(){
        System.out.println("Thread workin'");
    }
});
myThread.start();
```

```
//after Java 8
new Thread(() -> System.out.println("Thread workin'")).start();
```

What happens here? By using `()` the compiler knows that the implementation `System.out.println("Thread workin'")` corresponds to the single method of the interface `Runnable` which does not have any parameter at all: `run()`. How does the compiler create the link between `()` and Runnable? Simple. A thread needs a `Runnable` when creating its instance.

There are many more usages of lambda expressions in the daily code, but that's is all folks! (for now).

Ar mai fi multe aplicaţii ale expresiilor lambda in codul de zi cu zi, însă cam atât pe ziua de azi! Vom continua cu alte chestiuni interesante legate de Java 8 în următorul articol.

Have a beautiful life!



***

Article written by Mircea Man.