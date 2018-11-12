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

### 2. Ctrl + N

Searches and quickly opens a class from the project.

### 3. Ctrl + Shift + N

Searches and quickly opens any file of the project (not just classes).

### 4. Alt + Enter

Shows the list of possible actions that Intellij can perform in the given context. For example, if we use some class that hasn't been imported yet, this shortcut will display the option to automatically import the class. If we call a method that hasn't been created yet, we can use this shortcut to tell Intellij to create the method for us.

### 5. Ctrl + Shift + F

Text search throughout the project. It can be customized by specifying exactly the path where we need to search; also we can specify for the search to be case sensitive/insensitive or we can use a regex to search.

### 6. Ctrl + D
Duplicates the current line or current selection.

### 7. Ctrl + Y
Deletes the current line or current selection.

### 8. Ctrl + P
Displays the argument list (type + name) for a method call:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/ctrl-p.jpg" alt="Ctrl P">
</p>

### 9. Ctrl + Q
Displays the documentation for the variable or method on which the cursor is placed:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/ctrl-q.jpg" alt="Ctrl Q">
</p>

### 10. Ctrl + f12
Search among the current class members (fields, methods or inner classes):

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/ctrl-f12.jpg" alt="Ctrl f12">
</p>

### 11. Ctrl + Shift + E
Displays recently edited files:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/ctrl-shift-e.jpg" alt="Ctrl Shift E">
</p>


### 12. Ctrl + Alt + ←
Intellij reminds the navigation we perform inside files (or between different files). This shortcut takes us back to former positions of the cursor. In analogy, `Ctrl + Alt + →` helps us navigate forward. This functionality can be used exactly like the browser back/forward buttons.

### 13. Ctrl + B
Navigates to the declaration of the method or variable that the cursor touches. In case there is an overridden method from an interface and we use this shortcut, we will be taken to the interface method declaration. If we need to navigate to an actual implementation we will use `Ctrl + Alt + B`. A pop-up will appear and we can select the implementation we want to navigate to:

<p align="center">
<img src="https://github.com/mnegrean/TribulIT/blob/master/images/intellij-shortcuts/ctrl-alt-b.jpg" alt="Ctrl Alt B">
</p>

These were some of the Intellij shortcuts that I use most. Of course, there are many more useful shortcuts that I have omitted (`Ctrl + W` for instance; have a look). As I have already stated as the beginning of the article, I recommend using the Key Promoter plugin in order to learn as many shortcuts as possible and to use Intellij at maximum capacity. 

