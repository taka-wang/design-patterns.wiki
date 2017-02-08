# Principles

- Encapsulate what varies. [CH1]
- Program to interface, not implementation. [CH1]
- Favor composition over inheritance. [CH1]
- Open-Closed Principle: Classes should be open for extension, but closed for modification. [CH3]

***

# Patterns

- Strategy pattern [CH1]
- Decorator pattern [CH3]

***

## Chapter 1 Introduction to Design Patterns

- Duck problem (塑膠鴨不應該有 Fly 的行為，用來提示 inheritance 有很多缺點)
- **Principle**: [Encapsulate what varies] Identify the aspects of your application that vary and separate them from what stays the same.
- **Principle**: Program to an interface, not an implementation. I.e., program to supertype.

	```java
	// program to an implementation (bad)
	Dog d = new Dog();
	d.bark();

	// program to an interface/supertype (good)
	Animal animal = new Dog();
	animal.makeSound();

	// assign the concrete implementation object at runtime
	a = GetAnimal(); // we don't know what the actual animal subtype is, it knows how to respond to makeSound()
	a.makeSound();
	```

- delegate

	```java
	public class Duck {
	    QuackBehavior quackBehavior; // reference to something that implements the QuackBehavior interface.
	    // more
	    public void performQuack() {
	        quackBehavior.quack();
	    }
	}
	```

- 動態改變行為 => strategy pattern (The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.)

	```java
	public void setQuackBehavior(QuackBehavior qb) {
	    quackBehavior = qb;
	}
	```

- **Principle**: Favor composition over inheritance (Has-A can be better than Is-A)
- Design Pattern is a common language (用來溝通的)

***

## Chapter 3 Decorating Objects

- extension at runtime, rather than at compile time.
- Give objects new responsibilities without making any code changes to the underlying classes.
- 舉了抽象飲料與不同口味的例子
- **Principle**: Open-Closed Principle: Classes should be open for extension, but closed for modification. 但徹底遵循 OCP 會引入新的抽象層次，增加複雜度。
- Think of decorator objects as "wrappers"
  - Decorators have the same supertype as the objects they decorate.
  - You can use one or more decorators to wrap an object.
  - The decorator adds its own behavior either **before** and/or **after** delegating to the object it decorates to do the rest of the job.
- 正式定義： The Decorator Pattern **attaches additional responsibilities to an object dynamically**. Decorators provide a flexible alternative to subclassing for extending functionality.
  - Each decorator HAS-A (wraps) a component, which means the **decorator has an instance variable that holds a reference to a component**.
  - Decorators implement the **same interface or abstract class** as the component they are going to decorate. 因為 decorator 要能取代 **被裝飾者**
  - Decorators can add new methods; however, new behavior is typically added by doing computation before or after an existing method in the component.
  - 通常利用 Factory pattern 與 Builder pattern
  - Decorators can result in many small objects in our design, and overuse can be complex.
- 舉了 Java I/O 的例子
- Decorators change the behavior of their components by adding new functionality before and/or after (or even in place of) method calls to the component.

***
