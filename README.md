# Welcome to FRC Bootcamp!

FRC Bootcamp is a 3.5-day training overhaul on mostly everything you need to know about advanced Java. Note that we will not be covering FRC-specific Java until after you make the team.

#### Overview:

* Section 1: Functional Programming
* Section 2: Class Types
* Section 3: Hierarchy
* Section 4: Advanced Conditionals
* Section 5: Advanced Referencing
* Section 6: Error Handling

Disclaimer: A lot of the descriptions are more indepth than you need to know for FRC, but understanding why something happens is a good way to understand the concept itself.
<br></br>

## Section 1: Functional Programming

**Covering Functional Interfaces, Lambdas, Method References, Suppliers, and Consumers**

Functions are sections of code that have code inside of them, which can be run by calling the function name along with parentheses and the parameters. That is basic Java.

Functional Interfaces are interfaces that only allow you to have one abstract method in them, this is because they are functional interfaces and don't require you to create a whole new class just to implement them.

```java
@FunctionalInterface
interface MyFunction {
    public void execute(String message);
}
```

A functional interface, instead of being called like a regular class, is written like this when you call it. Make sure to add parameters if your abstract method has parameters in the interface.

```java
MyFunction example = (String message) -> System.out.println(message);

example.execute();
```

As you can see, a functional interface takes in this syntax, which is basically defining the abstract function in the interface. So what is this syntax first of all? It's called a lambda function. Most languages have something called an anonymous/lambda function, where, instead of creating a whole function, you can assign a function as a variable/object type. In JavaScript, for example, it's called the arrow function.

A lambda function can return anything, and take in anything. You just have to define it in the interface. They can also be multi-line, but you have to specific what to return whereas if it is a single-line, you can just write the return statement there.

```java
MyFunction example1 = (String message) -> {
    String newStr = message + "!";

    return newStr;
};
```

Now you know how lambdas can be assigned to the `FunctionalInterface` and how to call the method inside of the interface.

There are different kinds of functional interfaces already pre-made, such as DoubleSupplier and DoubleConsumer. But what does Supplier and Consumer mean?

| Consumer | Supplier |
| --- | --- |
| lambda returns a value  | lambda takes in a value |
| interface is a data type | interface is usually void |

There are Consumers and Suppliers for most primitive data types, like Integer and Double. This is what a DoubleSupplier looks like:

```java
DoubleSupplier input = () => 0.4;
```

Lastly, there is an older Java concept called method references. Method references can be used as parameters and in the same way that lambdas are used, but they require you to put in a method with no parameters. For example:

```java
Commands.run(intake::goToZero, intake);
```



<br></br>

## Section 2: Class Types

**Covering Concrete, Abstract, Final, Singleton, and Inner Classes**

In Object Oriented Programming, there are classes, but we've only gone over concrete classes, where the class can be used to create objects. But there are more types of classes.

The abstract class does not allow anything to create an object from it, but it does allow itself to be inherited from another class.

An abstract class can have abstract methods too, as well as normal methods.

```java
abstract class Animal {
    public abstract void animalSound();
    public void sleep() {
        System.out.println("zzz");
    }
}
```








