Welcome to the JavaReview wiki!

# JavaReview



An applet is a Java program that runs in a Web browser

Java source code is compiled down to bytecode by the Java compiler. The bytecode is executed by a Java Virtual Machine (JVM). 

Object Oriented, Interpreted, Multi-threaded
Static method can overload but not override since it's not associated with any instance of the class.

Object:
    a runtime entity and its state are stored in fields and behavior are shown via methods. An Object is first declared, then instantiated and then it is initialized.

Singleton class:
     control object creation, limiting the number to one but allowing the flexibility to create more objects if the situation changes.

  Design Principle:
  
    Single Responsibility Principle:  easier to implement and prevents unexpected side-effects of future changes.
    
    Open/Closed Principle: “Software entities (classes, modules, functions, etc.) should be open for extension,
       but  closed for modification.” (write robust, maintainable and reusable software components)
        
    Liskov Substitution Principle:  objects of a superclass shall be replaceable with objects of its subclasses without
       breaking the application.you can implement less restrictive validation rules, but you are not allowed to enforce
       stricter ones in your subclass. 
        
    Interface Segregation Principle: Clients should not be forced to depend upon interfaces that they do not use.
    
    ![p1](https://stackify.com/wp-content/uploads/2018/04/word-image-12.png)
    ![p2](https://stackify.com/wp-content/uploads/2018/04/word-image-13.png)

    *The problem is that the CoffeeMachine interface will change if the signature of the brewFilterCoffee method of the
       BasicCoffeeMachine method changes. That will also require a change in the EspressoMachine class and all other
       classes that use the EspressoMachine, even so, the brewFilterCoffee method doesn’t provide any functionality and
       they don’t call it.
    
    
    
    
    Dependency Inversion: High-level modules should not depend on low-level modules. 
       Both should depend on abstractions.
       Abstractions should not depend on details. Details should depend on abstractions.
  
  Java naming(MVC):

     Com.Shengweipeng.Review.Naming
     property, name, project name, functions

  MVC -> Model, View, Control

  Ex:

     Com.Shengweipeng.Review.Model -> models, maps...
     Com.Shengweipeng.Review.View -> Graphic, UI..
     Com.Shengweipeng.Review.Control -> Main method


  OOP concept:

     Abstraction, encapsulation, inheritance and polymorphism
     inheritance is the process where one object acquires the properties of another
     Abstraction refers to the ability to make a class abstract in OOP. It helps to reduce the complexity and also improves the maintainability of the system.
     Polymorphism is the ability of an object to take on many forms. The most common use of polymorphism in OOP occurs when a parent class reference is used to refer to a child class object.


  Data Type:

     Byte(1)
     Char(1)
     Booleen(1 or 4)
     Short(2)
     Int(4)
     Float(4)
     Doubble(8)
     Long(8)


   Operations:

     == (compare memory address
     equals (compare the content
     trim() (get rid of space)
     indexOf("a") (get index)
     Sytem.out.println(a instanceOf b);


   String, StringBuilder, StringBuffer

   String is immutable

  Ex:

    str = "a";
    str1 = "b";
    str = str + str1;
    "str" will point to a new memory address instead of change the content in original address

  StringBuffer is mutable, Recommended use in multi-thread programming.

  StringBuilder is mutable, faster

  Exception:
    An exception is a problem that arises during the execution of a program. 
    Checked exception that is typically a user error or a problem that cannot be foreseen by the programmer.
    Run-time exception probably could have been avoided by the programmer.

  Throws:
     If a method does not handle a checked exception



  Key word:

    (encapsulation)
    Acess Modifier
    private < default < public
    private -> same class
    default -> same package
    public  -> same project
    Protected -> declared protected in a superclass can be accessed only by the subclasses in other package or any class within the package of the protected members' class.


    Static -> used in variable, method, block, nested class. can be accesssed before creating an object
              static variable shared among all objects at class level.
              static method static member can be accessed before  objects createdand and without reference to any
              objects

  Restriction:

    They can only directly call other static methods.
    They can only directly access static data.
    They cannot refer to this or super in any way.

  Final: 
   cannot be inherited, value cannot be changed, cannot override and extends.
   Public static final int MAX; (global final variable)

  Finalize():
    called just before an object's final destruction by the garbage collector.
  (polymorphism)

  Override and Overload:

     Overriding should override method that has the same parameters. child class method re-define parent class method.
         Son's visiting property cannot more restrictive than father.
     Overloading can have different parameters.

  @Override

  Ex: 
    class Dog{
        public void bark(){
            System.out.println("woof ");
        }
    }
    class Hound extends Dog{
        public void bark(){
            System.out.println("bowl");
        }
    }
    //overload
    class Dog{
        public void bark(){
            System.out.println("woof ");
        }
    }
    class Dog{
        public void bark(int a){
            System.out.println("bowl" + a);
        }
    }


  Package:
    Packages are used in Java in-order to prevent naming conflicts, to control access, to make searching/locating and usage of classes, interfaces, enumerations and annotations, etc., easier.

 
  Abstract and Interface

 Abstract class illegal combinations:
  final, abstract native, abstract synchronized, abstract static, private strictfp

 Abstract:
  These classes cannot be instantiated and are either partially implemented or not at all implemented.
  Abstract class can have abstract and non-abstract methods.
  An abstract class may contain non-final variables.
  Abstract class can have final, non-final, static and non-static variables.
  abstract class can extend another Java class and implement multiple Java interfaces


  (Abstraction)

 Abstract:
  partial implement (not all methods have defination), only abstract class can contain abstract method,
     which means, class must also be abstract, if it contains abstract method. If class extends, method has be
     override.
  Abstract class can extend another Java class and implement multiple Java interfaces.
  An abstract class may contain non-final variables. From Java 8, it can have default and static methods also.
  A Java abstract class can have class members like private, protected..

  abstract type method-name(parameter);
 Ex:
  
   abstract class A {
     abstract int returnNum(int a);
     }

   class B extends A {
     int returnNum(int a) {
       System.out.println("something");
     }
   }

   Use of abstract class:

      class abstract Person{
        private int age;
        private String name;
        public void getName(){...}
        public abstract void want();// extended class can share same structure and
        override this method as they want.
    }

      class Student extends Person{
        public void want(...); //override
    }
      class Worker extends person{
        public void want(...); //override
    }


 Interface:
  Interface can have only abstract methods
  Variables declared in a Java interface are by default final
  Interface has only static and final variables
  An interface can extend another Java interface only

 Interface:
  Variables declared in a Java interface are by default final. Only contain default and final variables
  interface implemented via using keyword “implements”. it can only contain abstract method. (no implement at all)
  An interface can extend more than one parent interface
  Java interface are public by default

  use of interface:

   interface USB {
     void start();
     void stop();
   }

   class C {
     public static void work(USB u){
         u.start();
         u.stop();
     }
   }

   class USBDisk implements USB {
     public void start(){...}
     public void stop() {...}
   }
   class Printer implements USB {
     public void start(){...}
     public void stop() {...}
   }

   public class Demo{
     public static void main(String[] args) {
       C.work(new USBDisk());
       C.work(new Printer());
     }
 }


  Upcasting:
   Son son = new Son();
   Person p = son;

  Downcasting:
   Person p = new Son();
   Son son = (Son) p;

  (inheritance):
   class A;
   class B extends A;
   class C extends A;

   class A {
     void tell(A a) {
       print something;
     }
   }

   void main {
     tell(new B);
     tell(new C);
 }

   Super:
    If the method overrides its superclass's methods, overridden method can be invoked through the keyword super. It can be also used to refer to a hidden field.
    Use of super with variables

   Ex:
    
      class Vehicle {
          int maxSpeed = 120;
      }

      class Car extends Vehicle {
          int maxSpeed = 180;
          void display() {
              System.out.println("Maximum Speed: " + super.maxSpeed);
          }
      }



    class Person {
      public Person (int age, String name){
        ....
      }
    }

    class Student extends Person{
      private int score;
      public Student(int age, String name, int score){
        super(age, name); // call parent constuctor
        this.score = score;
    }
  }

  use of Generic:

   class Point<T> {
     private T x;
     private T y;
     public Point(T value, T value){...}
     setter and getter...

   }

   public class GenericDemo {
     Point<String> s = new Point<String>();
     or you can set
     Point<Integer> t = new Point<Integer>();
 }


   To accept any type of data in parameters, use "?"

   pulic static void tell(Point<?> p) {
     System.out.println(i);
   }


  Use of generic in interface:

   interface Something<T> {
     public void say();
   }

   class A implements Something<String> {
     private String info;
     public A(String info){
       this.info = info;
     }
     public void say(){
       System.out.println()
     }
   }

    A a = new A("string");
    or class A<T> implements Something<t>{}
    A<String> a = new A<String>();

 Thread:
     can be created by implementing Runnable interface, extending the Thread class.
