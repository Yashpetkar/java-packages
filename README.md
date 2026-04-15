# java-packages

---

# Java Packages



A **Java package** is not just a folder—it is a **namespace + access control mechanism + class loader unit**.

👉 It plays a role in:

* **Compilation**
* **Class loading (JVM)**
* **Security**
* **Project architecture**

---

## 2. 🧠 Internal Working of Packages (JVM Perspective)

When you write:

```java
package com.example.app;
```

### 👉 Internally:

* Compiler creates directory structure:

```
com/example/app/
```

* `.class` files are stored here
* JVM uses **classpath** to locate these classes

---

### 🔍 Class Loader Mechanism

Java uses **ClassLoaders** to load classes:

| ClassLoader | Responsibility                   |
| ----------- | -------------------------------- |
| Bootstrap   | Loads core classes (`java.lang`) |
| Extension   | Loads extension libraries        |
| Application | Loads user-defined classes       |

👉 Packages help ClassLoader locate classes correctly.

---

## 3. 📁 Classpath Concept (Very Important)

### What is Classpath?

Classpath tells JVM **where to find packages/classes**

### Example:

```bash
java -cp . com.example.Main
```

👉 `.` → current directory

---

### 🔥 Key Point:

If classpath is wrong → **ClassNotFoundException**

---

## 4. 🏗️ Types of Packages (Advanced View)

### 4.1 System (Built-in) Packages

Examples:

* `java.lang`
* `java.util`
* `java.io`
* `java.net`
* `java.time`

---

### 4.2 User-defined Packages

Created for:

* Modular design
* Large applications
* Libraries/APIs

---

### 4.3 Default Package (Unnamed Package)

If no package is declared:

```java
class Test { }
```

👉 It belongs to **default package**

⚠️ Limitation:

* Cannot be imported into other packages

---

## 5. ✍️ Creating Packages (All Methods)

---

### Method 1: Using `javac -d`

```bash
javac -d . Test.java
```

👉 Automatically creates folders

---

### Method 2: Manually Creating Directory

```bash
mkdir com/example/app
```

Then place `.java` file inside.

---

### Method 3: Using IDE (Eclipse/IntelliJ)

* Right click → New → Package
* IDE handles directory structure automatically

---

## 6. 📥 Import Mechanism (Deep Explanation)

---

### 6.1 How Import Works Internally

```java
import java.util.Scanner;
```

👉 Compiler:

* Searches in classpath
* Resolves fully qualified name
* Links reference during compilation

---

### ⚠️ Important:

Import **does NOT load class into memory**

👉 Loading happens at runtime when needed

---

### 6.2 Types of Import

#### ✔ Single Type Import

```java
import java.util.ArrayList;
```

#### ✔ On-Demand Import (Wildcard)

```java
import java.util.*;
```

⚠️ Does NOT import sub-packages

---

### 6.3 Static Import (Advanced)

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
```

👉 Removes need for class reference

---

## 7. 🔐 Access Control Across Packages (Deep Analysis)

---

### 🔑 Key Rule:

👉 Access depends on:

* Package
* Inheritance
* Modifier

---

### Example:

```java
package p1;

public class A {
    protected void show() {
        System.out.println("Hello");
    }
}
```

```java
package p2;

import p1.A;

class B extends A {
    void display() {
        show(); // Allowed (inheritance)
    }
}
```

---

### ⚠️ Protected Rule:

Accessible:

* Same package ✔
* Different package ONLY via inheritance ✔

---

## 8. 📦 Naming Conventions (Industry Standard)

---

### Reverse Domain Naming

```java
com.google.util
org.apache.commons
```

👉 Prevents naming conflicts globally

---

### Rules:

* Lowercase letters
* No spaces
* Use company domain

---

## 9. 📂 JAR Files and Packages

---

### What is a JAR?

A **JAR (Java Archive)** is a compressed file containing:

* Packages
* Classes
* Metadata

---

### Creating JAR:

```bash
jar cf app.jar com/
```

---

### Running JAR:

```bash
java -jar app.jar
```

---

### 🔥 Importance:

* Distributes packages easily
* Used in libraries/frameworks

---

## 10. 📚 Package vs Folder (Important Difference)

| Feature        | Package | Folder |
| -------------- | ------- | ------ |
| Logical unit   | ✔       | ❌      |
| Access control | ✔       | ❌      |
| JVM recognized | ✔       | ❌      |

👉 Folder ≠ Package (unless declared)

---

## 11. 🧩 Package and Interfaces

Interfaces can also be placed inside packages:

```java
package com.app;

public interface Shape {
    void draw();
}
```

---

## 12. 🧪 Multi-Class Package Example

---

### File Structure:

```
com/
 └── calc/
      ├── Add.java
      ├── Subtract.java
      └── Main.java
```

---

### Add.java

```java
package com.calc;

public class Add {
    public int sum(int a, int b) {
        return a + b;
    }
}
```

---

### Main.java

```java
package com.calc;

