Welcome to the JavaReview wiki!

# JavaReview


import java.util.*;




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

  StringBuffer is mutable, less resource.

  StringBuilder is mutable, similar to StringBuffer. Recommended use in multi-thread programing.


  Key word:

    (encapsulation)
    private < default < public
    private -> same class
    default -> same package
    public  -> same project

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


  (polymorphism)

  Overide and Overload:

     Overriding should overide method that have same parameters. child class method re-define parent class method.
         Son's visiting property cannot more restrict than father.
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



 
  Abstract and Interface

 Abstract class illegal combinations:
  final, abstract native, abstract synchronized, abstract static, private strictfp

 Abstract:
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