public class Main {
    public static void main(String[] args) {
        Add a = new Add();
        System.out.println(a.sum(10, 5));
    }
}
```

---

## 13. ⚠️ Common Errors (Exam + Practical)

---

### ❌ Error 1: Wrong directory structure

👉 Fix: Use `-d` option

---

### ❌ Error 2: ClassNotFoundException

👉 Fix: Check classpath

---

### ❌ Error 3: Package mismatch

👉 Package name must match folder structure

---

## 14. 🧠 Best Practices

* Use meaningful package names
* Keep related classes together
* Avoid deep nesting
* Follow naming conventions
* Use access modifiers properly

---

## 15. 🆕 Java 9+ Module System (Advanced Topic)

---

### What is Module?

A module is a **higher-level grouping than packages**

```java
module com.app {
    requires java.base;
}
```

---

👉 Modules provide:

* Better encapsulation
* Dependency management

---
------------------------------------------------------------------------------------------------------------------------------------

---

# 📦 User-Defined Packages in Java

---

## 1. 📌 What is a User-Defined Package?

A **user-defined package** is a package **created by the programmer** to organize their own classes and interfaces.

👉 Unlike built-in packages (`java.util`, `java.lang`), these are custom-made.

---

## 2. 🎯 Why Use User-Defined Packages?

### ✅ 1. Organize Large Programs

Group related classes together

### ✅ 2. Avoid Naming Conflicts

Two classes with same name can exist in different packages

### ✅ 3. Code Reusability

Reuse classes in different programs

### ✅ 4. Access Control

Control visibility using access modifiers

---

## 3. ✍️ Syntax for Creating a Package

```java
package package_name;
```

---

### ✔ Example:

```java
package mypackage;
```

👉 Must be the **first line** in the program

---

## 4. 🏗️ Steps to Create User-Defined Package

---

### 🔹 Step 1: Write Java Program

```java
package mypackage;

public class Test {
    public void show() {
        System.out.println("This is user-defined package");
    }
}
```

---

### 🔹 Step 2: Compile the Program

```bash
javac -d . Test.java
```

👉 `-d .` → creates folder automatically

---

### 🔹 Step 3: Directory Structure Created

```text
mypackage/
   Test.class
```

---

### 🔹 Step 4: Use the Package

Create another class:

```java
import mypackage.Test;

public class Main {
    public static void main(String[] args) {
        Test t = new Test();
        t.show();
    }
}
```

---

### 🔹 Step 5: Compile and Run

```bash
javac Main.java
java Main
```

---

## 5. 📂 Ways to Create User-Defined Packages

---

### ✔ Method 1: Using `javac -d`

```bash
javac -d . Test.java
```

---

### ✔ Method 2: Without `-d` (Manual)

1. Create folder:

```bash
mkdir mypackage
```

2. Place `.java` file inside

3. Compile:

```bash
javac mypackage/Test.java
```

---

### ✔ Method 3: Using IDE

* Eclipse / IntelliJ
* Right click → New → Package

---

## 6. 📥 Accessing User-Defined Packages

---

### ✔ Import Single Class

```java
import mypackage.Test;
```

---

### ✔ Import All Classes

```java
import mypackage.*;
```

---

### ✔ Fully Qualified Name

```java
mypackage.Test t = new mypackage.Test();
```

---

## 7. 🔐 Access Rules in User-Defined Packages

---

| Modifier  | Same Package | Different Package    |
| --------- | ------------ | -------------------- |
| public    | ✅            | ✅                    |
| protected | ✅            | ✅ (inheritance only) |
| default   | ✅            | ❌                    |
| private   | ❌            | ❌                    |

---

## 8. 📦 Example with Multiple Classes

---

### File Structure:

```text
mypackage/
   Add.java
   Multiply.java
```

---

### Add.java

```java
package mypackage;

public class Add {
    public int sum(int a, int b) {
        return a + b;
    }
}
```

---

### Multiply.java

```java
package mypackage;

public class Multiply {
    public int mul(int a, int b) {
        return a * b;
    }
}
```

---

### Main Class

```java
import mypackage.*;

public class Main {
    public static void main(String[] args) {
        Add a = new Add();
        Multiply m = new Multiply();

        System.out.println(a.sum(2, 3));
        System.out.println(m.mul(2, 3));
    }
}
```

---

## 9. ⚠️ Important Rules

* Package statement must be **first line**
* Directory must match package name
* Use `-d` for automatic folder creation
* Compile package classes before using them

---

## 10. ❌ Common Errors

---

### ❌ 1. Package not found

👉 Wrong directory structure

---

### ❌ 2. ClassNotFoundException

👉 Classpath issue

---

### ❌ 3. Access denied

👉 Wrong access modifier

---

## 11. 🧠 Real-Life Analogy

👉 Think of:

* Package = 📁 Folder
* Classes = 📄 Files

Example:

```
College/
   ├── Student.java
   ├── Teacher.java
```

---

## 12. 🎯 Advantages of User-Defined Packages

* Better code management
* Easy maintenance
* Supports modular programming
* Improves readability

---

## 13. 🔁 Summary

* Created using `package` keyword
* Used to organize custom classes
* Accessed using `import`
* Supports reusability & security

---

Got it — let’s focus **deeply on the COLLECTION part (ArrayList<Shape>)** and how it works in your program.

---

# 🔷 1. What is a Collection in Java?

A **collection** is a framework in Java used to store and manipulate groups of objects.

👉 In your case:

```java
ArrayList<Shape> shapes = new ArrayList<>();
```

✔ This means:

* You are creating a **dynamic list**
* It can store **multiple Shape objects**
* It can grow/shrink automatically

---

# 🔷 2. Why Use `ArrayList<Shape>`?

```java
ArrayList<Shape> shapes = new ArrayList<>();
```

### ✅ Key Idea: **Polymorphic Collection**

* You store **different types of objects** in one list:

  * Circle
  * Rectangle
  * Triangle

✔ Because all extend `Shape`

👉 This is called:

> **Upcasting + Polymorphism in Collections**

---

# 🔷 3. Adding Objects to Collection

```java
shapes.add(new Circle(5));
shapes.add(new Rectangle(4, 6));
shapes.add(new Triangle(3, 4, 5));
```

### 🔑 What happens internally:

* Each object is stored as type **Shape**
* Actual object type remains:

  * Circle
  * Rectangle
  * Triangle

✔ Example:

```java
Shape s = new Circle(5); // Upcasting
```

---

# 🔷 4. Internal Working of ArrayList

### ✔ Features:

* Backed by **dynamic array**
* Automatically resizes
* Maintains **insertion order**
* Allows duplicates

### ✔ Important Methods:

```java
add()        // insert element
get(index)   // access element
size()       // number of elements
remove()     // delete element
```

---

# 🔷 5. Iterating Through Collection

## ✅ Method 1: Enhanced for-loop (BEST)

```java
for (Shape shape : shapes) {
    System.out.println(shape);
}
```

✔ Easy & readable
✔ No index needed

---

## ✅ Method 2: Traditional for-loop

```java
for (int i = 0; i < shapes.size(); i++) {
    Shape shape = shapes.get(i);
}
```

✔ Useful when index is needed

---

## ✅ Method 3: Iterator (Advanced)

```java
import java.util.Iterator;

Iterator<Shape> it = shapes.iterator();

while (it.hasNext()) {
    Shape shape = it.next();
}
```

✔ Used in professional codebases
✔ Safe removal during iteration

---

# 🔷 6. Calling Methods from Collection

```java
for (Shape shape : shapes) {

    System.out.println(shape.toString());

    System.out.println(shape.getArea());
    System.out.println(shape.getPerimeter());
}
```

### 🔑 Important Concept:

Even though collection type is `Shape`,
Java calls the **actual object’s method**

👉 This is:

> **Runtime Polymorphism (Dynamic Binding)**

---

# 🔷 7. Checking Interface in Collection

```java
if (shape instanceof Drawable) {
    ((Drawable) shape).draw();
}
```

### ✔ Why needed?

* Not all objects implement `Drawable`
* Prevents **ClassCastException**

---

# 🔷 8. Memory Representation (Very Important)

```
ArrayList<Shape>
      |
      ↓
 ---------------------------------
|  Shape  |  Shape  |  Shape      |
|   ↓     |   ↓     |    ↓        |
| Circle  | Rectangle | Triangle |
 ---------------------------------
```

✔ Collection stores **references**
✔ Actual objects live in **heap memory**

---

# 🔷 9. Advantages of Using Collection Here

### ✅ 1. Flexibility

* Add/remove shapes anytime

### ✅ 2. Code Reusability

* One loop handles all shapes

### ✅ 3. Scalability

* Easily extend with new shapes

### ✅ 4. Clean Design

* No multiple arrays needed

---

# 🔷 10. Common Mistakes

### ❌ 1. Using raw type

```java
ArrayList shapes = new ArrayList(); // WRONG
```

✔ Always use:

```java
ArrayList<Shape> shapes = new ArrayList<>();
```

---

### ❌ 2. Unsafe Casting

```java
Drawable d = (Drawable) shape; // may crash
```

✔ Correct:

```java
if (shape instanceof Drawable)
```

---

### ❌ 3. Forgetting Polymorphism

```java
ArrayList<Circle> shapes = new ArrayList<>(); // limits usage
```

✔ Use parent type:

```java
ArrayList<Shape>
```

---

# 🔷 11. Advanced Tip (Interview Level)

### ✔ Using List Interface instead of ArrayList

```java
import java.util.List;

List<Shape> shapes = new ArrayList<>();
```

👉 Why better?

* Programming to **interface**, not implementation
* Easy to switch:

```java
List<Shape> shapes = new LinkedList<>();
```

---

# 🔷 12. Final Flow Summary

1. Create collection
2. Add different shape objects
3. Loop through collection
4. Call common methods
5. Use `instanceof` for optional behavior

---

